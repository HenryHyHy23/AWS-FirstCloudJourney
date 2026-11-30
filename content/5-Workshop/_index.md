---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Deploying Bite to Business on AWS

This workshop walks through deploying a practice environment for **Bite to Business**, a B2B food e-commerce application. The system uses a React frontend, a Spring Boot backend running on AWS, and external services for its database, images, maps, and payments.

Create AWS resources, configure each service through the AWS Management Console, and capture screenshots along the way.

{{% notice note %}}
**About the screenshots:** The lab screenshots were captured in a separate AWS practice account (`341853290594`) created only for this guide. Some values in the images, such as the account ID, ARNs, resource names, bucket names, and budget names, therefore differ from the reference values in the text, which follow the production account (`357646930356`). When you follow the lab, use the values from your own account.
{{% /notice %}}

## Architecture overview

Users access the website through **Amazon CloudFront**. The frontend is stored in an **Amazon S3** bucket, while `/api/*` requests are routed to an **Application Load Balancer** and a backend running on **Amazon ECS Fargate**. The backend connects to **Supabase** for data and authentication, as well as other services that support website operations.

The system uses **Amazon Bedrock** for AI features; **Amazon EventBridge, Amazon SQS, AWS Lambda, and Amazon SES** for event and email flows; and **Amazon CloudWatch** for monitoring. Cloudinary, Vietmap, and SePay provide image, mapping, and payment services.

The **Architecture introduction (5.1)** section explains the components and data flows in detail.

## Objectives

By the end of this workshop, you will be able to:

- Create the network and deploy the frontend and backend on AWS.
- Connect external services and manage configuration using AWS Secrets Manager.
- Configure AI, queues, email, security, monitoring, and deployment workflows.
- Validate application flows and clean up the practice resources.

## Workshop contents

1. **Overview:** Architecture, services, and data flows.
2. **Prerequisites:** AWS account, region, budget, source code, and tools.
3. **External services:** Supabase, Cloudinary, Vietmap, SePay, and domain.
4. **Amazon VPC:** Networking, subnets, routes, security groups, and S3 endpoint.
5. **IAM and Secrets Manager:** Roles, permissions, and protected configuration.
6. **Amazon ECR:** Build and store the backend image.
7. **Application Load Balancer:** Target groups, HTTPS, and access logs.
8. **Amazon ECS Fargate:** Tasks, service, networking, and auto scaling.
9. **Amazon S3:** Frontend bucket and website assets.
10. **CloudFront and DNS:** OAC, HTTPS, API routing, and SPA routing.
11. **Email and events:** SES, SQS, EventBridge, and Lambda.
12. **Amazon Bedrock:** Model, Guardrails, and AI integration.
13. **Monitoring and security:** CloudWatch, RUM, Athena, and AWS WAF.
14. **CI/CD:** GitHub Actions deployments for backend and frontend.
15. **Testing and validation:** Verify application flows, simulate payment, and inspect logs and metrics.
16. **Resource cleanup:** Remove workshop resources after completion.
17. **Demo link:** Watch the demo video of the deployed system.

