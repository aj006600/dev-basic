# 第 2 章 Async 與 high concurrency

> 後端大部分的時間都在**等**：等資料庫、等外部 API、等 LLM。async 讓程式在等的時候先去處理別的 request。

## 2.1 先懂兩件事

- **asyncio**：單一 thread 靠 event loop 切換工作，遇到 `await` 需要等的時候，就先去做別的事。
- **GIL**：一般版的 CPython 同一時間只有一個 thread 在執行 Python 程式碼，所以多開 thread 不會讓計算變快。

| 工作類型 | 例子 | 怎麼處理 |
|---|---|---|
| **I/O-bound**（大多在等） | 查 DB、呼叫 LLM API | async，或 thread |
| **CPU-bound**（大多在算） | 影像處理、大量計算 | 多個 process |

## 2.2 同時等，不要一個一個等

```python
import asyncio
import time

async def call_api(name):
    await asyncio.sleep(1)    # 模擬等外部 API 1 秒
    return name

async def main():
    start = time.perf_counter()
    for name in ["a", "b", "c"]:
        await call_api(name)
    print(f"一個一個等：{time.perf_counter() - start:.0f} 秒")

    start = time.perf_counter()
    await asyncio.gather(call_api("a"), call_api("b"), call_api("c"))
    print(f"同時等：{time.perf_counter() - start:.0f} 秒")

asyncio.run(main())
```

```text
一個一個等：3 秒
同時等：1 秒
```

寫了 `await` 不代表會同時執行，要用 `asyncio.gather` 這類方法才會。

## 2.3 最常見的錯：卡住 event loop

**在 `async def` 裡用了不能 `await` 的等待，整個 event loop 都會停住，其他 request 也跟著等。**

| 會卡住 | 改用 |
|---|---|
| `time.sleep(1)` | `await asyncio.sleep(1)` |
| `requests.get(url)` | `httpx.AsyncClient` 的 `await client.get(url)` |
| synchronous 的 DB driver | async 的 driver |

找不到 async 版本時，用 `await asyncio.to_thread(func)` 丟到別的 thread 跑。在 FastAPI 也可以把 endpoint 寫成一般的 `def`，FastAPI 會自動放到 thread pool 執行。

## 2.4 throughput 和 latency

- **latency**：一個 request 要等多久。常看 **p95、p99**：p95 是 200 ms，代表 95% 的 request 在 200 ms 內完成。平均值會蓋掉少數很慢的 request。
- **throughput**：單位時間能處理多少 request，常用 QPS 或 RPS 表示。

async 主要提升的是 **throughput**。單一個 LLM 呼叫要 3 秒，用了 async 還是 3 秒，但等的時候可以處理別的 request。

## 2.5 流量變大怎麼辦

先量出 bottleneck 在哪，再選做法：

- **cache**：常讀的資料放 Redis，少查 DB，見[第 4 章](04-redis.md)。
- **connection pool**：重複使用已經建好的 DB connection，不用每次重新連，也能限制 connection 數量，避免把 DB 塞爆。
- **horizontal scaling**：多開 worker 或機器，前面用 load balancer 分流量。前提是服務要 stateless。
- **message queue**：很慢的工作先放進 queue，馬上回應使用者，再由背景的 worker 慢慢處理。
- **timeout 和 rate limit**：外部呼叫一定要設 timeout，避免一個慢的服務拖垮自己；用 rate limit 擋掉過量的 request。
