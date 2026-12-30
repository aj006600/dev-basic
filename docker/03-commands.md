# 第 3 章 Docker 常用指令

> 查問題最常用的四個：`ps` 看狀態、`logs` 看輸出、`exec` 進去看、`inspect` 看詳細設定。

## 3.1 image

- **build**：用 Dockerfile 建立 image，像 `docker build -t myapp:1.0 .`。
- **images**：列出本機的 image。
- **pull** / **push**：從 registry 下載，或上傳到 registry。
- **rmi**：刪除 image。
- **save** / **load**：把 image 匯出成檔案，再到另一台機器載入。用在沒有外網的環境：

```bash
docker save -o myapp.tar myapp:1.0    # 在有網路的機器匯出
docker load -i myapp.tar              # 在沒網路的機器載入
```

## 3.2 container

```bash
docker run -d --name myapp -p 8080:8000 -e LOG_LEVEL=info myapp:1.0
```

| 參數 | 意思 |
|---|---|
| `-d` | 背景執行 |
| `--name` | 取名字 |
| `-p 8080:8000` | **host port:container port** |
| `-e` | 設 environment variable |
| `-v` | 掛 volume 或資料夾 |
| `--gpus all` | 使用 host 的 NVIDIA GPU |

- **stop** / **start**：停止和重新啟動，container 還在。
- **rm**：刪除 container。

## 3.3 查看狀態

- **ps**：列出執行中的 container，加 `-a` 連停掉的也列出來。主要看 `STATUS` 和 `PORTS`。
- **logs**：看 container 的輸出，加 `-f` 持續追蹤。
- **exec**：在執行中的 container 裡執行指令，像 `docker exec -it myapp sh` 進去看。
- **inspect**：看 container 的所有詳細資料，像退出原因、mount、IP。
- **stats**：看 CPU 和 memory 用量。
