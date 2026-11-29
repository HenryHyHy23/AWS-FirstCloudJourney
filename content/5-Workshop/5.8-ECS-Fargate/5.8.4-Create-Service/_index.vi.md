---
title: "Tạo ECS service"
weight: 4
chapter: false
pre: " <b> 5.8.4. </b> "
---

## Tạo service

1. Mở **Amazon ECS → Clusters → btb-cluster → Services → Create**.
2. Chọn **Compute options / Capacity provider strategy** sử dụng **FARGATE**, platform version **LATEST**.
3. Ở **Deployment configuration**, chọn application type **Service**, task definition family `btb-backend` và revision vừa tạo.
4. Nhập service name `btb-backend-service`, desired tasks `1` và deployment type **Rolling update**.
5. Trong deployment options, cấu hình minimum healthy percent `100`, maximum percent `200`, bật **deployment circuit breaker** và **rollback**.
6. Chưa chọn **Create**: cấu hình mạng và load balancing theo 5.8.5 trên cùng màn hình, sau đó kiểm tra và tạo service.

![Cấu hình ECS service](/images/5-Workshop/5.8-ECS-Fargate/5.8.4-Create-Service/5.8.4.png)
