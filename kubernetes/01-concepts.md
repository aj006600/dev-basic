# 第 1 章 Kubernetes 觀念

> Docker 負責把 container 跑起來，Kubernetes（K8s）負責管理很多台機器上的很多個 container。你用 YAML 寫下**想要的狀態**，K8s 會一直把實際狀態調整成那樣。

## 1.1 架構

**cluster 裡有很多 node，node 上跑 Pod，Pod 裡面是 container。**

```mermaid
flowchart LR
    user["kubectl"] -->|"送出 YAML"| cp
    subgraph cluster["cluster"]
        cp["control plane"]
        subgraph node1["node"]
            subgraph pod1["Pod"]
                a1["container A"]
            end
            subgraph pod2["Pod"]
                b1["container B"]
            end
        end
        subgraph node2["node"]
            subgraph pod3["Pod"]
                a2["container A"]
            end
            subgraph pod4["Pod"]
                c1["container C"]
            end
        end
        cp -->|"分配 Pod"| node1
        cp -->|"分配 Pod"| node2
    end
```

你只說要跑哪些 container、各要幾個，**跑在哪個 node 由 K8s 決定**。圖中的 container A 要兩個，就被分到兩個 node。

- **cluster**：一整組由 K8s 管理的機器。
- **control plane**：cluster 的大腦，決定 Pod 要跑在哪個 node，並維持想要的狀態。`kubectl` 的 request 都是送到它的 **API server**。
- **node**（worker）：實際跑 Pod 的機器，上面的 **kubelet** 負責把 Pod 跑起來。
- **Pod**：K8s 最小的部署單位，裡面有一個或多個 container，通常是一個。同一個 Pod 的 container 共用網路，可以用 `localhost` 互連。
- **registry**：放 image 的地方，node 從這裡拉 image。

## 1.2 K8s 幫你做什麼

- **self-healing**：container 掛掉會重啟，Deployment 的 Pod 不見了會自動補一個新的。
- **rolling update**：更新版本時逐步用新的 Pod 換掉舊的，服務不中斷。
- **scaling**：調整 Pod 的數量來應付流量，可以手動，也可以用 HPA 自動調整。
- **load balancing**：Service 把流量分給多個 Pod。

scaling 和 load balancing 不一樣：前者是**增減 Pod 的數量**，後者是**把流量分給現有的 Pod**。

## 1.3 Pod 的狀態

- **Pending**：還沒開始跑，可能在等資源，或還在拉 image。
- **Running**：已經放到 node 上，至少一個 container 在跑。**不代表服務已經準備好**，要看 `READY` 欄位。
- **Succeeded**：正常跑完結束，`kubectl get pods` 顯示 `Completed`，常見於一次性的工作。
- **Failed**：結束了，而且有 container 失敗。
