# 隨行之眼 API 清單

建議初版，待組內確認

- 7 組 • 共 52 支 • P1 32 支
- 技術：Django REST Framework + JWT
- 路徑前綴一律為 `/api/v1`（聯絡人接收端 `/r/{token}`、`/receiver/{token}`、`/ws`、`/invitations/{token}/accept` 除外）
- 推播：只做 App（Android），使用 **FCM**；一個帳號可綁定多個 token（多台裝置），與 `/me/devices` 的 RPI 裝置無關
- 緊急聯絡人**只收註冊使用者**（純 FCM，不發簡訊）；真名／電話 JOIN `users`，聯絡人表不另存
- 聯絡人端**以 App 為主**（點推播 deep link 開 App 畫面）；`/r/{token}` 網頁為 P2 備援（大螢幕分享、借用他人手機時用）

<br>

## 推播流程

1. App 登入取得 JWT（內含本次登入的 session id）
2. App 啟動 → Firebase SDK 取得 FCM token
3. `POST /me/push-tokens` 登記，後端以 token upsert，並綁定當前登入 session
4. 後端發送推播（SOS、測試通知、邀請推播）：依聯絡人 `linked_user_id` 查其 `push_tokens`（所有裝置），以 FCM Admin SDK 發送
5. 登出 `POST /auth/logout` 時，後端自動清除本次登入 session 對應的推播 token（只刪這支手機，其他裝置不受影響）
6. FCM 回傳 token 失效（`NotRegistered`）時，後端自動刪除該筆 token

### 推播 payload（SOS 通知）

| 欄位 | 內容 | 範例 |
|:---|:---|:---|
| `title` | 誰求救 | `{姓名} 發出求救` |
| `body` | 時間／狀態 | `12/26 23:40 · 已通知全部已同意聯絡人` |
| `sos_id` | 求救事件 id（必帶） | `42` |
| `deep_link` | 點通知開啟的 App 畫面 | `app://sos/42` |
| `web_fallback` | 網頁備援連結（P2，有做才帶） | `/r/{view_token}` |

- App 收到推播 → 依 `deep_link` 開啟聯絡人端畫面 → 呼叫 `GET /sos/{id}` 拉資料
- `sos_id` 必帶；`deep_link` 的路由格式需與 `back-watch-APP` 對齊
- 測試通知、邀請推播的 payload 簡化，只帶 `title`、`body` 與對應 deep link

|圖例|說明|
|:---|---|
|GET|查詢|
|POST|新增／動作|
|PATCH|修改|
|DELETE|刪除|
|WS|WebSocket 連線（即時雙向傳輸）|
|P1|第一版必做|
|P2|有時間再做|

> 後方即時畫面、出現紀錄只在手機與樹莓派之間處理，沒有後端 API
>
> 樹莓派與手機連線：藍牙與熱點都會使用，不經過後端

<br>

# 1. 帳號與登入

6 支 | P1 4 支

|方法|路徑|說明|優先級|
|:---|---|---|:---:|
|POST|/auth/register|註冊帳號（需蒐集 phone，供緊急聯絡人搜尋）|P1|
|POST|/auth/login|登入，取得 token|P1|
|POST|/auth/refresh|換新的 access token（沿用原 session id，不得重新產生，否則登出會刪不到推播 token）|P1|
|POST|/auth/logout|登出，同時清除本次登入裝置的推播 token|P1|
|POST|/auth/password/forgot|忘記密碼，寄送 6 位數驗證碼到 Email|P2|
|POST|/auth/password/reset|以驗證碼重設密碼，重設後所有裝置需重新登入|P2|

- **Email、電話不可重複**：與未註銷的帳號（含停用、註銷冷靜期中）重複時不可註冊；已註銷（`deleted`）的帳號不佔用，可重新註冊為新帳號
- 同一 Email／電話可能同時有已註銷的舊帳號，登入與搜尋聯絡人時需排除 `status=deleted`

### 請求與回應

路徑結尾不加斜線，內容為 JSON。需登入的 API 帶標頭 `Authorization: Bearer <access>`。

|路徑|傳入|成功回應|
|:---|:---|:---|
|/auth/register|`email`、`phone`、`name`、`password`|201，使用者資料（不含 token，需再登入）|
|/auth/login|`account`（Email 或手機號碼）、`password`|200，`access`、`refresh`、`user`|
|/auth/refresh|`refresh`|200，`access`|
|/auth/logout|（需登入，不用傳內容）|204|
|/auth/password/forgot|`email`|204|
|/auth/password/reset|`email`、`code`、`password`（新密碼）|204|

