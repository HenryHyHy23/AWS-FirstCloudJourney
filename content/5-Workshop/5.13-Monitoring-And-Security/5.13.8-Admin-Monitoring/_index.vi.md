---
title: "Giám sát trong Admin"
weight: 8
chapter: false
pre: " <b> 5.13.8. </b> "
---

1. Trong IAM role `btb-backend-bedrock-role`, hoàn tất policy `btb-cloudwatch-read-metrics` và `btb-admin-monitoring-read-logs` theo 5.5.5; điền ARN log group, RUM, Athena, Glue và S3 workshop.

2. Mở ECS task definition `btb-backend` → tạo revision. Đặt `MONITORING_ECS_CLUSTER=btb-cluster`, `MONITORING_ECS_SERVICE=btb-backend-service`, `MONITORING_RUM_APP=btb-frontend-performance`, `MONITORING_LOG_GROUP=/ecs/btb-backend`.

3. Đặt `MONITORING_ALB_DIMENSION=app/btb-backend-alb/5ff902c612d085b3` và `MONITORING_ATHENA_OUTPUT=s3://btb-alb-logs-357646930356-ap-southeast-1-an/athena-results/admin-monitoring/`.

4. Triển khai revision, đăng nhập admin → mở tab giám sát hệ thống; đối chiếu request, lỗi, latency và frontend events với CloudWatch và Athena.

![Ảnh cấu hình](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.8-Admin-Monitoring/5.13.8.png)
