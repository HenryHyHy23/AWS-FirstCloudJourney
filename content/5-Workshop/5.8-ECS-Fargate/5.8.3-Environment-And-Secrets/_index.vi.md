---
title: "Biến môi trường và secrets"
weight: 3
chapter: false
pre: " <b> 5.8.3. </b> "
---

## 1. Biến môi trường container

Trong màn hình container của task definition, thêm các biến sau. Sử dụng domain và email của môi trường workshop. Workshop này dùng project Supabase.

| Biến                        | Giá trị                                                                  |
| --------------------------- | ------------------------------------------------------------------------ |
| `SPRING_PROFILES_ACTIVE`    | `prod`                                                                   |
| `JAVA_TOOL_OPTIONS`         | `-XX:MaxRAMPercentage=60`                                                |
| `APP_FRONTEND_BASE_URL`     | URL HTTPS frontend workshop                                              |
| `APP_BACKEND_BASE_URL`      | URL HTTPS API workshop                                                   |
| `APP_CORS_ALLOWED_ORIGINS`  | Các origin frontend được phép, phân cách bằng dấu phẩy                   |
| `APP_MAIL_FROM`             | Địa chỉ gửi thuộc domain đã xác minh SES                                 |
| `APP_MAIL_SUPPORT_EMAIL`    | Email hỗ trợ của workshop                                                |
| `SPRING_MAIL_HOST`          | `email-smtp.ap-southeast-1.amazonaws.com`                                |
| `SUPABASE_URL`              | https://retniektrltcpakqixhx.supabase.co                                 |
| `SUPABASE_AUTH_ISSUER`      | `https://retniektrltcpakqixhx.supabase.co/auth/v1`                       |
| `SUPABASE_AUTH_JWK_SET_URI` | `https://retniektrltcpakqixhx.supabase.co/auth/v1/.well-known/jwks.json` |

## 2. Map secret vào container

Map từng JSON key của secret vào biến container. Trong **Environment variables**, chọn loại **ValueFrom / Secrets Manager** theo giao diện Console và nhập ARN theo mẫu:

```text
<SECRET_ARN>:<JSON_KEY>::
```

Các key sử dụng:

- Database/Auth: `SUPABASE_DB_URL`, `SUPABASE_DB_USERNAME`, `SUPABASE_DB_PASSWORD`, `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`.
- SMTP: `SPRING_MAIL_USERNAME`, `SPRING_MAIL_PASSWORD`.
- Cloudinary/Vietmap: `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, `VIETMAP_SERVICES_KEY`.
- SePay: `SEPAY_BANK_ACCOUNT`, `SEPAY_VIRTUAL_ACCOUNT`, `SEPAY_WEBHOOK_SECRET`, `SEPAY_API_TOKEN` nếu sử dụng.

Chỉ tham chiếu key có thật trong secret; mỗi key được map riêng. `SPRING_MAIL_USERNAME` và `SPRING_MAIL_PASSWORD` cần có cho profile `prod`. Đảm bảo execution role có quyền đọc secret. Nếu thay giá trị secret, triển khai task mới để nhận giá trị mới.

![Biến môi trường và secrets](/images/5-Workshop/5.8-ECS-Fargate/5.8.3-Environment-And-Secrets/5.8.3.png)

## 3. Bật sự kiện và AI sau khi tạo dịch vụ

Cấu hình `APP_OUTBOX_ENABLED=true`, `APP_OUTBOX_RELAY_ENABLED=true`, `APP_OUTBOX_DEFAULT_DESTINATION=EVENTBRIDGE`, `APP_OUTBOX_EVENTBRIDGE_ENABLED=true`, `APP_OUTBOX_SQS_ENABLED=true`, bus `btb-events` và queue URL. Thêm URL, biến và policy ở 5.11. `BEDROCK_GUARDRAIL_ID` và `BEDROCK_GUARDRAIL_VERSION` điền theo Guardrail mới ở 5.12.

Để bắt đầu khi các tài nguyên đó chưa tồn tại, tạm để chức năng tương ứng tắt theo mặc định; sau 5.11–5.12 tạo revision và triển khai lại với cấu hình trên.
