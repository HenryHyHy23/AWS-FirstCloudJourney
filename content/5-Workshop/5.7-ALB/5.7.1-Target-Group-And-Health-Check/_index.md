---
title: "Target group and health check"
weight: 1
chapter: false
pre: " <b> 5.7.1. </b> "
---

## 1. Create the target group

1. Select region `ap-southeast-1` and open **EC2 → Target Groups → Create target group**.
2. Under **Choose a target type**, select **IP addresses**; ECS Fargate uses `awsvpc` networking and registers task IPs.
3. Enter **Target group name** `btb-backend-tg`, protocol **HTTP**, port **8080**, and select VPC `btb-vpc-vpc`.
4. Choose protocol version **HTTP1**; set health check protocol to **HTTP** and path to `/api/health`.
5. In **Advanced health check settings**, enter:

| Setting             | Value        |
| ------------------- | ------------ |
| Healthy threshold   | `5`          |
| Unhealthy threshold | `2`          |
| Timeout             | `5` seconds  |
| Interval            | `30` seconds |
| Success codes       | `200`        |

6. Choose **Next**. There is no need to register IPs manually: the ECS service will register tasks in section 5.8. Choose **Create target group**.

![Create the target group](/images/5-Workshop/5.7-ALB/5.7.1-Target-Group-And-Health-Check/5.7.1.png)
