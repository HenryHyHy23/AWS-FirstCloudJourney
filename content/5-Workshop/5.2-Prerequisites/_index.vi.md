---
title: "Chuẩn bị"
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

## Mục tiêu

Chuẩn bị tài khoản, công cụ và thông tin cần thiết để triển khai môi trường thực hành Bite to Business trên AWS.

## 1. Tài khoản AWS

- Tạo một tài khoản AWS mới cho workshop và hoàn tất các bước xác minh tài khoản, thanh toán theo hướng dẫn của AWS.
- Bật xác thực đa yếu tố (MFA) cho tài khoản root. Thiết lập một danh tính quản trị riêng để đăng nhập và thực hành hằng ngày.
- Đăng nhập AWS Management Console và chọn **Asia Pacific (Singapore) — `ap-southeast-1`**. Đây là region chính của workshop. Chứng chỉ ACM cho CloudFront sẽ được tạo ở **US East (N. Virginia) — `us-east-1`** trong phần CloudFront.

## 2. Ngân sách

Budget thông thường gửi cảnh báo và có thể cập nhật trễ; không mặc định dừng tài nguyên khi vượt mức. ALB, ECS, CloudFront và các dịch vụ khác có thể phát sinh chi phí.

## 3. Mã nguồn và công cụ

Chuẩn bị quyền truy cập mã nguồn **Generate-UI-FE** và **Generate-UI-BE**, Git, Node.js/npm, Java 21, Docker và AWS CLI. Workshop sử dụng AWS Console cho cấu hình dịch vụ; một số bước build image và tải frontend cần công cụ dòng lệnh. Các phiên bản và lệnh cụ thể sẽ được hướng dẫn trong từng phần.

## 4. Dịch vụ và thông tin cần chuẩn bị

- **Supabase:** một project thực hành cho PostgreSQL và Auth, cùng thông tin kết nối riêng.
- **Cloudinary và Vietmap:** tài khoản và khóa API dùng cho môi trường thực hành.
- **SePay:** tài khoản và cấu hình thanh toán theo môi trường sẽ kiểm tra. Phần giới thiệu hiện chọn **Live**, nên giao dịch có thể sử dụng tiền thật.
- **Domain:** domain hoặc subdomain do bạn quản lý để cấu hình DNS, HTTPS và email.
- **GitHub:** quyền truy cập repository để cấu hình CI/CD.

Các dịch vụ và thông tin kết nối sẽ được thiết lập chi tiết ở phần 5.3.

## Các phần chuẩn bị

1. [5.2.1 Tài khoản AWS và region](./5.2.1-aws-account-and-region/)
2. [5.2.2 Quyền truy cập IAM và MFA](./5.2.2-iam-access-and-mfa/)
3. [5.2.3 Ngân sách và chi phí](./5.2.3-budget-and-costs/)
4. [5.2.4 Mã nguồn và công cụ](./5.2.4-source-code-and-tools/)
