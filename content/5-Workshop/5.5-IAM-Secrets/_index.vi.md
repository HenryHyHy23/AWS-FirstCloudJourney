---
title: "IAM và Secrets Manager"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

## Mục tiêu

Tạo các IAM role cho ECS và chuẩn bị cấu hình, secret để backend kết nối database và các dịch vụ trong môi trường workshop.

## Nội dung thực hiện

1. [5.5.1 ECS execution role](./5.5.1-ecs-execution-role/): quyền khởi chạy container và đọc secret.
2. [5.5.2 ECS task role](./5.5.2-ecs-task-role/): quyền ứng dụng gọi AWS API.
3. [5.5.3 Secrets Manager](./5.5.3-secrets-manager/): tạo secret cho backend.
4. [5.5.4 Cấu hình ứng dụng](./5.5.4-application-configuration/): chuẩn bị biến môi trường và kết nối Supabase.
5. [5.5.5 Quyền dịch vụ](./5.5.5-service-permissions/): chuẩn bị quyền Bedrock, sự kiện và giám sát.
