# 第 2 章 常用物件

> **Deployment** 管 Pod，**Service** 給 Pod 固定的位址，**Ingress** 讓外面用網址連進來。先記住這三個。

## 2.1 流量怎麼進來

```mermaid
flowchart LR
    user["使用者"] --> ing["Ingress"]
    ing --> svc["Service"]
    svc --> pods
    subgraph pods["一組相同的 Pod"]
        p1["Pod"]
        p2["Pod"]
    end
    dep["Deployment"] -.->|"管理"| pods
```

實線是流量，虛線是管理關係。流量不會經過 Deployment。

- **Deployment**：管理一組相同的 Pod，負責維持數量、更新版本和 rollback。平常不會直接建 Pod，而是建 Deployment。
- **Service**：給一組 Pod 一個固定的位址，並把流量分給它們。Pod 換掉 IP 就變了，所以要透過 Service 連。
- **Ingress**：HTTP/HTTPS 的對外入口，依 domain 或 path 把流量轉給不同的 Service。cluster 要先裝 Ingress controller 才會生效。

Deployment 不是直接管 Pod，中間還有一層 **ReplicaSet**：Deployment → ReplicaSet → Pod。ReplicaSet 負責維持 Pod 的數量；每次改版，Deployment 會建一個新的 ReplicaSet，舊的縮到 0 但留著，所以能 rollback。平常不用自己建 ReplicaSet。

## 2.2 Deployment 加 Service 的最小範例

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp
          image: myapp:1.0
          ports:
            - containerPort: 8000
---
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 8000
```

`port` 是 Service 的 port，`targetPort` 是 container 的 port。cluster 裡同一個 namespace 的其他 Pod，用 `http://myapp` 就能連到。

## 2.3 Label 和 Selector

**label 是貼在物件上的 key-value，selector 是用 label 篩選的條件。Deployment 和 Service 都靠它們找到 Pod。**

上面的範例裡，`app: myapp` 出現在三個地方：

| 位置 | 用途 |
|---|---|
| Pod 的 `template.metadata.labels` | 幫 Pod 貼 label |
| Deployment 的 `selector.matchLabels` | 認出哪些 Pod 歸它管 |
| Service 的 `selector` | 決定流量送給哪些 Pod |

最常見的錯是 Service 的 `selector` 和 Pod 的 label 沒對上：`apply` **不會報錯**，但 Service 找不到 Pod，就是連不到。Deployment 的 `matchLabels` 寫錯則會在 `apply` 時直接報錯。

用 label 查 Pod：

```bash
kubectl get pods -l app=myapp    # 只列出有這個 label 的 Pod
kubectl get pods --show-labels   # 列出每個 Pod 的 label
```

## 2.4 Service 的 type

| type | 從哪裡連得到 |
|---|---|
| `ClusterIP`（預設） | 只有 cluster 裡面 |
| `NodePort` | 外面用「node 的 IP:port」 |
| `LoadBalancer` | 外面用雲端 load balancer 的位址 |

對外的網站通常是 Ingress 加 `ClusterIP`。

## 2.5 Ingress 範例

**依 domain 和 path，把外面的 HTTP/HTTPS 流量轉給對應的 Service。** 接續 2.2 的 `myapp`：

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp
spec:
  ingressClassName: nginx        # 用哪個 Ingress controller，看 cluster 裝的是哪個
  rules:
    - host: myapp.example.com
      http:
        paths:
          - path: /
            pathType: Prefix     # 這個路徑開頭的都符合
            backend:
              service:
                name: myapp      # Service 的名稱
                port:
                  number: 80     # Service 的 port，不是 container 的 8000
```

使用者連 `http://myapp.example.com`，流量會這樣走：Ingress → Service `myapp:80` → Pod 的 `8000`。

多個服務可以共用一個 Ingress，像 `/api` 轉給後端、`/` 轉給前端，不用每個服務都開一個 `LoadBalancer`。

最常見的錯是 `port` 寫成 container 的 port。

## 2.6 設定和機密

- **ConfigMap**：放一般設定，和 image 分開，同一個 image 就能用在不同環境。
- **Secret**：放密碼、API key 等機密。**預設只是 base64 encoding，不是 encryption**，所以不要直接 commit 到 git。

兩個都可以用 environment variable 或檔案的方式給 Pod 用。用 environment variable 的話，改完設定要重啟 Pod 才會生效。

## 2.7 其他常見物件

- **Namespace**：把 cluster 裡的資源分組隔開，像 dev 和 prod。
- **PersistentVolumeClaim（PVC）**：跟 K8s 要一塊 storage，Pod 換掉資料還在。實際的那塊空間叫 PersistentVolume（PV）。
- **StatefulSet**：類似 Deployment，但每個 Pod 有固定的名稱和自己的 storage，適合資料庫。
- **Job** / **CronJob**：Job 跑一次性的工作，做完就結束，像資料庫 migration；CronJob 依 schedule 定時建立 Job，像每天的備份。
- **HPA（HorizontalPodAutoscaler）**：依 CPU 等用量自動增減 Pod 數量。