使用者資料欄位：`id`、`email`、`phone`、`name`、`created_at`

|狀態碼|情況|回應內容|
|:---:|:---|:---|
|400|欄位錯誤（格式、重複註冊、密碼太弱）|`{"欄位名": ["錯誤訊息"]}`|
|400|驗證碼錯誤或已失效|`detail`、`code: invalid_code`|
|401|帳號或密碼錯誤|`detail`、`code: invalid_credentials`|
|401|登入已失效（已登出、重設過密碼、帳號已註銷）|`detail`、`code: session_invalid`|
|401|使用中帳號被停用|`detail`、`code: account_suspended`|
|401|token 無效或過期|`detail`、`code: token_not_valid`|
|403|登入時帳號已停用（密碼正確才會回）|`detail`、`code: account_suspended`|
|429|嘗試次數過多|`detail`，標頭 `Retry-After` 為需等待的秒數|

### 功能說明

- **手機號碼**：接受 `09xxxxxxxx` 與 `+8869xxxxxxxx`（可含空白或 `-`），一律存成 `09xxxxxxxx`；Email 一律轉小寫
- **密碼規則**：8～128 字元，不可全為數字、不可為常見密碼、不可與 Email 太相似
- **token 效期**：access 15 分鐘、refresh 30 天（refresh 不會延長，30 天後需重新登入）。access 過期時 App 先呼叫 `/auth/refresh`；refresh 也回 401 才導回登入頁
- **session**：每次登入新增一筆 `login_sessions`，其 id 即 JWT 內的 `sid`，也是 `push_tokens.session_id`。登出後該次登入的 access、refresh 立即失效
- **停用／註銷**：已發出的 token 立即失效，不必等到過期
- **忘記密碼**
  - 不論帳號是否存在、是否停用，一律回 204；App 顯示「若此 Email 已註冊，將收到驗證碼」
  - 只寄給狀態正常的帳號；寄信失敗也回 204，錯誤記在伺服器 log
  - 驗證碼效期 10 分鐘、只能用一次、只有最新一組有效，輸入錯誤 5 次即作廢
  - 同一帳號 60 秒內不重寄、每小時最多 5 封（App 的重寄按鈕請倒數 60 秒）
- **重設密碼**：成功後該帳號所有裝置登出，推播 token 一併清除。**重新登入並登記推播 token 前，這個帳號收不到別人的求救通知**，App 重設完成後應引導使用者立刻登入
- **限流（同一 IP）**：登入、重設密碼各每分鐘 10 次；註冊、忘記密碼各每小時 20 次
- **寄信設定**：後端 `.env` 需設定 `EMAIL_HOST` 等 SMTP 資料才會真的寄信，未設定時信件只印在後端終端機

<br>

# 2. 個人資料與緊急聯絡人

11 支 | P1 8 支 | App 畫面 f

|方法|路徑|說明|優先級|
|:---|---|---|:---:|
|GET, PATCH|/me|查看／修改自己的資料|P1|
|GET|/me/push-tokens|列出推播 token（不含 token 本體）|P1|
|POST|/me/push-tokens|登記 FCM 推播 token（以 token upsert，綁定登入 session；回應含 id）|P1|
|POST|/me/deletion-request|申請註銷帳號（進入 7 天冷靜期；期間帳號狀態保持正常，可撤回）|P1|
|DELETE|/me/deletion-request|撤回註銷申請（冷靜期 7 天內、status 為 pending 時可撤）|P2|
|GET, PUT|/me/health|健康資訊（血型、病史、過敏）|P2|
|GET|/me/contacts|列出緊急聯絡人（含 consent_status，App 顯示待同意/已同意；已註銷帳號顯示為「已註銷帳號」）|P1|
|POST|/me/contacts|以電話搜尋註冊使用者新增（只計有效聯絡人：未移除且帳號 status=active；超過 5 位回 409）|P1|
|PATCH, DELETE|/me/contacts/{id}|修改／移除聯絡人（軟移除，歷史求救記錄保留）|P1|
|POST|/me/contacts/{id}/invite|發送邀請推播（FCM），等對方同意（效期 7 天，過期需重發）|P1|
|POST|/me/contacts/{id}/test|發送測試通知（限已同意的聯絡人，否則 403）|P2|

<br>

# 3. 穿戴裝置與狀態回報

4 支 | P1 2 支

