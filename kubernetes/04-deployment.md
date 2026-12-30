# 第 4 章 部署與更新

> 改 YAML 裡的 image 版本再 `apply`，Deployment 就會做 rolling update；出事用 `rollout undo` 退回上一版。

## 4.1 rolling update

**預設的更新方式：先起新的 Pod，準備好了再關掉舊的，服務不中斷。** 「準備好」是看 `readinessProbe`，沒設的話，container 一啟動就會收到流量。

```bash
kubectl apply -f app.yaml                  # 套用新版本
kubectl rollout status deployment/myapp    # 看更新進度
kubectl rollout undo deployment/myapp      # 退回上一版
```

另一種方式是 `Recreate`：先關掉全部舊的，再起新的，中間會短暫停機。只有一張 GPU 的模型服務通常用這種，因為 GPU 還被舊的 Pod 占著，新的 Pod 起不來。

## 4.2 啟動順序

**K8s 沒有 Compose 的 `depends_on`。** 做法不是控制順序，而是讓服務能等：

- 被依賴的服務設 `readinessProbe`，還沒準備好就不會收到流量。
- 呼叫的那一方連線失敗時要能 retry。

## 4.3 多個環境：Kustomize

**共用的設定放 `base`，dev、prod 只寫自己不一樣的地方（overlay）。**

```text
base/
  deployment.yaml
  service.yaml
  kustomization.yaml
overlays/
  dev/kustomization.yaml
  prod/kustomization.yaml
```

`overlays/prod/kustomization.yaml`：

```yaml
resources:
  - ../../base
images:
  - name: myapp
    newTag: "1.1"
replicas:
  - name: myapp
    count: 3
```

用 `kubectl apply -k overlays/prod` 套用。另一個常見的工具是 **Helm**，用 template 加參數產生 YAML，常用來安裝別人包好的服務。

## 4.4 GitOps 和 Argo CD

**把 YAML 放在 git，由工具自動讓 cluster 和 git 保持一致。** Argo CD 是常見的工具。

- **OutOfSync**：cluster 和 git 不一樣，還沒套用或套用失敗，看 sync 的 error message。
- **Synced 但 Degraded**：YAML 套用了，但服務不正常，照[第 6 章](06-troubleshooting.md)查 Pod。

rollback 要改 git，不要直接改 cluster：git 沒改，兩邊就不一致，開了 self-heal 還會被改回來。
