---
title: "Security groups"
weight: 4
chapter: false
pre: " <b> 5.4.4. </b> "
---

## 1. Tạo security group cho ALB

1. Trong VPC Console, chọn **Security groups → Create security group**.
2. Nhập tên `btb-alb-sg`, mô tả và chọn VPC `btb-vpc-vpc`.
3. Thêm inbound rule **HTTPS**, TCP port `443`, source `0.0.0.0/0`. Giữ outbound mặc định **All traffic → 0.0.0.0/0** như cấu hình tham chiếu.
4. Chọn **Create security group** và ghi lại ID mới.

![Security group của ALB](/images/5-Workshop/5.4-VPC/5.4.4-Security-Groups/5.4.4-step-1.png)

## 2. Tạo security group cho ECS

1. Chọn **Create security group**, nhập tên `btb-ecs-sg`, mô tả và chọn cùng VPC.
2. Thêm inbound rule **Custom TCP**, port `8080`, source là security group `btb-alb-sg` vừa tạo.
3. Giữ outbound mặc định **All traffic → 0.0.0.0/0** và tạo security group.
4. Kiểm tra lại inbound rules của hai group. Ở các phần sau, gắn `btb-alb-sg` cho ALB và `btb-ecs-sg` cho ECS service.

![Security group của ECS](/images/5-Workshop/5.4-VPC/5.4.4-Security-Groups/5.4.4-step-2.png)

Security group của ALB cho phép HTTPS từ Internet. Các lớp bảo vệ và rule WAF sẽ được cấu hình riêng ở phần 5.13.
