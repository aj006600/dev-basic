# 第 3 章 服務之間的溝通

> 要馬上拿到結果，用 **REST 或 gRPC** 直接呼叫；不用馬上有結果，用 **message queue** 把 message 交出去就好。

## 3.1 TCP/IP

**IP 負責把 packet 送到對的機器，port 決定交給機器上的哪個程式，TCP 負責確保資料可靠。**

| | TCP | UDP |
|---|---|---|
| connection | 要先建立 connection（three-way handshake） | 不用 |
| 可靠性 | 會重傳，保證順序 | 可能遺失、順序可能亂 |
| latency | 較高 | 較低 |
| 適合 | API、資料庫、檔案傳輸 | 即時語音、視訊、DNS 查詢 |

three-way handshake：client 送 `SYN` → server 回 `SYN-ACK` → client 送 `ACK`，connection 就建立了。

每次都重新建立 connection 會增加 latency，所以常重複使用 connection，像 HTTP keep-alive 和 DB 的 connection pool。

## 3.2 REST 和 gRPC

**gRPC 讓你像呼叫 function 一樣呼叫另一個服務。** 先在 `.proto` 檔定義有哪些 function 和資料格式，再自動產生 client 和 server 的程式碼。

| | REST | gRPC |
|---|---|---|
| 資料格式 | 通常是 JSON，看得懂 | Protobuf，binary，較小、解析較快 |
| protocol | HTTP/1.1 或 HTTP/2 都可以 | HTTP/2 |
| 規格 | 不強制，常用 OpenAPI | 一定要有 `.proto`，type 固定 |
| streaming | 要另外用 SSE 或 WebSocket | 內建，可以雙向 |
| 瀏覽器 | 直接能用 | 不能直接用，要透過 gRPC-Web |
| 適合 | 對外的 API | 內部服務之間，要求低 latency |

## 3.3 資料格式：JSON、Protobuf、Avro

**JSON 看得懂、最通用；Protobuf 和 Avro 是 binary，比較小，而且要先用 schema 定義欄位和 type。**

| | JSON | Protobuf | Avro |
|---|---|---|---|
| 格式 | 文字 | binary | binary |
| schema | 不強制 | 必須有，寫在 `.proto` | 必須有，用 JSON 寫 |
| 大小 | 較大，每筆都帶欄位名稱 | 小 | 小 |
| 常見搭配 | REST API | gRPC | Kafka、data pipeline |

Kafka 常搭配 Avro，因為 message 量很大，省空間的效果明顯；有 schema 也能確保送和收的兩邊對欄位的認知一致。代價是看不懂原始內容，要先 decode。

## 3.4 SSE 和 WebSocket

**一般的 HTTP 是 client 問一次、server 答一次。server 要持續推資料給瀏覽器時，就用 SSE 或 WebSocket。**

| | SSE | WebSocket |
|---|---|---|
| 方向 | 單向，server → client | 雙向 |
| protocol | 一般的 HTTP | 先用 HTTP 建立，再升級成 WebSocket |
| 斷線後 reconnect | 瀏覽器的 `EventSource` 內建 | 要自己處理 |
| 適合 | LLM 逐字輸出、通知、進度 | 聊天室、多人協作、遊戲 |

LLM 逐字輸出常用 SSE：使用者送出問題後，只需要 server 一直把文字推回來，單向就夠了，也比 WebSocket 簡單。

## 3.5 Synchronous call 和 message queue

| | synchronous call（REST、gRPC） | message queue（RabbitMQ、Kafka、NATS） |
|---|---|---|
| 流程 | 送出後等對方回應 | message 交出去就繼續做別的事 |
| 對方掛了 | 呼叫會失敗 | 有保存 message 的話，恢復後可以繼續處理 |
| 流量突然變大 | 對方直接承受 | 先排隊，慢慢消化 |
| 代價 | 服務之間綁得比較緊 | 架構較複雜，結果不會馬上出來 |

**pub/sub**：publisher 把 message 發到某個 topic，有訂閱的 subscriber 都會收到，雙方不需要知道對方是誰。

## 3.6 RabbitMQ、Kafka 和 NATS

**RabbitMQ 像待辦清單，做完就劃掉；Kafka 像日誌本，讀完還留著；NATS 主打輕量、低 latency。**

| | RabbitMQ | Kafka | NATS |
|---|---|---|---|
| 定位 | 把工作分派給 worker | 保存大量 event，可以重複讀取 | 輕量、低 latency 的 message 傳遞 |
| 保存 message | 處理完通常就從 queue 刪除 | 處理完還留著，到保存期限才刪 | 預設不保存，要開 **JetStream** |
| 強項 | routing 靈活，可以依規則送到不同的 queue | throughput 高，可以重播 | 簡單、快 |
| 適合 | 背景工作，像寄信、產生報表 | data pipeline、log、event 紀錄 | microservice 溝通、IoT、即時指令 |

基本的 NATS（Core NATS）只送給當下在線的 subscriber，**離線時的 message 就收不到了**。不能遺失的 message 要用 JetStream。

## 3.7 Message 會不會重複

- **at-most-once**：最多送一次，可能遺失。Core NATS 是這種。
- **at-least-once**：至少送一次，不會遺失但**可能重複**。最常用。
- **exactly-once**：剛好一次，最難做到，通常有條件限制。

用 at-least-once 時，處理 message 的程式要做成 **idempotent**：同一則 message 處理兩次，結果也一樣，像用 message 的 ID 檢查有沒有處理過。
