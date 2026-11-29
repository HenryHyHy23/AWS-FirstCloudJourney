---
title: "Workshop Plan"
weight: 3
chapter: false
pre: " <b> 5.1.3. </b> "
---

## Objective

Build a Bite to Business environment on AWS. In each section, you will configure services, check the result, and capture Console screenshots for the workshop documentation.

## Implementation order

| Sections      | Topic                                 | Expected result                                                                                 |
| ------------- | ------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **5.2–5.3**   | Account, tools, and external services | AWS access, source code, and connection information for the practice environment are available. |
| **5.4–5.5**   | VPC, IAM, and Secrets Manager         | Network configuration, permissions, and a place to store connection information are in place.   |
| **5.6–5.8**   | ECR, ALB, and ECS Fargate             | The backend is packaged and deployed, and its health check can be verified.                     |
| **5.9–5.10**  | S3, CloudFront, and DNS               | The frontend is delivered over HTTPS and API requests are routed to the backend.                |
| **5.11–5.12** | Email, events, and Bedrock            | Notification, email, and AI components are configured and connected.                            |
| **5.13–5.14** | Monitoring, security, and CI/CD       | Monitoring, protection, and deployment configurations are in place.                             |
| **5.15** | Testing and validation | Validate application flows, logs, and metrics. |
| **5.16** | Resource cleanup | Remove workshop resources after completion. |

Some resources depend on one another.

## Preparing content and screenshots

1. Follow the steps in each section using the AWS Console or the specified tool.
2. Capture configuration and result screens where illustrations are needed.
3. Review the screenshots and instructions after each section. Keep passwords, API keys, OTP codes, and secrets out of screenshots.
