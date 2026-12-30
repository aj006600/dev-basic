# 第 6 章 Kubernetes 問題排除

> 先 `kubectl get pods` 看狀態，再 `describe` 看 event，最後 `logs` 看輸出。

## 6.1 看狀態判斷方向

| 狀態 | 意思 | 先看什麼 |
|---|---|---|
| `Pending` | 還沒分配到 node，或還沒開始跑 | `describe` 的 event |
| `ImagePullBackOff` | image 拉不下來 | `describe` 的 event |
| `CrashLoopBackOff` | 程式啟動後一直掛掉 | `logs --previous` |
| `Running` 但 `READY` 是 `0/1` | readiness 沒通過 | `describe` 的 event 和 `logs` |

## 6.2 Pending

通常是 CPU、memory 或 GPU 不夠，沒有符合條件的 node，或 PVC 沒有對應到 storage。

## 6.3 ImagePullBackOff

依序檢查：

1. image 名稱和 tag 有沒有打錯。
2. 私有 registry 有沒有設定登入資訊（`imagePullSecrets`）。
3. node 連不連得到 registry，內網環境常見。

## 6.4 CrashLoopBackOff

1. `kubectl describe pod <pod>` 看上次的退出原因，是不是 `OOMKilled`。
2. `kubectl logs <pod> --previous` 看掛掉前的輸出。

常見原因是缺 environment variable 或 Secret、連不到資料庫、memory 上限太低，或 liveness probe 設錯。

## 6.5 Pod 正常，服務卻連不到

**由內往外，一段一段查：**

1. **Pod**：`kubectl port-forward pod/<pod> 8000:8000`，在本機連看看，確認程式有回應。
2. **Service**：`kubectl get endpointslices -l kubernetes.io/service-name=<service>`，看有沒有對應到 Pod。沒有的話，通常是 **label 沒對上**，或 Pod 還沒 ready。
3. **Ingress**：domain、path、Service 名稱和 port 有沒有寫對，最後看 firewall。

舊的寫法是 `kubectl get endpoints`，從 K8s 1.33 起標示為 deprecated。

## 6.6 本機正常，上線就壞

依序比對：environment variable 和 Secret、config file、image 版本、網路 permission、資源限制。

## 6.7 沒有外網的環境怎麼部署

在有網路的地方用 `docker save` 匯出 image，帶進去用 `docker load` 載入，再推到內部的 registry，YAML 的 image 改成內部 registry 的位址。
