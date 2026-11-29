---
title: "Tạo public và private subnet"
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

## 1. Chuẩn bị subnet

Tạo bốn subnet theo cấu hình tham chiếu. Ký hiệu Availability Zone có thể ánh xạ khác giữa các tài khoản; trong workshop chọn hai zone hiển thị là `ap-southeast-1a` và `ap-southeast-1b` của tài khoản mới.

| Tên subnet                                | Availability Zone | IPv4 CIDR       |
| ----------------------------------------- | ----------------- | --------------- |
| `btb-vpc-subnet-public1-ap-southeast-1a`  | `ap-southeast-1a` | `10.0.0.0/20`   |
| `btb-vpc-subnet-public2-ap-southeast-1b`  | `ap-southeast-1b` | `10.0.16.0/20`  |
| `btb-vpc-subnet-private1-ap-southeast-1a` | `ap-southeast-1a` | `10.0.128.0/20` |
| `btb-vpc-subnet-private2-ap-southeast-1b` | `ap-southeast-1b` | `10.0.144.0/20` |

## 2. Tạo các subnet

1. Trong VPC Console, chọn **Subnets → Create subnet**.
2. Tại **VPC ID**, chọn `btb-vpc-vpc`.
3. Nhập tên, Availability Zone và IPv4 CIDR của từng subnet theo bảng; dùng **Add new subnet** hoặc tạo từng subnet riêng.
4. Chọn **Create subnet** và kiểm tra cả bốn subnet ở trạng thái **Available**.

![Danh sách subnet](/images/5-Workshop/5.4-VPC/5.4.2-Public-Private-Subnets/5.4.2.png)
