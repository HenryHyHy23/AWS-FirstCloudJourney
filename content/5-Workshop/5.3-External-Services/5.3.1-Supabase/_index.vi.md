---
title: "Supabase"
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
---

## Mục tiêu

Tạo project Supabase riêng cho workshop và chuẩn bị cấu hình PostgreSQL, Auth để kết nối với backend Bite to Business.

## 1. Tạo project

1. Đăng nhập [Supabase Dashboard](https://supabase.com/dashboard) và chọn **New project**.
2. Chọn hoặc tạo organization, đặt tên project và tạo mật khẩu database.
3. Chọn region **Southeast Asia (Singapore)** nếu có, sau đó chọn gói phù hợp và tạo project.
4. Chờ project hoàn tất khởi tạo rồi mở dashboard.

![Dashboard project Supabase](/images/5-Workshop/5.3-External-Services/5.3.1-Supabase/5.3.1-step-1.png)

## 2. Chuẩn bị kết nối database

1. Trên dashboard, chọn **Connect** và chọn **Session pooler** để lấy thông tin kết nối. Chế độ này phù hợp khi backend cần kết nối IPv4; thông tin host và username lấy từ chính project.
2. Ghi lại host, port, tên database và username; lưu mật khẩu database tại nơi an toàn.
3. Backend sử dụng JDBC URL theo dạng `jdbc:postgresql://<pooler-host>:5432/postgres` và nhận username, password qua cấu hình riêng. Khi triển khai HTTPS/TLS database, bổ sung tham số SSL phù hợp với môi trường.

![Thông tin kết nối database](/images/5-Workshop/5.3-External-Services/5.3.1-Supabase/5.3.1-step-2.png)

## 3. Chuẩn bị API và Authentication

1. Mở **Project Settings → API Keys** để xem publishable key và secret key; lấy Project URL từ **Connect** hoặc cài đặt project.
2. Mở **Authentication** và kiểm tra cấu hình email phù hợp với luồng đăng ký, xác minh OTP và đặt mật khẩu của ứng dụng. Cấu hình URL của môi trường workshop tại phần URL Configuration khi domain sẵn sàng.
3. Ghi lại Project URL để cấu hình `SUPABASE_URL`, `SUPABASE_AUTH_ISSUER` và `SUPABASE_AUTH_JWK_SET_URI` của project. Project URL là `https://retniektrltcpakqixhx.supabase.co`; các địa chỉ Auth là `https://retniektrltcpakqixhx.supabase.co/auth/v1` và `https://retniektrltcpakqixhx.supabase.co/auth/v1/.well-known/jwks.json`.

## 4. Schema và dữ liệu

Backend dùng **Flyway** với migration trong `src/main/resources/db/migration`. Khi backend được cấu hình đúng và khởi động trên database thực hành, Flyway sẽ kiểm tra và chạy các migration cần thiết. Kiểm tra kết quả trong Supabase sau khi triển khai backend ở phần ECS.

Schema và dữ liệu sản phẩm là hai phần riêng. Nếu cần dữ liệu mẫu cho workshop, chuẩn bị nguồn dữ liệu được phép sử dụng và nhập riêng sau khi schema sẵn sàng.

## 5. Chuẩn bị biến cấu hình

Trong phần IAM và Secrets Manager, cấu hình các giá trị của project thực hành: `SUPABASE_DB_URL`, `SUPABASE_DB_USERNAME`, `SUPABASE_DB_PASSWORD`, `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`, `SUPABASE_AUTH_ISSUER` và `SUPABASE_AUTH_JWK_SET_URI`.

Che password, secret key và thông tin kết nối nhạy cảm trước khi chụp ảnh; secret key chỉ dùng ở backend.