|方法|路徑|說明|優先級|
|:---|---|---|:---:|
|POST|/me/devices|用序號綁定裝置|P1|
|GET|/me/devices|列出已綁定裝置|P1|
|DELETE|/me/devices/{id}|解除綁定|P2|
|POST|/me/devices/{id}/status-logs|上傳裝置狀態歷程|P2|

- **解除綁定為軟刪除**：填入 `devices.removed_at`，狀態歷程與求救紀錄保留；列出裝置時只列 `removed_at` 為 NULL 的裝置
- **序號不可重複只限綁定中的裝置**：解除綁定後，同一序號可重新綁定

<br>

# 4. SOS 求救

8 支 | P1 6 支 | App 畫面 e

|方法|路徑|說明|優先級|
|:---|---|---|:---:|
|POST|/sos|建立求救並通知全部「已同意」的聯絡人（30 分鐘未 resolve 自動過期）|P1|
|POST|/sos/{id}/media|上傳影像片段（伺服器固定保留 30 天）|P1|
|POST|/sos/{id}/locations|持續更新位置（聯絡人端地圖的資料來源）|P1|
|POST|/sos/{id}/resolve|回報平安，結束求救|P1|
|POST|/sos/{id}/ack|聯絡人按「我知道了」（App 內，JWT）|P1|
|POST|/sos/{id}/call-110|記錄已撥打 110|P2|
|GET|/sos/{id}|求救與每人送達狀態（本人與其聯絡人均可讀）|P1|
|GET|/me/sos|求救歷史|P2|

- **30 分鐘過期**：建立求救時 `expires_at` 設為發生後 30 分鐘；未 resolve 且超過 `expires_at` 即為過期
- 過期不會改變 `status`（仍為 `triggered`），是否過期一律以 `expires_at` 判斷，不可只看 `status`

<br>

# 5. 聯絡人接收端

5 支 | P1 2 支 | 主力在 App 端（共用第 4 節 API）；本節網頁路徑為 P2 備援，不用登入（accept 除外）；`/r/{token}` 網頁以 Django 模板實作於 `back-watch-service`

|方法|路徑|說明|優先級|
|:---|---|---|:---:|
|GET|/r/{token}|聯絡人網頁：地圖、影像、回報（備援）|P2|
|GET|/receiver/{token}|網頁資料（定時更新位置）|P2|
|POST|/receiver/{token}/ack|網頁按「我知道了」|P2|
|POST|/invitations/{token}/accept|同意成為聯絡人（需註冊登入，同意後 consent_status 改為 accepted；過期回 410，狀態改 expired）|P1|
|WS|/ws|WebSocket，處理即時資料（App 與網頁共用；連線以 query string 帶憑證 `?token=`，App 帶 JWT、網頁帶 `view_token`，後端驗證後綁定可推送範圍；JWT 僅連線時驗證一次，不因過期中斷，求救結束由後端主動斷線）|P1|

<br>

# 6. 客服回饋與使用統計

3 支 | P1 1 支

|方法|路徑|說明|優先級|
|:---|---|---|:---:|
|POST|/feedback|送出問題回饋|P1|
|GET|/me/feedback|查看回饋與客服回覆|P2|
|POST|/analytics/events|批次上傳使用事件|P2|

<br>

# 7. 管理後台

15 支 | P1 9 支 | 依角色權限限制

|方法|路徑|說明|優先級|
|:---|---|---|:---:|
|GET|/admin/users|查詢使用者|P1|
|GET|/admin/users/{id}|單一使用者（電話遮罩）|P1|
|POST|/admin/users/{id}/suspend、/reactivate|停用／恢復帳號|P1|
|GET, POST|/admin/deletion-requests|處理註銷申請|P1|
|GET, POST, PATCH|/admin/staff|管理員帳號與角色|P1|
|GET|/admin/devices|裝置清單|P1|
|GET|/admin/devices/{id}/status-logs|裝置狀態歷程|P2|
|GET|/admin/sos|求救事件與通知狀態|P1|
|POST|/admin/notifications/{id}/retry|重送失敗通知|P2|
|GET|/admin/stats/overview|在線、活躍人數、求救次數|P2|
|GET|/admin/stats/usage|常用時段、功能使用次數|P2|
|GET, PATCH|/admin/feedback|回饋清單、改處理狀態|P1|
|POST|/admin/feedback/{id}/replies|回覆使用者|P1|
|GET|/admin/audit-logs|操作與系統紀錄|P2|
|GET, PATCH|/admin/alerts|異常提醒、標記處理|P2|
