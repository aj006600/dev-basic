# 第 5 章 Docker 問題排除

> 先 `docker ps -a` 看狀態，再 `docker logs` 看最後幾行。大部分的原因都在 log 裡。

## 5.1 一啟動就退出，或一直重啟

1. `docker ps -a` 看狀態和 exit code。
2. `docker logs <container>` 看最後幾行，常見的是缺 environment variable、連不到資料庫。
3. exit code 137 代表被強制砍掉，常見原因是 memory 不夠。用 `docker inspect <container>` 看 `OOMKilled` 是不是 `true`。

## 5.2 container 在跑，外面卻連不到

1. `docker ps` 看 port 有沒有對應出來，像 `0.0.0.0:8080->8000/tcp`。
2. 進 container 連自己，確認程式有回應。
3. 確認程式聽的是 `0.0.0.0`，不是 `127.0.0.1`。**聽 `127.0.0.1` 的話，只有 container 自己連得到。**
4. 最後看 host 的 firewall。

## 5.3 container 之間連不到

- 位址寫成 `localhost` 了，要改用服務名稱，像 `db:5432`。
- 兩個 container 不在同一個 network。

## 5.4 改了程式卻沒生效

還在跑舊的 image。用 `docker compose up -d --build` 重新 build；不是用 Compose 的話，要重新 `build`，再刪掉舊的 container 重新 `run`。

## 5.5 常見 error message

| message | 原因 | 處理 |
|---|---|---|
| `port is already allocated` | host 的 port 被占用 | 用 `docker ps` 或 `ss -ltnp`（Mac 用 `lsof -i :8080`）找出是誰，或換一個 port |
| `Permission denied`（mount 資料夾） | container 的使用者沒有那個資料夾的 permission | `ls -ln` 看擁有者，再調整資料夾 permission 或 container 的使用者 |
| `no space left on device` | 硬碟滿了 | `docker system df` 看誰占空間，`docker system prune` 清掉沒在用的 |
| `exec format error` | image 的 CPU architecture 和機器不同，像 Mac（ARM）build 的拿到 x86 跑 | build 時加 `--platform linux/amd64` |
| `could not select device driver`（用 GPU 時） | host 沒裝好 NVIDIA Container Toolkit | 先在 host 跑 `nvidia-smi` 確認驅動，再安裝 Toolkit |

`docker system prune` 會刪掉所有停止的 container，執行前先確認沒有要留的。

## 5.6 container 連不到外網

公司內網很常見，通常是 DNS 或 proxy。先在 container 裡連一個外部網址看 error message；需要 proxy 的話，把 `HTTP_PROXY`、`HTTPS_PROXY` 傳進 container，內部位址放進 `NO_PROXY`。
