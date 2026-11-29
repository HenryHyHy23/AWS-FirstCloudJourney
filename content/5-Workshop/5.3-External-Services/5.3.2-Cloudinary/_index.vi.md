---
title: "Cloudinary"
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
---

## Mục tiêu

Chuẩn bị Cloudinary để backend Bite to Business tải lên và quản lý hình ảnh, bao gồm ảnh sản phẩm, ảnh đại diện và ảnh đánh giá.

## 1. Tạo tài khoản hoặc đăng nhập

1. Truy cập [Cloudinary](https://cloudinary.com/) và tạo tài khoản hoặc đăng nhập bằng tài khoản hiện có.
2. Mở Cloudinary Console và chọn product environment.
3. Tại dashboard, ghi lại **Cloud name** của environment.

## 2. Chuẩn bị API credentials

1. Từ dashboard, chọn **Go to API Keys**, hoặc mở **Settings → API Keys**.
2. Ghi lại **Cloud name**, **API Key** và **API Secret** của đúng environment. Nếu chưa có cặp khóa phù hợp, tạo theo hướng dẫn trên Console.
3. Lưu các giá trị tại nơi an toàn để cấu hình backend trong phần AWS Secrets Manager.

## 3. Kiểm tra Media Library

1. Mở **Media Library** trong Cloudinary Console.
2. Tải lên một ảnh mẫu dùng cho workshop và kiểm tra ảnh xuất hiện trong thư viện.
3. Sau khi backend đã kết nối ở phần triển khai ECS, thử tải ảnh qua ứng dụng và kiểm tra kết quả tại đây.

![Media Library](/images/5-Workshop/5.3-External-Services/5.3.2-Cloudinary/5.3.2.png)

## 4. Cấu hình cho backend

Backend sử dụng các biến `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY` và `CLOUDINARY_API_SECRET`. Các giá trị sẽ được đưa vào cấu hình môi trường thực hành ở phần IAM và Secrets Manager, sau đó gắn vào ECS task.
