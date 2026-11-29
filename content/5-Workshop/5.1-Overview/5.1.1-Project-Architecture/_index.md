---
title: "Project Architecture"
weight: 1
chapter: false
pre: " <b> 5.1.1. </b> "
---

## Architecture diagram

The diagram below shows the main components of Bite to Business and the connections between the application, AWS, and external services.

![Bite to Business AWS architecture](/images/2-Proposal/B2B-AWS-Architecture.webp)

## Architecture layers

### 1. Access and frontend delivery

The project domain is registered with **Mắt Bão**; its nameserver configuration at Mắt Bão and the hosted zone in **Amazon Route 53** connect the domain to the AWS infrastructure. Users access the domain and connect to **Amazon CloudFront** over HTTPS. CloudFront serves the React frontend from a private **Amazon S3** bucket using Origin Access Control (OAC). A CloudFront Function handles application routes so users can open frontend pages directly.

### 2. Backend and networking

Requests to `/api/*` pass through CloudFront to an **Application Load Balancer (ALB)** and are forwarded to the Spring Boot backend running on **Amazon ECS Fargate**. The backend is packaged as a container image and stored in **Amazon ECR**.

The system uses **Amazon VPC**, subnets, routes, and security groups for connectivity. The ECS service uses auto scaling to adjust the number of tasks as load changes.

### 3. Data and external services

**Supabase PostgreSQL** stores business data; **Supabase Auth** provides account authentication. The backend connects to **Cloudinary** for image management, **Vietmap** for maps and addresses, and **SePay** for payments. AWS Secrets Manager stores sensitive configuration for these integrations, encrypted with AWS KMS.

### 4. AI and notifications

The backend connects to **Amazon Bedrock** and Guardrails for AI features. In the event-driven notification flow, EventBridge forwards events to SQS; Lambda processes notifications and Amazon SES sends email. The backend also sends direct emails, such as OTP codes, registration results, and password resets, through Amazon SES SMTP.

### 5. Monitoring and deployment

**Amazon CloudWatch** collects logs, metrics, and alarms; CloudWatch RUM records browser-side performance and errors. Alarms send notifications to the team through **Amazon SNS**. ALB access logs are stored in S3 and queried using **Amazon Athena**. **AWS WAF** is configured for the system entry points.

GitHub Actions deploys the source code: the backend is built and pushed to ECR before the ECS service is updated; the frontend is built, uploaded to S3, and followed by a CloudFront cache update.
