---
title: "Amazon ECS Fargate"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

## Mục tiêu

Triển khai backend Spring Boot trên ECS Fargate, kết nối ALB và cấu hình auto scaling.

## Chuẩn bị

- VPC, subnet, security group và IAM role từ phần 5.4–5.5; target group và listener từ 5.7.
- Image backend đã được build và push lên ECR `generate-ui-be` theo mục 5.6.2 và 5.6.3.
- Cấu hình Supabase và các secret cần thiết của workshop; `prod` yêu cầu SMTP username/password. Các dịch vụ chưa tạo như EventBridge và Guardrail cần hoàn thiện ở 5.11–5.12 trước khi bật và kiểm tra chức năng tương ứng.

## Nội dung

1. [5.8.1 Tạo cluster](./5.8.1-create-cluster/)
2. [5.8.2 Task definition](./5.8.2-task-definition/)
3. [5.8.3 Biến môi trường và secrets](./5.8.3-environment-and-secrets/)
4. [5.8.4 ECS service](./5.8.4-create-service/)
5. [5.8.5 Mạng và Load Balancer](./5.8.5-network-and-load-balancer/)
6. [5.8.6 Auto Scaling](./5.8.6-auto-scaling/)

Task definition ở 5.8.2 và cấu hình container ở 5.8.3 thực hiện trong cùng màn hình trước khi chọn **Create**. Tương tự, cấu hình mạng và ALB ở 5.8.5 là một phần màn hình tạo service ở 5.8.4.
