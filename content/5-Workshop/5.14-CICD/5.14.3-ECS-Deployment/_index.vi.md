---
title: "Triển khai ECS"
weight: 3
chapter: false
pre: " <b> 5.14.3. </b> "
---

1. Trong workflow backend, kiểm tra `btb-cluster`, service `btb-backend-service` và container `btb-backend`.

2. Workflow lấy task definition hiện tại, thay image bằng tag commit SHA, đăng ký revision mới và cập nhật ECS service.

3. Trong **GitHub → Actions**, mở lần chạy và theo dõi bước **Update ECS service**.

4. Mở **ECS → Clusters → btb-cluster → Services → btb-backend-service**, kiểm tra deployment hoàn tất và task dùng image mới.

5. Trong target group `btb-backend-tg`, kiểm tra task **Healthy** và gọi `https://bite2business.cloud/api/health`.

![Ảnh cấu hình](/images/5-Workshop/5.14-CICD/5.14.3-ECS-Deployment/5.14.3.png)
