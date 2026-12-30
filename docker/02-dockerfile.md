# 第 2 章 Dockerfile

> 每一行指令是一個步驟，Docker 會 cache 每一步的結果。**少變的放前面，常變的放後面**，build 才會快。

## 2.1 基本範例

```dockerfile
FROM python:3.13-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

最常用的：

- **FROM**：指定 base image。
- **WORKDIR**：設定之後指令的 working directory。
- **COPY**：把本機的檔案複製進 image。`ADD` 也能複製，還會自動解壓縮本機的 tar 檔、下載網址；平常用 `COPY` 就好，行為比較單純。
- **RUN**：**build 的時候**執行，通常用來安裝 package。
- **CMD**：**container 啟動的時候**執行的預設指令。
- **ENV**：設定 environment variable。密碼和 API key 不要寫在這裡，會留在 image 裡。

知道就好：

- **USER**：指定用哪個使用者執行。預設是 root，production 應該換成一般使用者，程式被入侵時影響比較小。

## 2.2 layer cache：順序為什麼重要

**某一步變了，它和後面的步驟都要重做。**

所以上面的範例先複製 `requirements.txt`、安裝 package，最後才複製程式碼。平常只改程式碼時，安裝 package 那步直接用 cache。

最常見的錯是一開始就 `COPY . .` 再安裝 package：改一行程式，package 就全部重裝。

## 2.3 CMD 和 ENTRYPOINT

**CMD 是預設值，容易被換掉；ENTRYPOINT 是固定要跑的程式。**

| | `docker run myapp` 後面再接東西時 |
|---|---|
| CMD | 整個被換掉 |
| ENTRYPOINT | 保留，接的東西變成它的參數 |

兩個一起用時，CMD 會變成 ENTRYPOINT 的預設參數。

## 2.4 怎麼把 image 做小

- 選小的 base image，像 `python:3.13-slim`。
- 用 `.dockerignore` 排除 `.git`、`.venv`、`.env` 這些不需要的檔案，也避免把機密包進去。
- 用 **multi-stage build**：前一個階段負責安裝和 compile，最後只把需要的結果複製到乾淨的 image。

```dockerfile
# 第一階段：安裝 package，取名叫 builder
FROM python:3.13-slim AS builder
# 建立 virtual environment，package 都會裝在 /venv
RUN python -m venv /venv
COPY requirements.txt .
RUN /venv/bin/pip install --no-cache-dir -r requirements.txt

# 第二階段：從乾淨的 image 重新開始，這才是最後的 image
FROM python:3.13-slim
WORKDIR /app
# 只從 builder 拿裝好的 /venv
COPY --from=builder /venv /venv
# 複製自己的程式碼
COPY . .
CMD ["/venv/bin/uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

最後的 image 只包含第二個 `FROM` 之後的內容，compile 工具都留在前一個階段。
