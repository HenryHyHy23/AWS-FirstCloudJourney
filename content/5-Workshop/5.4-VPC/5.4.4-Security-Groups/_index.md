---
title: "Security groups"
weight: 4
chapter: false
pre: " <b> 5.4.4. </b> "
---

## 1. Create the ALB security group

1. In the VPC Console, choose **Security groups → Create security group**.
2. Enter `btb-alb-sg`, a description, and select VPC `btb-vpc-vpc`.
3. Add an inbound rule for **HTTPS**, TCP port `443`, source `0.0.0.0/0`. Keep the default **All traffic → 0.0.0.0/0** outbound rule, matching the reference configuration.
4. Choose **Create security group** and record the new ID.

![ALB security group](/images/5-Workshop/5.4-VPC/5.4.4-Security-Groups/5.4.4-step-1.png)

## 2. Create the ECS security group

1. Choose **Create security group**, enter `btb-ecs-sg` and a description, and select the same VPC.
2. Add an inbound **Custom TCP** rule for port `8080`, using the new `btb-alb-sg` security group as the source.
3. Keep the default **All traffic → 0.0.0.0/0** outbound rule and create the security group.
4. Review both groups' inbound rules. In later sections, attach `btb-alb-sg` to the ALB and `btb-ecs-sg` to the ECS service.

![ECS security group](/images/5-Workshop/5.4-VPC/5.4.4-Security-Groups/5.4.4-step-2.png)

The ALB security group allows HTTPS from the Internet. WAF rules and additional protections are configured separately in section 5.13.
