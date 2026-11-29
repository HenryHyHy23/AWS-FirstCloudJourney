---
title: "Domain Mắt Bão"
weight: 5
chapter: false
pre: " <b> 5.3.5. </b> "
---

## Mục tiêu

Chuẩn bị domain tại Mắt Bão để cấu hình DNS, HTTPS và email cho môi trường workshop trên AWS.

## 1. Kiểm tra domain tại Mắt Bão

1. Đăng nhập trang quản lý tài khoản [Mắt Bão](https://id.matbao.net/).
2. Mở danh sách tên miền và chọn domain dùng cho Project.

![Danh sách tên miền tại Mắt Bão](/images/5-Workshop/5.3-External-Services/5.3.5-Domain-Registrar/5.3.5-step-1.png)

## 2. Chọn domain cho workshop

- **Domain riêng:** dùng một domain mới và cấu hình nameserver của domain đó về hosted zone Route 53 trên tài khoản AWS thực hành.
- **Subdomain của domain hiện có:** ví dụ `workshop.example.com`. Tạo hosted zone cho subdomain trong tài khoản AWS, sau đó thêm bản ghi NS cho subdomain tại nơi đang quản lý DNS của domain cha.

## 3. Chuẩn bị nameserver

1. Ghi lại domain hoặc subdomain đã chọn cho workshop.
2. Ở phần 5.10, tạo **public hosted zone** trong Route 53. AWS sẽ cung cấp các nameserver trong bản ghi NS của hosted zone.
3. Nếu dùng domain riêng, cập nhật nameserver cho domain tại trang quản lý Mắt Bão. Nếu dùng subdomain, thêm bản ghi NS ủy quyền tại DNS của domain cha theo cấu hình ở bước 5.10.
4. Sau khi cập nhật, kiểm tra DNS đã phân giải đúng trước khi cấu hình chứng chỉ và kết nối ứng dụng.

![Nameserver của domain](/images/5-Workshop/5.3-External-Services/5.3.5-Domain-Registrar/5.3.5-step-2.png)
