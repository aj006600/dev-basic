# 第 1 章 REST API

> **URL 表示資源，HTTP method 表示動作，status code 表示結果。**

## 1.1 HTTP method

| method | 用途 | 範例 | idempotent |
|---|---|---|---|
| `GET` | 查詢 | `GET /users/1` | ✓ |
| `POST` | 新增 | `POST /users` | ✗ |
| `PUT` | 整筆取代 | `PUT /users/1` | ✓ |
| `PATCH` | 改部分欄位 | `PATCH /users/1` | 不保證 |
| `DELETE` | 刪除 | `DELETE /users/1` | ✓ |

URL 用名詞，不放動詞：寫 `POST /users`，不寫 `/createUser`。

## 1.2 Idempotency

**Idempotent：同一個 request 送一次和送很多次，對資料的影響一樣。** 重要是因為網路 timeout 的時候，client 不知道有沒有成功，只能重送。

`POST` 重送可能會建出兩筆訂單。常見做法是 client 每次操作帶一個唯一的 **idempotency key**，server 看到處理過的 key，就直接回上次的結果。

## 1.3 常見 status code

| code | 意思 |
|---|---|
| 200 OK | 成功 |
| 201 Created | 新增成功 |
| 204 No Content | 成功，但沒有內容要回，常用在刪除 |
| 400 Bad Request | request 的格式或內容有錯 |
| 401 Unauthorized | 沒登入，或 token 無效 |
| 403 Forbidden | 登入了，但沒有 permission |
| 404 Not Found | 找不到資源 |
| 409 Conflict | 和現有資料衝突，像 email 已經被註冊 |
| 422 Unprocessable Content | 格式對，但欄位的 validation 沒過（FastAPI 預設用這個） |
| 429 Too Many Requests | request 太頻繁，超過 rate limit |
| 500 Internal Server Error | server 的程式出錯 |
| 503 Service Unavailable | 服務暫時無法使用 |

4xx 是 client 的問題，5xx 是 server 的問題。

## 1.4 FastAPI 範例

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()
users = {}

class UserIn(BaseModel):
    name: str

@app.post("/users", status_code=201)
async def create_user(user: UserIn):
    user_id = len(users) + 1
    users[user_id] = user.name
    return {"id": user_id, "name": user.name}

@app.get("/users/{user_id}")
async def get_user(user_id: int):
    if user_id not in users:
        raise HTTPException(status_code=404, detail="User not found")
    return {"id": user_id, "name": users[user_id]}
```

`UserIn` 負責驗證輸入，少了 `name` 會自動回 422。這裡用 dict 存資料只是示範，實際上要存在資料庫。

## 1.5 stateless

**server 不記得上一個 request，每個 request 都要帶齊需要的資訊**，像 token。這樣 request 送到哪一台 server 都能處理，才容易加機器。需要共用的狀態放在 DB 或 Redis，不要放在 server 的 memory。

## 1.6 Authentication：session 和 JWT

**session 把登入狀態存在 server，JWT 把使用者資訊加上 signature，交給 client 自己帶著。**

| | session | JWT |
|---|---|---|
| client 帶什麼 | 一個 session ID，通常放在 cookie | 整個 token，常放在 `Authorization: Bearer <token>` |
| server 怎麼確認 | 用 ID 去查 session，像查 Redis | 驗證 signature 和過期時間，不用查 |
| 強制登出 | 容易，刪掉 session 就好 | 較難，過期前都有效 |
| 適合 | 一般網站 | API、多個服務之間 |

JWT 的有效時間通常設短一點，過期再用 **refresh token** 換新的，這樣外洩時影響比較小。

最常見的錯是把密碼等機密放進 JWT。一般的 JWT **只有 signature，沒有 encryption**：別人改不了內容，但拿到 token 就看得到內容。

## 1.7 Middleware

這個詞有兩種意思：

- **系統的 middleware**：應用程式共用的基礎服務，像 Redis、Kafka、NATS，見[第 3 章](03-service-communication.md)和[第 4 章](04-redis.md)。
- **Web 框架的 middleware**：**每個 request 進來、response 出去時都會經過的一層程式**。下面講的是這種。

記錄每個 request 花了多久：

```python
import time
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware("http")
async def log_time(request: Request, call_next):
    start = time.perf_counter()
    response = await call_next(request)    # 交給後面的 endpoint 處理
    ms = (time.perf_counter() - start) * 1000
    print(f"{request.method} {request.url.path} {response.status_code} {ms:.1f} ms")
    return response

@app.get("/health")
async def health():
    return {"status": "ok"}
```

`call_next` 之前的程式在 request 進來時執行，之後的在 response 出去前執行。

適合放**每個 request 都要做的事**，像 log、計時、CORS。只有部分 endpoint 需要的，像檢查管理員 permission，用 FastAPI 的 `Depends` 比較適合。
