# 第 5 章 安全基礎

> **encoding 誰都能還原，encryption 有 key 才能還原，hash 不能還原。** 存密碼用 hash，不用 encryption。

## 5.1 hash、encryption、encoding 的差別

| | 目的 | 能還原嗎 | 例子 |
|---|---|---|---|
| **encoding** | 換一種表示方式，方便傳輸 | 可以，不需要 key | base64、UTF-8 |
| **encryption** | 不讓別人看到內容 | 可以，要有 key | HTTPS、AES |
| **hash** | 確認內容有沒有變 | 不行 | SHA-256、存密碼 |

最常見的錯是把 base64 當成 encryption。K8s 的 Secret 預設只是 base64，任何人拿到都能還原。

## 5.2 hash 和 SHA-256

**hash 把任意長度的資料，算成固定長度的值。** 同樣的輸入一定得到同樣的結果，內容差一個字，結果就完全不同：

```python
import hashlib

print(hashlib.sha256(b"hello").hexdigest()[:16])
print(hashlib.sha256(b"hello").hexdigest()[:16])
print(hashlib.sha256(b"hellO").hexdigest()[:16])
```

```text
2cf24dba5fb0a30e
2cf24dba5fb0a30e
04a6f55face2f46b
```

SHA 是一組標準的 hash 演算法，最常用的是 **SHA-256**：

- **Docker image 的 digest**：`sha256:...`，確認拿到的是同一個 image。
- **JWT 的 signature**：常見的 HS256 是用 SHA-256 加上 secret key 算出來的，內容被改過就對不上。
- **Git 的 commit ID**：也是 hash，不過預設用的是較舊的 SHA-1。

## 5.3 密碼怎麼存

**不存原文，存 hash，而且要用專門存密碼的演算法，像 Argon2 或 bcrypt。**

不直接用 SHA-256，是因為它**太快**，攻擊者可以很快試完大量密碼。Argon2 和 bcrypt 刻意設計得慢，還會自動加上 **salt**：每個密碼各自混入一段隨機值，兩個人用同樣的密碼，存下來的 hash 也不一樣。

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher()
hash1 = ph.hash("my-password")
hash2 = ph.hash("my-password")
print(hash1 == hash2)    # salt 不同，hash 就不同

print(ph.verify(hash1, "my-password"))
try:
    ph.verify(hash1, "wrong")
except VerifyMismatchError:
    print("密碼錯誤")
```

```text
False
True
密碼錯誤
```

登入時不是把 hash 還原，而是把使用者輸入的密碼用同樣的方式再算一次，比對結果。

## 5.4 HTTPS

**HTTPS 是 HTTP 加上 TLS encryption。** 它做三件事：別人看不到傳輸的內容、內容被改過會被發現，並且用 certificate 確認連到的是真的網站。

HTTPS 只保護**傳輸的過程**，資料到了 server 之後要另外保護，所以密碼還是要做 hash。
