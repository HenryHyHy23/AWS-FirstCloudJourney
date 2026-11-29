---
title: "Create the task definition"
weight: 2
chapter: false
pre: " <b> 5.8.2. </b> "
---

## 1. Configure the task

1. Open **Amazon ECS → Task definitions → Create new task definition**.
2. Enter family `btb-backend`, choose **AWS Fargate**, **Linux**, architecture **X86_64**, CPU **0.5 vCPU**, and memory **2 GB**.
3. Select **Task role** `btb-backend-bedrock-role` and **Task execution role** `ecsTaskExecutionRole` from section 5.5.

## 2. Configure the container

1. Enter container name `btb-backend` and the workshop ECR image URI, including the pushed commit SHA tag.
2. Mark the container **Essential**. Add a port mapping: container port `8080`, protocol **TCP**, app protocol **HTTP** if offered.
3. Configure the **awslogs** log driver, log group `/ecs/btb-backend`, region `ap-southeast-1`, and stream prefix `ecs`. Enable log-group creation; if creating the group beforehand, set retention to **14 days** in CloudWatch Logs.
4. Continue with **5.8.3** on the same screen to enter variables and secrets; then review and choose **Create** for the task definition.

![Task definition configuration](/images/5-Workshop/5.8-ECS-Fargate/5.8.2-Task-Definition/5.8.2.png)

The ALB target group performs the health check.
