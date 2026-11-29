---
title: "Mạng và Load Balancer"
weight: 5
chapter: false
pre: " <b> 5.8.5. </b> "
---

## 1. Network configuration

Trong màn hình tạo service ở 5.8.4:

1. Chọn VPC `btb-vpc-vpc` và hai public subnet `btb-vpc-subnet-public1-ap-southeast-1a`, `btb-vpc-subnet-public2-ap-southeast-1b`.
2. Chọn security group `btb-ecs-sg`, bỏ group mặc định nếu được chọn.
3. Bật **Public IP / Auto-assign public IP**. Route và security group đã được chuẩn bị ở 5.4.

![Cấu hình mạng ECS](/images/5-Workshop/5.8-ECS-Fargate/5.8.5-Network-And-Load-Balancer/5.8.5-step-1.png)

## 2. Load balancing

1. Bật **Load balancing**, chọn **Application Load Balancer** và chọn ALB hiện có `btb-backend-alb`.
2. Chọn container `btb-backend:8080`, listener **HTTPS:443** và target group hiện có `btb-backend-tg`.
3. Đặt **Health check grace period** `300` giây; AWS sẽ cho task thời gian khởi động trước khi áp dụng kết quả health check cho service.
4. Xem lại các mục ở 5.8.4–5.8.5, chọn **Create** và chờ service tạo task.

![Gắn ALB vào ECS service](/images/5-Workshop/5.8-ECS-Fargate/5.8.5-Network-And-Load-Balancer/5.8.5-step-2.png)

Security group của task chỉ cho phép inbound TCP 8080 từ security group ALB. WAF của ALB được cấu hình sau ở 5.13.
