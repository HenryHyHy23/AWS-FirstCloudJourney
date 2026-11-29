---
title: "S3 Gateway VPC Endpoint"
weight: 5
chapter: false
pre: " <b> 5.4.5. </b> "
---

## 1. Tạo endpoint

1. Trong VPC Console tại **Asia Pacific (Singapore)**, chọn **Endpoints → Create endpoint**.
2. Nhập tên để nhận diện endpoint, ví dụ `btb-vpc-vpce-s3`. Chọn loại dịch vụ AWS và tìm `com.amazonaws.ap-southeast-1.s3` với loại **Gateway**.
3. Chọn VPC `btb-vpc-vpc`.
4. Ở **Route tables**, chọn hai bảng private `btb-vpc-rtb-private1-ap-southeast-1a` và `btb-vpc-rtb-private2-ap-southeast-1b`, giống cấu hình tham chiếu.
5. Chọn endpoint policy phù hợp với quyền truy cập S3 của môi trường; nếu dùng **Full access**, quyền thực tế vẫn phụ thuộc IAM và bucket policy. Kiểm tra cấu hình rồi chọn **Create endpoint**.

![Tạo S3 Gateway Endpoint](/images/5-Workshop/5.4-VPC/5.4.5-S3-Gateway-Endpoint/5.4.5.png)

## 2. Kiểm tra route

1. Chờ endpoint ở trạng thái **Available**.
2. Mở từng private route table và chọn tab **Routes**.
3. Kiểm tra route tới S3 prefix list đã được AWS thêm với target là endpoint vừa tạo. Giữ route `10.0.0.0/16 → local`.

Gateway endpoint cung cấp đường truy cập S3 cho tài nguyên dùng các route table đã chọn. Endpoint này không cung cấp đường ra Internet chung; ECS service hiện sử dụng public subnet và public IP.
