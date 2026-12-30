# 第 3 章 服務之間的溝通

> 要馬上拿到結果，用 **REST 或 gRPC** 直接呼叫；不用馬上有結果，用 **message queue** 把訊息交出去就好。

## 3.1 TCP/IP

**IP 負責把封包送到對的機器，port 決定交給機器上的哪個程式，TCP 負責確保資料可靠。**

| | TCP | UDP |
|---|---|---|
| 連線 | 要先建立連線（three-way handshake） | 不用 |
| 可靠性 | 會重傳，保證順序 | 可能遺失、順序可能亂 |
| 延遲 | 較高 | 較低 |
| 適合 | API、資料庫、檔案傳輸 | 即時語音、視訊、DNS 查詢 |

three-way handshake：client 送 `SYN` → server 回 `SYN-ACK` → client 送 `ACK`，連線就建立了。

每次都重新建立連線會增加延遲，所以常重複使用連線，像 HTTP keep-alive 和 DB 的 connection pool。

## 3.2 REST 和 gRPC

**gRPC 讓你像呼叫函式一樣呼叫另一個服務。** 先在 `.proto` 檔定義有哪些函式和資料格式，再自動產生 client 和 server 的程式碼。

| | REST | gRPC |
|---|---|---|
| 資料格式 | 通常是 JSON，看得懂 | Protobuf，二進位，較小、解析較快 |
| 協定 | HTTP/1.1 或 HTTP/2 都可以 | HTTP/2 |
| 規格 | 不強制，常用 OpenAPI | 一定要有 `.proto`，型別固定 |
| streaming | 要另外用 SSE 或 WebSocket | 內建，可以雙向 |
| 瀏覽器 | 直接能用 | 不能直接用，要透過 gRPC-Web |
| 適合 | 對外的 API | 內部服務之間，要求低延遲 |

## 3.3 SSE 和 WebSocket

**一般的 HTTP 是 client 問一次、server 答一次。server 要持續推資料給瀏覽器時，就用 SSE 或 WebSocket。**

| | SSE | WebSocket |
|---|---|---|
| 方向 | 單向，server → client | 雙向 |
| 協定 | 一般的 HTTP | 先用 HTTP 建立，再升級成 WebSocket |
| 斷線重連 | 瀏覽器的 `EventSource` 內建 | 要自己處理 |
| 適合 | LLM 逐字輸出、通知、進度 | 聊天室、多人協作、遊戲 |

LLM 逐字輸出常用 SSE：使用者送出問題後，只需要 server 一直把文字推回來，單向就夠了，也比 WebSocket 簡單。

## 3.4 同步呼叫和 message queue

| | 同步呼叫（REST、gRPC） | message queue（Kafka、NATS） |
|---|---|---|
| 流程 | 送出後等對方回應 | 訊息交出去就繼續做別的事 |
| 對方掛了 | 呼叫會失敗 | 有保存訊息的話，恢復後可以繼續處理 |
| 流量突然變大 | 對方直接承受 | 先排隊，慢慢消化 |
| 代價 | 服務之間綁得比較緊 | 架構較複雜，結果不會馬上出來 |

**pub/sub**：publisher 把訊息發到某個主題，有訂閱的 subscriber 都會收到，雙方不需要知道對方是誰。

## 3.5 NATS 和 Kafka

| | NATS | Kafka |
|---|---|---|
| 定位 | 輕量、低延遲的訊息傳遞 | 保存大量事件，可以重複讀取 |
| 保存訊息 | 預設不保存，要開 **JetStream** | 預設就會保存一段時間 |
| 適合 | 微服務溝通、IoT、即時指令 | 資料管線、log、事件紀錄 |

基本的 NATS（Core NATS）只送給當下在線的 subscriber，**離線時的訊息就收不到了**。不能遺失的訊息要用 JetStream。

## 3.6 訊息會不會重複

- **at-most-once**：最多送一次，可能遺失。Core NATS 是這種。
- **at-least-once**：至少送一次，不會遺失但**可能重複**。最常用。
- **exactly-once**：剛好一次，最難做到，通常有條件限制。

用 at-least-once 時，處理訊息的程式要做成**冪等**：同一則訊息處理兩次，結果也一樣，像用訊息的 ID 檢查有沒有處理過。
