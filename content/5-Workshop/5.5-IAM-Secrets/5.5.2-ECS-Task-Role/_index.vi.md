---
title: "ECS task role"
weight: 2
chapter: false
pre: " <b> 5.5.2. </b> "
---

## Tạo task role

1. Mở **IAM → Roles → Create role**.
2. Chọn **AWS service → Elastic Container Service → Elastic Container Service Task**.
3. Đặt tên `btb-backend-bedrock-role` và tạo role. Kiểm tra trust relationship cho phép `ecs-tasks.amazonaws.com` assume role.
4. Ghi lại role ARN của tài khoản workshop. Các policy Bedrock, EventBridge, SQS và giám sát sẽ được cấu hình ở 5.5.5 và hoàn thiện khi tài nguyên liên quan đã tồn tại.

![Tạo ECS task role](/images/5-Workshop/5.5-IAM-Secrets/5.5.2-ECS-Task-Role/5.5.2.png)

Ở phần ECS, chọn role này trong **Task role** và chọn `ecsTaskExecutionRole` trong **Task execution role**. Hai role phục vụ hai mục đích khác nhau.
