---
title: "Build image backend"
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
---

Backend được đóng gói thành Docker image từ `Dockerfile` trong repository. Dockerfile sử dụng Maven và Java 21 để build ứng dụng, sau đó tạo runtime image cho backend.

## Ví dụ build thủ công

Ví dụ sau cần Docker Desktop đang chạy. Mở PowerShell trong thư mục backend chứa `Dockerfile` và chạy:

```powershell
git status --short
$btbImageTag = git rev-parse HEAD
docker build -t "generate-ui-be:$btbImageTag" .
docker image ls generate-ui-be
```

Nếu gắn tag theo commit SHA, hãy kiểm tra `git status` để biết image có chứa thay đổi chưa commit hay không. Quy trình triển khai dự án dùng GitHub Actions tự động build image ở phần 5.14.

## Build image cho ECS

Mở PowerShell tại thư mục mã nguồn backend (BE), nơi có `Dockerfile`. Để tạo image đầu tiên cho task ECS, chạy:

```powershell
docker build --platform linux/amd64 -t generate-ui-be:workshop .
```

{{% notice info %}}
**Kết quả mong đợi (minh họa)**

```text
PS> docker build --platform linux/amd64 -t generate-ui-be:workshop .
[+] Building 182.4s (14/14) FINISHED
 => naming to docker.io/library/generate-ui-be:workshop

PS> docker image ls generate-ui-be
REPOSITORY       TAG        IMAGE ID       CREATED          SIZE
generate-ui-be   workshop   3f2a1b9c8d7e   10 seconds ago   410MB
```
{{% /notice %}}
