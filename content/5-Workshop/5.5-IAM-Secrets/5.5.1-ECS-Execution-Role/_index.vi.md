---
title: "ECS execution role"
weight: 1
chapter: false
pre: " <b> 5.5.1. </b> "
---

## 1. Tạo role

1. Trong AWS Console, mở **IAM → Roles → Create role**.
2. Chọn **AWS service**, use case **Elastic Container Service → Elastic Container Service Task**, sau đó chọn **Next**.
3. Gắn policy AWS quản lý **AmazonECSTaskExecutionRolePolicy** và tiếp tục.
4. Đặt tên `ecsTaskExecutionRole` và tạo role. Nếu tên đã tồn tại trong tài khoản mới, mở role đó và kiểm tra trust relationship cùng policy trước khi sử dụng.

![Tạo ECS execution role](/images/5-Workshop/5.5-IAM-Secrets/5.5.1-ECS-Execution-Role/5.5.1.png)

## 2. Cấp quyền đọc secret

Sau khi tạo secret `btb-backend` tại mục 5.5.3, quay lại role → **Add permissions → Create inline policy**. Dán JSON sau và lưu policy tên `ReadBtbBackendSecret`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:ap-southeast-1:357646930356:secret:btb-backend-BZhTb0"
    }
  ]
}
```

Khi tạo secret ở mục 5.5.3, giữ khóa mặc định của Secrets Manager (aws/secretsmanager).
Execution role chỉ cần quyền secretsmanager:GetSecretValue cho secret đó như hướng dẫn.
Không cần thêm policy kms:Decrypt riêng cho trường hợp này.
