# 第 1 章 Git 基礎

> 改完檔案先 `add` 到暫存區，再 `commit` 存成本機的版本紀錄，最後 `push` 到遠端。

- **init**：在資料夾裡建立一個新的 repo（產生 `.git`），跟 remote 無關。
- **clone**：把遠端的 repo 整個複製到本機。
- **add**：把變更放進暫存區（staging），準備 commit。
- **commit**：把暫存區的內容存成一筆版本紀錄，只在本機。
- **push**：把本機的 commit 推到遠端。
- **pull**：把遠端的更新抓下來，並合併到目前的分支（等於 fetch 加 merge）。
- **branch**：建立、列出或刪除分支。
- **checkout**：切換分支，或把檔案還原成某個版本。
- **merge**：把另一個分支的變更合併進目前的分支。
- **rebase**：把自己的 commit 改接到另一個分支最新的 commit 後面，歷史會變成一直線。已經推出去給別人用的分支不要 rebase。
- **tag**：幫某個 commit 貼標籤，通常用來標版本號，像 `v1.0.0`。
- **reset**：把分支退回到某個 commit。`--soft` 保留暫存區，`--mixed` 保留工作目錄的修改，`--hard` 全部丟掉。
- **cherry-pick**：把別的分支上指定的某一個 commit，複製過來套用到目前的分支。
