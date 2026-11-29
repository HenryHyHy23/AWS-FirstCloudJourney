---
title: "Cấu hình ứng dụng"
weight: 4
chapter: false
pre: " <b> 5.5.4. </b> "
---

## 1. Kết nối Supabase

Chuẩn bị các giá trị của project Supabase:

| Biến                                              | Giá trị cần điền                                                                         |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `SUPABASE_DB_URL`                                 | JDBC URL, ví dụ `jdbc:postgresql://<pooler-host>:5432/postgres` và cấu hình SSL phù hợp. |
| `SUPABASE_DB_USERNAME`                            | Username từ Session pooler của project Supabase.                                              |
| `SUPABASE_DB_PASSWORD`                            | Mật khẩu database của project Supabase.                                                                   |
| `SUPABASE_URL`                                    | `https://retniektrltcpakqixhx.supabase.co`.                                                                         |
| `SUPABASE_AUTH_ISSUER`                            | `https://retniektrltcpakqixhx.supabase.co/auth/v1`.                                                                 |
| `SUPABASE_AUTH_JWK_SET_URI`                       | `https://retniektrltcpakqixhx.supabase.co/auth/v1/.well-known/jwks.json`.                                           |
| `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY` | Khóa của project Supabase; secret key chỉ dùng phía backend.                                  |

Cấu hình `SUPABASE_URL`, issuer và JWKS theo project Supabase. `SUPABASE_DB_URL` là JDBC URL.

| Biến | Giá trị |
| --- | --- |
| `APP_FRONTEND_BASE_URL` | `https://bite2business.cloud` |
| `APP_BACKEND_BASE_URL` | `https://api.bite2business.cloud` |
| `APP_CORS_ALLOWED_ORIGINS` | `https://bite2business.cloud,https://www.bite2business.cloud` |
| `APP_MAIL_FROM` | `no-reply@bite2business.cloud` |
| `SPRING_MAIL_HOST` | `email-smtp.ap-southeast-1.amazonaws.com` |

## 2. Domain và môi trường chạy

Ở ECS task, cấu hình `SPRING_PROFILES_ACTIVE=prod`, `APP_FRONTEND_BASE_URL`, `APP_BACKEND_BASE_URL` và `APP_CORS_ALLOWED_ORIGINS` theo domain workshop. Cấu hình `APP_MAIL_FROM` và `SPRING_MAIL_HOST` theo SES sau khi hoàn thành phần email. Profile `prod` yêu cầu `SPRING_MAIL_USERNAME` và `SPRING_MAIL_PASSWORD`; cần chuẩn bị credentials SMTP trước khi khởi chạy task với profile này.

Backend còn dùng `VIETMAP_SERVICES_KEY`, các biến `CLOUDINARY_*` và `SEPAY_*`. Các giá trị nhạy cảm lấy từ secret 5.5.3; domain frontend/backend được dùng trong biến môi trường thông thường. Frontend nhận `VITE_VIETMAP_TILEMAP_KEY` khi build ở phần 5.14.

## 3. Kiểm tra khi triển khai

Ở phần 5.8, map từng khóa secret và các biến vào container. Sau khi task chạy, kiểm tra health check và kết nối database; Flyway sẽ xử lý migration theo cấu hình backend. Chỉ kiểm tra tính năng email, bản đồ hoặc thanh toán sau khi dịch vụ tương ứng đã được thiết lập.

{{% notice info %}}
**Kết quả mong đợi (minh họa)**

```text
CloudWatch → /ecs/btb-backend → ecs/btb-backend/<task-id>

INFO  HikariPool-1 - Start completed.
INFO  Flyway: Successfully validated <n> migrations
INFO  Flyway: Schema "public" is up to date. No migration necessary.
INFO  Tomcat started on port 8080 (http) with context path '/'
INFO  Started GenerateUiBeApplication in <x> seconds

PS> curl.exe -s https://api.bite2business.cloud/api/health
{"status":"UP","service":"Bite to Business API"}
```
{{% /notice %}}
