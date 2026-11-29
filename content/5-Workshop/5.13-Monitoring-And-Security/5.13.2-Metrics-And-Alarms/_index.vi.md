---
title: "Metrics và alarms"
weight: 2
chapter: false
pre: " <b> 5.13.2. </b> "
---

## 1. Xem metrics

1. Mở **CloudWatch → Metrics → All metrics** tại Singapore.

2. Chọn **ECS → ClusterName, ServiceName → btb-cluster / btb-backend-service** để xem `CPUUtilization` và `MemoryUtilization`.

![CPU và memory của ECS service](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.2-Metrics-And-Alarms/5.13.2-step-1.png)

3. Chọn **ApplicationELB → Per AppELB Metrics → btb-backend-alb** để xem `RequestCount`, `TargetResponseTime`, `HTTPCode_ELB_5XX_Count`(chưa gặp lỗi nên không hiện trên alarms) và `HTTPCode_Target_5XX_Count`.

![Metric của ALB](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.2-Metrics-And-Alarms/5.13.2-step-2.png)

## 2. Tạo alarm

1. Mở **CloudWatch → Alarms → All alarms → Create alarm**, chọn metric ECS CPU của service.

2. Chọn statistic **Average**, period `5 minutes`, điều kiện **Greater than 85**, evaluation `2` periods.

3. Tại **Notification**, tạo hoặc chọn SNS topic và thêm email; xác nhận subscription trong email. Đặt alarm name `btb-backend-high-cpu`, tạo alarm.

4. Lặp lại cho memory: `btb-backend-high-memory`, threshold `85`, period `5 minutes`, evaluation `2`.

5. Tạo `btb-backend-alb-5xx` và `btb-backend-target-5xx` từ hai metric 5XX, statistic **Sum**, period `5 minutes`, threshold `5`, điều kiện lớn hơn hoặc bằng, evaluation `1`. Chọn cùng SNS topic.

6. Kiểm tra trạng thái alarm và xác nhận tài khoản nhận được thông báo kiểm thử SNS.

![Danh sách alarm](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.2-Metrics-And-Alarms/5.13.2-step-3.png)
