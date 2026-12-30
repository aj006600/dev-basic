# 第 5 章 kubectl 常用指令

> 查問題最常用的四個：`get` 看狀態、`describe` 看 event、`logs` 看輸出、`exec` 進去看。

## 5.1 查看

- **get**：列出資源，像 `kubectl get pods`。加 `-n` 指定 namespace，加 `-o wide` 看 IP 和 node。
- **describe**：看某個資源的詳細資訊和 event，像 `kubectl describe pod mypod`。Pod 起不來時先看這個。
- **logs**：看 Pod 的輸出，加 `-f` 持續追蹤，加 `--previous` 看重啟前的輸出。
- **exec**：在 Pod 裡執行指令，像 `kubectl exec -it mypod -- sh`。
- **top**：看 CPU 和 memory 用量，像 `kubectl top pod`。cluster 要有裝 metrics-server。
- **port-forward**：把本機的 port 接到 Pod 或 Service，方便在本機測試，像 `kubectl port-forward service/myapp 8080:80`。

## 5.2 修改

- **apply**：依照 YAML 建立或更新資源，像 `kubectl apply -f app.yaml`。
- **scale**：調整 Pod 數量，像 `kubectl scale deployment myapp --replicas=3`。
- **rollout**：`rollout status` 看更新進度，`rollout undo` 退回上一版，`rollout restart` 重啟所有 Pod。
- **delete**：刪除資源。刪掉 Deployment 管的 Pod 會自動再長出來，要刪 Deployment 才會真的消失。

執行前先用 `kubectl config current-context` 確認連的是哪個 cluster，避免改到 production。

## 5.3 和 Docker 對照

| 要做什麼 | Docker | Kubernetes |
|---|---|---|
| 看有什麼在跑 | `docker ps` | `kubectl get pods` |
| 看輸出 | `docker logs` | `kubectl logs` |
| 進去看 | `docker exec -it` | `kubectl exec -it` |
| 看詳細狀態 | `docker inspect` | `kubectl describe` |
| 看資源用量 | `docker stats` | `kubectl top pod` |
