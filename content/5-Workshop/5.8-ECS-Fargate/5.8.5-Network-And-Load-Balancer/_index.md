---
title: "Networking and Load Balancer"
weight: 5
chapter: false
pre: " <b> 5.8.5. </b> "
---

## 1. Network configuration

On the service creation screen from 5.8.4:

1. Select VPC `btb-vpc-vpc` and public subnets `btb-vpc-subnet-public1-ap-southeast-1a` and `btb-vpc-subnet-public2-ap-southeast-1b`.
2. Select security group `btb-ecs-sg`, removing the default group if selected.
3. Enable **Public IP / Auto-assign public IP**. Routes and security groups were prepared in 5.4.

![ECS network configuration](/images/5-Workshop/5.8-ECS-Fargate/5.8.5-Network-And-Load-Balancer/5.8.5-step-1.png)

## 2. Load balancing

1. Enable **Load balancing**, select **Application Load Balancer**, and choose existing ALB `btb-backend-alb`.
2. Select container `btb-backend:8080`, listener **HTTPS:443**, and existing target group `btb-backend-tg`.
3. Set **Health check grace period** to `300` seconds; AWS gives tasks time to start before applying health-check results to the service.
4. Review sections 5.8.4–5.8.5, choose **Create**, and wait for the service to start a task.

![Attach ALB to the ECS service](/images/5-Workshop/5.8-ECS-Fargate/5.8.5-Network-And-Load-Balancer/5.8.5-step-2.png)

The task security group allows inbound TCP 8080 only from the ALB security group. ALB WAF is configured later in 5.13.
