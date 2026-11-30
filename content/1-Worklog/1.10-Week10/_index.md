---
title: "Week 10 Work Report"
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

- Continue working on the final project.

### Tasks to be carried out this week:

| Day | Task                    | Start Date | Completion Date | Resources |
| --- | ----------------------- | ---------- | --------------- | --------- |
| 1   | - Work on Final Project <br> - **Final project:** Set up the GitHub OIDC provider and deploy roles; write GitHub Actions workflows for the backend (ECR → ECS) and frontend (S3 → CloudFront). | 16/11/2026 | 16/11/2026      |           |
| 2   | - Work on Final Project <br> - **Final project:** Create the private frontend S3 bucket and the CloudFront distribution with Origin Access Control. | 17/11/2026 | 17/11/2026      |           |
| 3   | - Work on Final Project <br> - **Final project:** Set up the Route 53 hosted zone for bite2business.cloud and ACM certificates (us-east-1 for CloudFront, Singapore for the ALB); enable HTTPS. | 18/11/2026 | 18/11/2026      |           |
| 4   | - Work on Final Project <br> - **Final project:** Enable Amazon Bedrock (Nova Pro via the APAC inference profile), create a Bedrock Guardrail for user input and grant the IAM permissions. | 19/11/2026 | 19/11/2026      |           |
| 5   | - Work on Final Project <br> - **Final project:** Set up AWS WAF: per-IP rate limits for the API, AI, login and OTP endpoints on the ALB, and AWS managed rule groups on CloudFront. | 20/11/2026 | 20/11/2026      |           |
| 6   | - Work on Final Project <br> - **Final project:** Set log retention in CloudWatch Logs and create alarms for ALB 5xx, CPU and memory that email the team through SNS. | 21/11/2026 | 21/11/2026 | |

### Week 10 Achievements:

- GitHub Actions now builds and deploys the backend (ECR → ECS) and frontend (S3 → CloudFront) through OIDC, with no stored access keys.
- The website runs on `bite2business.cloud` over HTTPS, with the frontend served from a private S3 bucket through CloudFront.
- AI features call Bedrock Nova Pro, and user input is checked by the Guardrail first.
- The system has WAF rate limits, CloudWatch alarms, and SNS email alerts.
- **Final project progress: about 70%**: completed CI/CD, CloudFront, DNS, HTTPS, Bedrock, WAF, and basic monitoring.
