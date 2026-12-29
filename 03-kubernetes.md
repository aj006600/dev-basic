# 第 3 章 Kubernetes

> Docker 負責把 container 跑起來，Kubernetes（K8s）負責管理很多台機器上的很多個 container。你用 YAML 寫下想要的狀態，K8s 會一直把實際狀態調整成那樣。

## 3.1 觀念

- **cluster**：一整組由 K8s 管理的機器。
- **node**：cluster 裡的一台機器，Pod 就跑在上面。
- **control plane**：cluster 的大腦，決定 Pod 要跑在哪個 node，並維持想要的狀態。
- **self-healing**：container 掛掉會重啟，Deployment 的 Pod 不見了會自動補一個新的。
- **rolling update**：更新版本時逐步用新的 Pod 換掉舊的，服務不中斷。
- **scaling**：調整 Pod 的數量來應付流量。

## 3.2 常用物件

- **Pod**：K8s 最小的部署單位，裡面有一個或多個 container，通常是一個。Pod 隨時可能被換掉，IP 也會跟著變。
- **Deployment**：管理一組相同的 Pod，負責維持數量、更新版本和退版。平常不會直接建 Pod，而是建 Deployment。
- **Service**：給一組 Pod 一個固定的位址，並把流量分給它們。`ClusterIP` 只能在 cluster 內連（預設），`NodePort` 開在每個 node 的 port，`LoadBalancer` 用雲端的 load balancer 對外。
- **Ingress**：HTTP/HTTPS 的對外入口，依網域或路徑把流量轉給不同的 Service。
- **ConfigMap**：放一般設定，和 image 分開。
- **Secret**：放密碼、API key 等機密。預設只是 base64 編碼，不是加密。
- **Namespace**：把 cluster 裡的資源分組隔開，像 dev 和 prod。
- **PersistentVolumeClaim（PVC）**：跟 K8s 要一塊儲存空間，Pod 換掉資料還在。
- **StatefulSet**：類似 Deployment，但每個 Pod 有固定的名稱和自己的儲存空間，適合資料庫。
- **HPA（HorizontalPodAutoscaler）**：依 CPU 等用量自動增減 Pod 數量。

## 3.3 Pod 的重要設定

- **liveness probe**：檢查 container 是不是還活著，失敗就重啟 container。
- **readiness probe**：檢查 container 準備好了沒，失敗就先不把流量送過去，不會重啟。
- **requests**：保留給 container 的資源，K8s 用它決定 Pod 放得進哪個 node。
- **limits**：container 能用的資源上限。CPU 超過會被限速，記憶體超過會被砍掉（OOMKilled）。

## 3.4 常用指令

- **apply**：依照 YAML 建立或更新資源，像 `kubectl apply -f app.yaml`。
- **get**：列出資源，像 `kubectl get pods`。加 `-n` 指定 namespace。
- **describe**：看某個資源的詳細資訊和事件，Pod 起不來時先看這個。
- **logs**：看 Pod 的輸出，加 `-f` 持續追蹤，加 `--previous` 看重啟前的輸出。
- **exec**：在 Pod 裡執行指令，像 `kubectl exec -it mypod -- sh`。
- **port-forward**：把本機的 port 接到 Pod 或 Service，方便在本機測試。
- **scale**：調整 Pod 數量，像 `kubectl scale deployment myapp --replicas=3`。
- **rollout**：看更新進度（`rollout status`），或退回上一版（`rollout undo`）。
- **delete**：刪除資源。刪掉 Deployment 管的 Pod 會自動再長出來，要刪 Deployment 才會真的消失。
