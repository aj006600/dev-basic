# 第 1 章 REST API

> **URL 表示資源，HTTP method 表示動作，status code 表示結果。**

## 1.1 HTTP method

| method | 用途 | 範例 | 冪等 |
|---|---|---|---|
| `GET` | 查詢 | `GET /users/1` | ✓ |
| `POST` | 新增 | `POST /users` | ✗ |
| `PUT` | 整筆取代 | `PUT /users/1` | ✓ |
| `PATCH` | 改部分欄位 | `PATCH /users/1` | 不保證 |
| `DELETE` | 刪除 | `DELETE /users/1` | ✓ |

URL 用名詞，不放動詞：寫 `POST /users`，不寫 `/createUser`。

## 1.2 冪等（idempotent）

**同一個請求送一次和送很多次，對資料的影響一樣。** 重要是因為網路逾時的時候，client 不知道有沒有成功，只能重送。

`POST` 重送可能會建出兩筆訂單。常見做法是 client 每次操作帶一個唯一的 **idempotency key**，server 看到處理過的 key，就直接回上次的結果。

## 1.3 常見 status code

| code | 意思 |
|---|---|
| 200 OK | 成功 |
| 201 Created | 新增成功 |
| 204 No Content | 成功，但沒有內容要回，常用在刪除 |
| 400 Bad Request | 請求的格式或內容有錯 |
| 401 Unauthorized | 沒登入，或 token 無效 |
| 403 Forbidden | 登入了，但沒有權限 |
| 404 Not Found | 找不到資源 |
| 409 Conflict | 和現有資料衝突，像 email 已經被註冊 |
| 422 Unprocessable Content | 格式對，但欄位驗證沒過（FastAPI 預設用這個） |
| 429 Too Many Requests | 請求太頻繁，被限流 |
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

**server 不記得上一個請求，每個請求都要帶齊需要的資訊**，像 token。這樣請求送到哪一台 server 都能處理，才容易加機器。需要共用的狀態放在 DB 或 Redis，不要放在 server 的記憶體。
