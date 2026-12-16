# back-watch

|儲存庫 (repositories)|說明|
|:---|---:|
|back-watch-docs|文件存放區|
|back-watch-APP|APP 專案|


<br>

# git commit 提交慣例
## commit: ```[前綴]: [修改內容]```

e.x.: <br>
feat: 新增CRUD <br>
refactor: XX function 改為 lambda 表示

> ### 前綴表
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
程式碼push 到遠端儲存庫，```嚴禁推到main 分支```，請新增新分支，名稱:```學號/功能```，例: 113460xx/test。如果有使用agent，請不要把agent 的相關檔案推上去。例如: AGENTS.md