# 第 4 章 Redis

> Redis 是把資料放在 **memory** 的 key-value 資料庫，讀寫很快。最常拿來當 cache 和存 session。

## 4.1 常見用途

- **cache**：存常讀的資料，減少查 DB。
- **session**：存登入狀態或對話狀態。
- **rate limit**：用 counter 記錄每個使用者的 request 次數。
- **distributed lock**：避免多台機器同時做同一件事。

## 4.2 常用的 data type

key 都是字串，value 可以是不同的 type：

| type | 是什麼 | 適合 | 指令 |
|---|---|---|---|
| **string** | 一個值，也可以當數字加減 | cache、counter | `SET`、`GET`、`INCR` |
| **hash** | 多個欄位和值，像 dict | 使用者資料、session | `HSET`、`HGETALL` |
| **list** | 有順序，兩端都能放和取 | 簡單的 queue、最近的 message | `LPUSH`、`RPOP` |
| **set** | 不重複，沒有順序 | 去重複、tag | `SADD`、`SISMEMBER` |
| **sorted set** | 不重複，每個值有分數，依分數排序 | leaderboard | `ZADD`、`ZRANGE` |

## 4.3 cache-aside：最常用的 cache 做法

**先查 cache，沒有才查 DB，再把結果寫回 cache。**

```python
import asyncio
import json
import redis.asyncio as redis

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

async def query_db(user_id):
    print("查 DB")
    return {"id": user_id, "name": "Alice"}

async def get_user(user_id):
    key = f"user:{user_id}"
    cached = await r.get(key)
    if cached is not None:
        return json.loads(cached)

    user = await query_db(user_id)
    await r.set(key, json.dumps(user), ex=300)    # 300 秒後過期
    return user

async def main():
    print(await get_user(1))
    print(await get_user(1))
    await r.aclose()

asyncio.run(main())
```

```text
查 DB
{'id': 1, 'name': 'Alice'}
{'id': 1, 'name': 'Alice'}
```

第二次直接從 cache 拿，沒有查 DB。

## 4.4 TTL 和 consistency

**TTL 是資料的有效時間，到期自動刪除。** cache 幾乎都要設，不然舊資料會一直留著，也會占滿 memory。

DB 更新了，cache 可能還是舊的。常見做法是**先更新 DB，再刪掉 cache**，下次讀取時自然會拿到新資料。刪除失敗或剛好有人同時讀寫，還是可能短暫不一致，這時靠 TTL 兜底。

所以 cache 適合**常讀、少改、能接受短暫舊資料**的內容。

## 4.5 cache 的三個經典問題

| 問題 | 發生什麼事 | 常見做法 |
|---|---|---|
| **penetration** | 一直查不存在的資料，每次都打到 DB | 把「查無資料」也存起來，TTL 設短一點 |
| **breakdown** | 一個很熱門的 key 過期，大量 request 同時打到 DB | 用 lock 只讓一個 request 去查 DB |
| **avalanche** | 大量 key 同時過期，或 Redis 掛了 | TTL 加一點隨機時間，錯開過期 |

## 4.6 為什麼 session 放 Redis

**有多台 server 時，session 放在其中一台的 memory，下一個 request 送到別台就找不到了。** 放 Redis 所有 server 都讀得到，重啟 server 也不會不見，還能用 TTL 自動登出。

## 4.7 為什麼快，資料會不會不見

- **為什麼快**：資料在 memory，data structure 簡單，而且主要用單一 thread 執行指令，省去 lock 的成本。單一指令也因此是 atomic。
- **會不會不見**：可以開啟 persistence。**RDB** 定期存 snapshot，**AOF** 記錄每個寫入指令。但當掉時還是可能遺失最後一小段資料，所以重要資料要以 DB 為準。
- **memory 滿了**：看設定的 eviction policy。當 cache 用時常設 `allkeys-lru`，優先淘汰最久沒用的 key。

最常見的錯是在 production 用 `KEYS *` 找 key，它會掃過全部的 key，期間其他指令都要等。改用 `SCAN` 分批找。
