---
title: "Create the Application Load Balancer"
weight: 2
chapter: false
pre: " <b> 5.7.2. </b> "
---

## Prerequisites

Complete the target group in 5.7.1 and obtain an ACM certificate with status **Issued** in 5.7.3 before creating the HTTPS listener. Select the workshop account and region `ap-southeast-1`.

## Create the ALB

1. Open **EC2 → Load Balancers → Create Load Balancer → Application Load Balancer → Create**.
2. Enter **Name** `btb-backend-alb`, select **Internet-facing**, and IP address type **IPv4**.
3. Under **Network mapping**, select VPC `btb-vpc-vpc`; select Availability Zones `ap-southeast-1a` and `ap-southeast-1b` and their public subnets from 5.4.2.
4. Under **Security groups**, select `btb-alb-sg` from 5.4.4; remove the default group if selected.
5. Under **Listeners and routing**, configure **HTTPS:443** with default action **Forward to** `btb-backend-tg`. Select the issued Singapore ACM certificate from 5.7.3 and security policy `ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09` if available in the Console. Section 5.7.4 covers listener verification.
6. Review the configuration, choose **Create load balancer**, and wait for **Active** status.

![Create the Application Load Balancer](/images/5-Workshop/5.7-ALB/5.7.2-Create-Load-Balancer/5.7.2.png)

## Check attributes

Open the ALB → **Attributes** and check **idle timeout 60 seconds**, **HTTP/2 enabled**, and **deletion protection enabled**. Enable deletion protection if it is off.

Record the ALB **DNS name** for DNS configuration in 5.10.
