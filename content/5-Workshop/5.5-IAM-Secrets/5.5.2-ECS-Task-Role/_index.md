---
title: "ECS task role"
weight: 2
chapter: false
pre: " <b> 5.5.2. </b> "
---

## Create the task role

1. Open **IAM → Roles → Create role**.
2. Choose **AWS service → Elastic Container Service → Elastic Container Service Task**.
3. Name the role `btb-backend-bedrock-role` and create it. Confirm its trust relationship allows `ecs-tasks.amazonaws.com` to assume the role.
4. Record the role ARN in the workshop account. Bedrock, EventBridge, SQS, and monitoring policies will be configured in 5.5.5 and completed when their resources exist.

![Create the ECS task role](/images/5-Workshop/5.5-IAM-Secrets/5.5.2-ECS-Task-Role/5.5.2.png)

In the ECS section, select this role under **Task role** and `ecsTaskExecutionRole` under **Task execution role**. The two roles serve different purposes.
