---
title: "Internet Gateway và route table"
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
---

## 1. Tạo Internet Gateway

1. Trong VPC Console, chọn **Internet gateways → Create internet gateway**.
2. Đặt tên `btb-vpc-igw` và chọn **Create internet gateway**.
3. Chọn gateway vừa tạo → **Actions → Attach to VPC**; chọn `btb-vpc-vpc` và xác nhận.

![Tạo và gắn Internet Gateway](/images/5-Workshop/5.4-VPC/5.4.3-Internet-Gateways-And-Routes/5.4.3-step-1.png)

## 2. Cấu hình public route table

1. Chọn **Route tables → Create route table**; đặt tên `btb-vpc-rtb-public`, chọn `btb-vpc-vpc` và tạo.
2. Chọn route table → **Routes → Edit routes → Add route**. Nhập destination `0.0.0.0/0`, chọn target là Internet Gateway vừa tạo và lưu. Giữ route `10.0.0.0/16 → local`.
3. Trong **Subnet associations → Edit subnet associations**, chọn hai subnet public và lưu.

![Public route table](/images/5-Workshop/5.4-VPC/5.4.3-Internet-Gateways-And-Routes/5.4.3-step-2.png)

## 3. Cấu hình private route table

1. Tạo hai route table trong cùng VPC: `btb-vpc-rtb-private1-ap-southeast-1a` và `btb-vpc-rtb-private2-ap-southeast-1b`.
2. Gắn private subnet 1 vào private route table 1, và private subnet 2 vào private route table 2 qua **Subnet associations**.
3. Kiểm tra mỗi bảng giữ route local. Không thêm `0.0.0.0/0` tới Internet Gateway cho hai bảng private; S3 endpoint sẽ thêm route riêng ở bước 5.4.5.

![Gắn private subnet](/images/5-Workshop/5.4-VPC/5.4.3-Internet-Gateways-And-Routes/5.4.3-step-3.png)

Cấu hình tham chiếu không có NAT Gateway đang hoạt động. Public route và public IP vẫn cần được cấu hình cùng security group phù hợp để tài nguyên có thể kết nối.
