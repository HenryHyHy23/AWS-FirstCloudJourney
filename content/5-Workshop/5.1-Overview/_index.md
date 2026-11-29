---
title: "Introduction"
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Project introduction

**Bite to Business** is a B2B food e-commerce application. Customers can search for and review products, place orders, split items into delivery packages, pay, track orders, and request products that are not yet available on the website. The team has four roles: Admin and three staff roles: E-commerce Staff, Delivery Staff, and Logistics/Inventory Staff.

This workshop builds a practice environment based on the project's AWS architecture, with step-by-step instructions and screenshots.

## Architecture overview

![Bite to Business architecture](/images/2-Proposal/B2B-AWS-Architecture.webp)

The main components and flows are:

1. **Website access:** Route 53 routes the domain to CloudFront. CloudFront delivers the frontend from a private S3 bucket using Origin Access Control (OAC).
2. **API processing:** CloudFront routes `/api/*` requests to an Application Load Balancer and then to the Spring Boot backend on ECS Fargate. Amazon ECR stores the backend container image.
3. **Data and authentication:** The backend connects to Supabase PostgreSQL and Supabase Auth. AWS Secrets Manager, KWS, and IAM roles manage sensitive configuration and access.
4. **AI:** The backend uses Amazon Bedrock and Guardrails for assistant and AI-generated interface features.
5. **Events and notifications:** EventBridge, SQS, and Lambda process events; Amazon SES sends email for configured flows.
6. **Monitoring and security:** CloudWatch Logs, metrics, alarms, and RUM support monitoring; ALB access logs can be queried using Athena. AWS WAF protects configured entry points.
7. **External integrations:** Cloudinary manages images, Vietmap provides mapping, and SePay supports payments. The workshop uses the Live environment when validating payments, which can involve real money.

## Workshop steps

- Prepare the AWS account, source code, and external services.
- Create the VPC network, IAM roles, secrets, ECR, ALB, and ECS Fargate.
- Deploy the frontend to S3 and configure CloudFront, DNS, and HTTPS.
- Configure email, events, AI, monitoring, security, and CI/CD.
- Validate application flows and clean up the practice resources.

Resources and settings are configured in the workshop steps.
