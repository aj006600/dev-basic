# 第 1 章 Git 基礎

> 改完檔案先 `add` 到 staging area，再 `commit` 存成本機的版本紀錄，最後 `push` 到 remote。

- **init**：在資料夾裡建立一個新的 repo（產生 `.git`），跟 remote 無關。
- **clone**：把 remote 的 repo 整個複製到本機。
- **add**：把變更放進 staging area，準備 commit。
- **commit**：把 staging area 的內容存成一筆版本紀錄，只在本機。
- **push**：把本機的 commit 推到 remote。
- **pull**：把 remote 的更新抓下來，並合併到目前的 branch（等於 fetch 加 merge）。
- **branch**：建立、列出或刪除 branch。
- **checkout**：切換 branch，或把檔案還原成某個版本。
- **merge**：把另一個 branch 的變更合併進目前的 branch。
- **rebase**：把自己的 commit 改接到另一個 branch 最新的 commit 後面，歷史會變成一直線。已經推出去給別人用的 branch 不要 rebase。
- **tag**：幫某個 commit 貼標籤，通常用來標版本號，像 `v1.0.0`。
- **reset**：把 branch 退回到某個 commit。`--soft` 保留 staging area，`--mixed` 保留 working directory 的修改，`--hard` 全部丟掉。
- **cherry-pick**：把別的 branch 上指定的某一個 commit，複製過來套用到目前的 branch。
