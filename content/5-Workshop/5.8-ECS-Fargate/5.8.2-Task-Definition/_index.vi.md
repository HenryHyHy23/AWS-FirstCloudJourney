---
title: "Tạo task definition"
weight: 2
chapter: false
pre: " <b> 5.8.2. </b> "
---

## 1. Thiết lập task

1. Mở **Amazon ECS → Task definitions → Create new task definition**.
2. Nhập family `btb-backend`, chọn **AWS Fargate**, hệ điều hành **Linux**, kiến trúc **X86_64**, CPU **0.5 vCPU** và memory **2 GB**.
3. Chọn **Task role** `btb-backend-bedrock-role` và **Task execution role** `ecsTaskExecutionRole` đã tạo ở 5.5.

## 2. Thiết lập container

1. Nhập container name `btb-backend` và image URI từ ECR workshop, gồm tag commit SHA đã push.
2. Chọn container **Essential**. Thêm port mapping: container port `8080`, protocol **TCP**, app protocol **HTTP** nếu có tùy chọn.
3. Cấu hình log driver **awslogs**, log group `/ecs/btb-backend`, region `ap-southeast-1`, stream prefix `ecs`. Bật tùy chọn tạo log group; nếu muốn tạo trước, mở CloudWatch Logs và đặt retention **14 ngày**.
4. Tiếp tục phần **5.8.3** trên cùng màn hình để nhập biến và secrets; sau đó xem lại và chọn **Create** task definition.

![Cấu hình task definition](/images/5-Workshop/5.8-ECS-Fargate/5.8.2-Task-Definition/5.8.2.png)

Health check sử dụng target group ALB.
