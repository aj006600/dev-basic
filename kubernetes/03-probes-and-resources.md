# 第 3 章 Probe 與資源設定

> **liveness** 失敗會重啟，**readiness** 失敗只是不送流量。**requests** 決定 Pod 放得進哪個 node，**limits** 是用量上限。

## 3.1 三種 probe

| probe | 問的問題 | 失敗會怎樣 |
|---|---|---|
| `startupProbe` | 啟動完了嗎？ | 重啟 container |
| `livenessProbe` | 還活著嗎？ | 重啟 container |
| `readinessProbe` | 現在能接流量嗎？ | 從 Service 移除，**不重啟**，恢復後再加回來 |

`startupProbe` 只在啟動時用，成功之後另外兩個才開始，並持續檢查。啟動很慢的服務（像載入 LLM）要設，不然還在載入就可能被 liveness 當成掛掉。

```yaml
startupProbe:
  httpGet: { path: /health, port: 8000 }
  periodSeconds: 10
  failureThreshold: 30     # 最多等 10 × 30 = 300 秒
livenessProbe:
  httpGet: { path: /health, port: 8000 }
readinessProbe:
  httpGet: { path: /ready, port: 8000 }
```

最常見的錯是在 **liveness 裡檢查資料庫**：資料庫一斷，所有 Pod 都被重啟，但重啟也修不好資料庫。liveness 只檢查程式自己，必要的外部服務放在 readiness 檢查。

## 3.2 requests 和 limits

```yaml
resources:
  requests:
    cpu: 250m          # 1000m = 1 個 CPU
    memory: 256Mi
  limits:
    cpu: "1"
    memory: 512Mi
```

- **requests**：保留給 container 的資源，K8s 用它決定 Pod 放得進哪個 node。每個 node 都不夠放，Pod 就會停在 `Pending`。
- **limits**：能用的上限。**CPU 超過會變慢，memory 超過會被砍掉（OOMKilled）。**
