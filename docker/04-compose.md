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

## 4.3 啟動順序：`depends_on` 和 `healthcheck`

**container 啟動了，不代表裡面的服務準備好了。** 資料庫要初始化，LLM 要載入模型，這段時間連過去都會失敗。所以要三個設定一起用：

| 設定 | 寫在哪 | 做什麼 |
|---|---|---|
| `healthcheck` | 被等的服務（`db`） | 定期執行一個指令，檢查服務能不能用 |
| `depends_on` | 要等的服務（`api`） | 指定要等誰 |
| `condition: service_healthy` | `depends_on` 底下 | 等到對方的 healthcheck 通過才啟動 |

最常見的錯是只寫 `depends_on: [db]`：只會等 `db` 的 container 啟動，**不會等資料庫準備好**，`api` 一樣可能連不到。

`healthcheck` 的參數，以 4.1 的 `db` 為例：

| 參數 | 意思 |
|---|---|
| `test` | 用來檢查的指令，成功就是 healthy |
| `interval: 5s` | 每 5 秒檢查一次 |
| `timeout: 3s` | 一次檢查超過 3 秒就算失敗 |
| `retries: 5` | **連續**失敗 5 次就變成 unhealthy |
| `start_period: 10s` | 剛啟動的 10 秒是緩衝時間，失敗不算次數；提早成功就直接變成 healthy |

**啟動很慢的服務，`start_period` 要設長**，像 LLM 載入要好幾分鐘。設太短的話，還在載入就被判定 unhealthy，等它的服務也不會啟動，`docker compose up` 會直接報錯：

```text
dependency failed to start: container myapp-db-1 is unhealthy
```

還有兩個限制：

- **unhealthy 不會自動重啟**：`restart` 只在 container 停掉時有用。K8s 的 liveness probe 才會因為檢查失敗而重啟。
- **機器重開時不照這個順序**：`depends_on` 只在執行 `docker compose up` 這類指令時有用，所以程式自己也要能 retry。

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
