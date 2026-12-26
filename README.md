# back-watch

|儲存庫 (repositories)|說明|
|:---|---:|
|back-watch-docs|文件存放區|
|back-watch-APP|APP 專案|
|back-watch-service|後端伺服器&後台|
|back-watch-program|存放各code 的地方，例如rpi要用的code、腳本|

**畫面設計（Figma）**：https://www.figma.com/design/TCALoVYHz38wr6ui36B7GV/%E5%B0%88%E9%A1%8C%E7%95%AB%E9%9D%A2?node-id=0-1

**ERD 圖（dbdiagram）**：https://dbdiagram.io/d/back-warch-6b2e8780555b7e4987769507（原始檔 `ERD.dbml`）

<br>

# git commit 提交慣例
## commit: ```[type]: [提交內容]```

e.x.: <br>
feat: 新增CRUD <br>
refactor: XX function 改為 lambda 表示

> ### type表
>
> • feat: 新增或修改新功能（Feature）。
>
> • fix: 修復程式碼中的錯誤或臭蟲（Bug）。
>
> • docs: 僅修改說明文件（Documentation）。
>
> • style: 調整程式碼格式、排版、分號等（不影響程式碼運作）。
>
> • refactor: 重構程式碼，沒有新增功能也沒有修復臭蟲。
>
> • perf: 優化效能、提升執行速度的修改。
>
> • test: 新增或修改測試程式碼。
>
> • chore: 建構程序、雜務、輔助工具或設定檔的變更（不影響主程式）。 

<br>

# github push
程式碼push 到遠端儲存庫，**文件類（back-watch-docs，type 為 `docs`）可直接推到 main**；其他程式碼專案 ```嚴禁推到main 分支```，請新增新分支，名稱:```<type>/<功能>```，例: feat/新增CRUD。