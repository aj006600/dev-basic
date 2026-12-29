# 第 2 章 Docker

> 用 Dockerfile `build` 出 image，再用 image `run` 出 container。環境包在 image 裡，換一台機器跑起來也一樣。

## 2.1 觀念

- **image**：打包好的程式加執行環境，唯讀，是建立 container 的範本。
- **container**：image 跑起來的實體，彼此隔離。同一個 image 可以跑出很多個 container。
- **Dockerfile**：寫著怎麼 build 出 image 的步驟檔。
- **registry**：放 image 的地方，像 Docker Hub。
- **volume**：把資料存在 container 外面，container 刪掉資料還在。
- **network**：讓 container 互相連線，在同一個自訂 network 裡可以直接用 container 名稱連。
- **Docker Compose**：用一個 YAML 檔定義多個 container，一個指令一起啟動，像 API 加資料庫。
- **container 和 VM 的差別**：container 共用主機的 kernel，啟動快、佔用少；VM 各自有完整的作業系統，比較重，但隔離更強。

## 2.2 Dockerfile

- **FROM**：指定 base image，像 `python:3.13-slim`。
- **WORKDIR**：設定之後指令的工作目錄。
- **COPY**：把本機的檔案複製進 image。
- **RUN**：build 的時候執行指令，通常用來安裝套件。
- **ENV**：設定環境變數。密碼和 API key 不要寫在這裡，會留在 image 裡。
- **EXPOSE**：註明 container 用哪個 port，只是說明，真的要對外開放得在 `run` 時加 `-p`。
- **CMD**：container 啟動時預設執行的指令，`docker run` 後面接別的指令就會蓋掉它。
- **ENTRYPOINT**：container 啟動時固定執行的指令，`docker run` 後面接的東西會變成它的參數。
- **layer cache**：某一步沒變就直接用上次的結果，有變的話從那一步開始全部重做。所以先 `COPY requirements.txt` 並安裝套件，再 `COPY` 程式碼，改程式時就不用重裝套件。

## 2.3 常用指令

- **build**：用 Dockerfile 建立 image，像 `docker build -t myapp:1.0 .`。
- **run**：用 image 建立並啟動 container，像 `docker run -d -p 8080:80 myapp:1.0`。`-d` 背景執行，`-p` 是「主機 port:container port」，`-v` 掛 volume，`-e` 設環境變數。
- **ps**：列出執行中的 container，加 `-a` 連停掉的也列出來。
- **logs**：看 container 的輸出，加 `-f` 持續追蹤。
- **exec**：在執行中的 container 裡執行指令，像 `docker exec -it myapp sh` 進去看。
- **stop**：停止 container，container 還在，可以再 `start`。
- **rm**：刪除 container。
- **images**：列出本機的 image。
- **rmi**：刪除 image。
- **pull**：從 registry 下載 image。
- **push**：把 image 上傳到 registry。
- **compose up**：啟動 Compose 檔裡的所有 container，通常加 `-d` 背景執行。
- **compose down**：停止並刪除這些 container，volume 預設會保留。
