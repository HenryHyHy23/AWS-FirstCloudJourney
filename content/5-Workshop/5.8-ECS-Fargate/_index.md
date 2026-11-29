---
title: "Amazon ECS Fargate"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

## Objective

Deploy the Spring Boot backend on ECS Fargate, connect the ALB, and configure auto scaling.

## Prerequisites

- VPC, subnets, security groups, and IAM roles from sections 5.4–5.5; target group and listener from 5.7.
- A backend image built and pushed to the `generate-ui-be` ECR repository as described in sections 5.6.2 and 5.6.3.
- Workshop Supabase configuration and required secrets; `prod` requires SMTP username/password. Services not yet created, such as EventBridge and Guardrail, must be completed in 5.11–5.12 before enabling and validating their features.

## Sections

1. [5.8.1 Create the cluster](./5.8.1-create-cluster/)
2. [5.8.2 Task definition](./5.8.2-task-definition/)
3. [5.8.3 Environment and secrets](./5.8.3-environment-and-secrets/)
4. [5.8.4 ECS service](./5.8.4-create-service/)
5. [5.8.5 Networking and Load Balancer](./5.8.5-network-and-load-balancer/)
6. [5.8.6 Auto Scaling](./5.8.6-auto-scaling/)

The task definition in 5.8.2 and container configuration in 5.8.3 are completed on the same screen before choosing **Create**. Likewise, networking and ALB settings in 5.8.5 are part of the service creation screen in 5.8.4.
