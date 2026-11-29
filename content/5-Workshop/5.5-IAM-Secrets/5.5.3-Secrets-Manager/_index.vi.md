---
title: "Tạo secret cho backend"
weight: 3
chapter: false
pre: " <b> 5.5.3. </b> "
---

## 1. Tạo secret

1. Tại region **Asia Pacific (Singapore)**, mở **Secrets Manager → Store a new secret**.
2. Chọn **Other type of secret** và **Key/value**. Thêm các khóa đã có giá trị từ project workshop; tên khóa phải khớp tên biến ứng dụng.
3. Chọn khóa mã hóa phù hợp, chọn **Next**, đặt secret name `btb-backend` và tạo secret.
4. Mở secret vừa tạo, ghi lại **Secret ARN** của tài khoản mới. Quay lại 5.5.1 để cấp quyền `secretsmanager:GetSecretValue` cho execution role.

{{% notice info %}}
**Kết quả mong đợi (minh họa)**

```text
Secret name:  btb-backend
Region:       ap-southeast-1
Secret ARN:   arn:aws:secretsmanager:ap-southeast-1:<ACCOUNT_ID>:secret:btb-backend-XXXXXX

Secret key                 Secret value
SUPABASE_DB_URL            jdbc:postgresql://<pooler-host>:5432/postgres?sslmode=require
SUPABASE_DB_USERNAME       ********
SUPABASE_DB_PASSWORD       ********
SUPABASE_PUBLISHABLE_KEY   ********
SUPABASE_SECRET_KEY        ********
CLOUDINARY_CLOUD_NAME      ********
CLOUDINARY_API_KEY         ********
CLOUDINARY_API_SECRET      ********
VIETMAP_SERVICES_KEY       ********
SPRING_MAIL_USERNAME       ********
SPRING_MAIL_PASSWORD       ********
SEPAY_BANK_ACCOUNT         ********
SEPAY_VIRTUAL_ACCOUNT      ********
SEPAY_WEBHOOK_SECRET       ********
SEPAY_API_TOKEN            ********
```
{{% /notice %}}

## 2. Các khóa cần chuẩn bị

| Nhóm              | Tên khóa                                                                                                   |
| ----------------- | ---------------------------------------------------------------------------------------------------------- |
| Supabase database | `SUPABASE_DB_URL`, `SUPABASE_DB_USERNAME`, `SUPABASE_DB_PASSWORD`                                          |
| Supabase API      | `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`                                                          |
| Cloudinary        | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`                                     |
| Vietmap           | `VIETMAP_SERVICES_KEY`                                                                                     |
| Email SMTP        | `SPRING_MAIL_USERNAME`, `SPRING_MAIL_PASSWORD`                                                             |
| SePay             | `SEPAY_BANK_ACCOUNT`, `SEPAY_VIRTUAL_ACCOUNT`, `SEPAY_WEBHOOK_SECRET`, `SEPAY_API_TOKEN` nếu dùng đối soát |

Các khóa trên được cấu hình trong secret `btb-backend`. Trước khi tạo ECS task, phải bảo đảm từng khóa được task tham chiếu thực sự tồn tại; thiếu khóa có thể khiến task không khởi động.
Các phần tử JSON trong secret sẽ được map riêng vào biến môi trường của container ở 5.8.3. Che giá trị bí mật khi chụp ảnh.
