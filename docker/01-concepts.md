# 第 1 章 Docker 觀念

> 用 Dockerfile `build` 出 image，再用 image `run` 出 container。環境包在 image 裡，換一台機器跑起來也一樣。

## 1.1 核心名詞

- **image**：打包好的程式加執行環境，唯讀，是建立 container 的範本。
- **container**：image 跑起來的實體，彼此隔離。同一個 image 可以跑出很多個 container。
- **Dockerfile**：寫著怎麼 build 出 image 的步驟檔。
- **registry**：放 image 的地方，像 Docker Hub。
- **tag**：image 的版本標籤，像 `myapp:1.0`。沒寫就是 `latest`，production 要寫明確的版本，才知道跑的是哪一版。
- **volume**：把資料存在 container 外面，container 刪掉資料還在。
- **network**：讓 container 互相連線，在同一個自訂 network 裡可以直接用 container 名稱連。

## 1.2 container 和 VM 的差別

**container 共用 host 的 kernel，VM 各自有完整的作業系統。**

| | container | VM |
|---|---|---|
| 作業系統 | 共用 host 的 kernel | 每台都有自己的 |
| 啟動 | 通常幾秒內 | 通常要幾十秒以上 |
| 大小 | 較小 | 較大 |
| 隔離 | 較弱 | 較強 |

## 1.3 資料怎麼保存

**寫在 container 裡的資料，container 刪掉就沒了。要留下來就掛到外面。**

| | volume | bind mount |
|---|---|---|
| 存在哪 | Docker 管理的位置 | 自己指定的 host 資料夾 |
| 寫法 | `-v pgdata:/var/lib/postgresql/data` | `-v ./src:/app/src` |
| 適合 | 資料庫的資料 | 開發時同步程式碼、掛 config file 或模型權重 |

模型權重這種很大的檔案，通常也是掛進去，不包進 image，image 才不會太大，換模型也不用重 build。
