---
title: "Tài khoản AWS và Region"
weight: 1
chapter: false
pre: " <b> 5.2.1. </b> "
---

## Mục tiêu

Tạo tài khoản AWS mới cho workshop, đăng nhập AWS Management Console và chọn region để triển khai tài nguyên.

## 1. Tạo tài khoản AWS

1. Truy cập [trang đăng ký AWS](https://portal.aws.amazon.com/billing/signup).
2. Chọn luồng tạo **AWS account** cho phép cấu hình đầy đủ dịch vụ và region.
3. Nhập email dùng cho **root user** và tên tài khoản AWS. Chọn xác minh email, lấy mã do AWS gửi và nhập mã để tiếp tục.
4. Tạo mật khẩu root theo yêu cầu trên màn hình.
5. Nhập thông tin liên hệ, thông tin thanh toán và thực hiện xác minh danh tính theo hướng dẫn của AWS.
6. Chờ email thông báo tài khoản đã được kích hoạt trước khi bắt đầu tạo tài nguyên. Nếu có bước xác minh hoặc kích hoạt chưa hoàn tất, làm theo thông báo từ AWS.

## 2. Đăng nhập AWS Console

1. Mở [AWS Management Console](https://console.aws.amazon.com/).
2. Đăng nhập bằng tài khoản vừa tạo để hoàn tất thiết lập ban đầu.
3. Xác nhận trang Console đã mở được. Tiếp theo, ở mục **5.2.2**, cấu hình MFA và danh tính quản trị riêng cho các thao tác hằng ngày.

![Đăng nhập AWS Console](/images/5-Workshop/5.2-Prerequisites/5.2.1-AWS-Account-And-Region/5.2.1-step-1.png)

## 3. Chọn region Singapore

1. Trên thanh điều hướng AWS Console, chọn tên **Region** đang hiển thị.
2. Chọn **Asia Pacific (Singapore)** — `ap-southeast-1`.
3. Kiểm tra lại tên region trên thanh điều hướng trước khi tạo tài nguyên trong các phần tiếp theo.

![Chọn region Singapore](/images/5-Workshop/5.2-Prerequisites/5.2.1-AWS-Account-And-Region/5.2.1-step-2.png)

Phần lớn tài nguyên workshop sử dụng `ap-southeast-1`. Khi cấu hình chứng chỉ ACM cho CloudFront, workshop sẽ chuyển sang **US East (N. Virginia)** — `us-east-1`. Một số dịch vụ AWS hoạt động toàn cầu và không phụ thuộc region được chọn trên Console.
