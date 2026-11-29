---
title: "ECS Service Auto Scaling"
weight: 6
chapter: false
pre: " <b> 5.8.6. </b> "
---

## Cấu hình scaling

1. Mở **ECS → Clusters → btb-cluster → Services → btb-backend-service** và chọn **Update service**.
2. Tại **Service auto scaling**, bật điều chỉnh desired count. Đặt minimum tasks `1`, maximum tasks `3`.
3. Tạo **Target tracking scaling policy** tên `btb-cpu-60`; chọn metric **ECSServiceAverageCPUUtilization** và target value `60` (%).
4. Đặt **Scale-out cooldown** `180` giây và **Scale-in cooldown** `300` giây; giữ scale-in được bật.
5. Xem lại và lưu cập nhật. Kiểm tra policy và hai CloudWatch alarm do target tracking quản lý.

![Cấu hình ECS auto scaling](/images/5-Workshop/5.8-ECS-Fargate/5.8.6-Auto-Scaling/5.8.6.png)
