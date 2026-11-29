---
title: "Đẩy image lên ECR"
weight: 3
chapter: false
pre: " <b> 5.6.3. </b> "
---

Sau khi build, image được đẩy vào repository ECR `generate-ui-be`. Trong dự án, GitHub Actions thực hiện việc này tự động.

## Ví dụ push thủ công

Ví dụ sau yêu cầu image local từ 5.6.2, Docker đang chạy và AWS CLI đã đăng nhập profile `btb-workshop`. Mở PowerShell tại thư mục backend; thay `<ACCOUNT_ID>` bằng ID tài khoản workshop hoặc sao chép repository URI từ 5.6.1.

```powershell
aws sts get-caller-identity --profile btb-workshop
$btbRepositoryUri = '<ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/generate-ui-be'
$btbRegistry = $btbRepositoryUri.Split('/')[0]
$btbImageTag = git rev-parse HEAD
aws ecr get-login-password --region ap-southeast-1 --profile btb-workshop | docker login --username AWS --password-stdin $btbRegistry
docker tag "generate-ui-be:$btbImageTag" "${btbRepositoryUri}:$btbImageTag"
docker push "${btbRepositoryUri}:$btbImageTag"
```

Kiểm tra ID tài khoản trong kết quả lệnh đầu tiên trước khi push. Sau đó có thể xem image tại **Amazon ECR → Repositories → generate-ui-be**. Phần **5.14 CI/CD** cấu hình luồng build và push tự động.

## Push image workshop

```powershell
docker tag generate-ui-be:workshop 357646930356.dkr.ecr.ap-southeast-1.amazonaws.com/generate-ui-be:workshop
docker push 357646930356.dkr.ecr.ap-southeast-1.amazonaws.com/generate-ui-be:workshop
```

Chọn image tag `workshop` trong task definition ở mục 5.8.2.

{{% notice info %}}
**Kết quả mong đợi (minh họa)**

```text
PS> docker push 357646930356.dkr.ecr.ap-southeast-1.amazonaws.com/generate-ui-be:workshop
The push refers to repository [357646930356.dkr.ecr.ap-southeast-1.amazonaws.com/generate-ui-be]
5f70bf18a086: Pushed
9c1b6dd6c1e6: Pushed
...
workshop: digest: sha256:4b8e…c21a size: 2203

ECR → generate-ui-be → Images
Image tag   Pushed at                    Size (MB)
workshop    November 29, 2026, 00:52     ~150
```
{{% /notice %}}
