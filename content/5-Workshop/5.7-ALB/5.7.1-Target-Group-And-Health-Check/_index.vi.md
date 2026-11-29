---
title: "Target group và health check"
weight: 1
chapter: false
pre: " <b> 5.7.1. </b> "
---

## 1. Tạo target group

1. Chọn region `ap-southeast-1`, mở **EC2 → Target Groups → Create target group**.
2. Ở **Choose a target type**, chọn **IP addresses**; ECS Fargate sử dụng mạng `awsvpc` và đăng ký IP của task.
3. Nhập **Target group name** `btb-backend-tg`, protocol **HTTP**, port **8080** và chọn VPC `btb-vpc-vpc`.
4. Chọn protocol version **HTTP1**; phần health check chọn protocol **HTTP** và path `/api/health`.
5. Trong **Advanced health check settings**, nhập:

| Thiết lập           | Giá trị   |
| ------------------- | --------- |
| Healthy threshold   | `5`       |
| Unhealthy threshold | `2`       |
| Timeout             | `5` giây  |
| Interval            | `30` giây |
| Success codes       | `200`     |

6. Chọn **Next**. Chưa cần đăng ký IP thủ công: ECS service sẽ đăng ký task ở phần 5.8. Chọn **Create target group**.

![Tạo target group](/images/5-Workshop/5.7-ALB/5.7.1-Target-Group-And-Health-Check/5.7.1.png)
