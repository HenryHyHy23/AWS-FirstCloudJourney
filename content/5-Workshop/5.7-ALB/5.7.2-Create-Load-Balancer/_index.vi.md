---
title: "Tạo Application Load Balancer"
weight: 2
chapter: false
pre: " <b> 5.7.2. </b> "
---

## Chuẩn bị

Hoàn thành target group ở 5.7.1 và chứng chỉ ACM trạng thái **Issued** ở 5.7.3 trước khi tạo listener HTTPS. Chọn tài khoản workshop, region `ap-southeast-1`.

## Tạo ALB

1. Mở **EC2 → Load Balancers → Create Load Balancer → Application Load Balancer → Create**.
2. Nhập **Name** `btb-backend-alb`, chọn **Internet-facing** và IP address type **IPv4**.
3. Tại **Network mapping**, chọn VPC `btb-vpc-vpc`; chọn hai Availability Zone `ap-southeast-1a`, `ap-southeast-1b` và public subnet tương ứng đã tạo ở 5.4.2.
4. Tại **Security groups**, chọn `btb-alb-sg` đã tạo ở 5.4.4; bỏ group mặc định nếu đang được chọn.
5. Trong **Listeners and routing**, cấu hình **HTTPS:443**, default action **Forward to** `btb-backend-tg`. Chọn certificate ACM tại Singapore đã cấp ở 5.7.3 và security policy `ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09` nếu Console cho phép. Mục 5.7.4 mô tả kiểm tra listener.
6. Kiểm tra lại cấu hình và chọn **Create load balancer**. Chờ trạng thái **Active**.

![Tạo Application Load Balancer](/images/5-Workshop/5.7-ALB/5.7.2-Create-Load-Balancer/5.7.2.png)

## Kiểm tra thuộc tính

Mở ALB → **Attributes** và kiểm tra **idle timeout 60 giây**, **HTTP/2 enabled** và **deletion protection enabled**. Bật deletion protection nếu đang tắt.

Ghi lại **DNS name** của ALB để cấu hình DNS ở 5.10.
