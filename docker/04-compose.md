# 第 4 章 Docker Compose

> 用一個 YAML 檔定義多個 container，一個指令一起啟動。適合在**一台機器**上跑。

## 4.1 基本範例

API 加資料庫（`compose.yaml`）：

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8000"
    environment:
      DATABASE_URL: postgresql://postgres:${DB_PASSWORD}@db:5432/postgres
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s
    restart: unless-stopped

volumes:
  pgdata:
```

`${DB_PASSWORD}` 會從同一個資料夾的 `.env` 讀，`.env` 不要 commit。

## 4.2 服務之間怎麼連

**用服務名稱連，不是 `localhost`。** Compose 會自動把同一份檔案的服務放進同一個 network，所以 `api` 用 `db:5432` 就能連到資料庫。

在 container 裡，`localhost` 指的是 container 自己。

`ports` 是給 **host 和外面**連的。上面的 `db` 沒有寫 `ports`，`api` 一樣連得到，外面則連不到，比較安全。

## 4.3 啟動順序

**只寫 `depends_on: [db]`，只會等 container 啟動，不會等裡面的服務準備好。** 要等它真的能用，就搭配 `healthcheck` 和 `condition: service_healthy`。

- **interval**：每隔多久檢查一次。
- **timeout**：一次檢查最多等多久。
- **retries**：連續失敗幾次算 unhealthy。
- **start_period**：啟動的緩衝時間，這段時間內失敗不算次數。載入很慢的服務（像 LLM）要設長一點。

`depends_on` 只在執行 `docker compose up` 這類指令時有用。機器重開後，container 是 Docker 依 `restart` 設定拉起來的，不會照這個順序，所以程式自己也要能 retry。

## 4.4 常用指令

- **up -d**：在背景啟動所有服務。改過程式要加 `--build`，才會重新 build image。
- **down**：停止並刪除這些 container，volume 預設會保留；加 `-v` 會**連 volume 的資料一起刪掉**。
- **ps**：看每個服務的狀態。
- **logs -f api**：追蹤某個服務的輸出。

## 4.5 Compose 和 Kubernetes 的差別

| | Compose | Kubernetes |
|---|---|---|
| 管理範圍 | 一台機器 | 很多台機器 |
| 設定 | 簡單 | 較複雜 |
| autoscaling、rolling update | 沒有 | 有 |
| 適合 | 本機開發、小型部署 | production |
