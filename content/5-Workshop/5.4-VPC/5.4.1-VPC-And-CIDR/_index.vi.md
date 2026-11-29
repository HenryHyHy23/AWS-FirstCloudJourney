---
title: "Tạo VPC và CIDR"
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

## 1. Tạo VPC

1. Đăng nhập AWS Console và chọn **Asia Pacific (Singapore)** — `ap-southeast-1`.
2. Mở **VPC → Your VPCs → Create VPC**.
3. Tại **Resources to create**, chọn **VPC only** và nhập:

   | Thiết lập | Giá trị                                   |
   | --------- | ----------------------------------------- |
   | Name tag  | `btb-vpc-vpc`                             |
   | IPv4 CIDR | **IPv4 CIDR manual input**, `10.0.0.0/16` |
   | IPv6 CIDR | **No IPv6 CIDR block**                    |
   | Tenancy   | **Default**                               |

4. Chọn **Create VPC**.

![Tạo VPC](/images/5-Workshop/5.4-VPC/5.4.1-VPC-And-CIDR/5.4.1-step-1.png)

## 2. Cấu hình DNS

1. Trong **Your VPCs**, chọn `btb-vpc-vpc` → **Actions → Edit VPC settings**.
2. Bật **DNS resolution** và **DNS hostnames**, sau đó chọn **Save**.
3. Kiểm tra VPC ở trạng thái **Available**, CIDR `10.0.0.0/16` và hai tùy chọn DNS đã bật.

![Cấu hình DNS của VPC](/images/5-Workshop/5.4-VPC/5.4.1-VPC-And-CIDR/5.4.1-step-2.png)

Phần tiếp theo sẽ tạo subnet trong VPC này.
