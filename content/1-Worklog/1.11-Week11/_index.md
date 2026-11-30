---
title: "Week 11 Work Report"
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

- Prepare for the Coursera exam.
- Continue refining the final project.

### Tasks to be carried out this week:

| Day | Task                                                   | Start Date | Completion Date | Resources |
| --- | ------------------------------------------------------ | ---------- | --------------- | --------- |
| 1 | - Prepare for the Coursera exam. | 23/11/2026 | 23/11/2026 | |
| 2 | - Prepare for the Coursera exam. <br> - **Final project:** Optimize cost: remove the NAT Gateway, run tasks in public subnets, resize tasks to 0.5 vCPU / 2 GB and add ECS CPU auto scaling (1–3 tasks). | 24/11/2026 | 24/11/2026 | |
| 3 | - Prepare for the Coursera exam. <br> - **Final project:** Verify the domain in Amazon SES (DKIM, SPF, DMARC), request production access, then create SQS with a dead-letter queue and the notification Lambda. | 25/11/2026 | 25/11/2026 | |
| 4 | - Prepare for the Coursera exam. <br> - **Final project:** Set up CloudWatch RUM with a Cognito identity pool, and ALB access logs in S3 queried with Amazon Athena. | 26/11/2026 | 26/11/2026 | |
| 5 | - Prepare for the Coursera exam. <br> - **Final project:** Route /api/* through CloudFront to the ALB as a single entry point; lock the ALB with a secret origin header checked by WAF. | 27/11/2026 | 27/11/2026 | |
| 6 | - Prepare for the Coursera exam. <br> - **Final project:** Set up the EventBridge bus and rule that route order, payment and package events to SQS; move the SePay webhook to the production domain. | 28/11/2026 | 28/11/2026 | |

### Week 11 Achievements:

- Completed the review material for the Coursera exam.
- Reduced infrastructure cost: removed the NAT Gateway (about 43 USD/month), right-sized tasks to 0.5 vCPU / 2 GB, and added auto scaling for 1–3 tasks by CPU.
- Emails are sent from `no-reply@bite2business.cloud` through Amazon SES (production access granted); the EventBridge → SQS → Lambda → SES flow sends order, payment, and package notifications.
- CloudFront became the single entry point for both the web and the API; the ALB only accepts requests from CloudFront (except the SePay webhook).
- Browser-side performance is tracked with CloudWatch RUM, and ALB logs can be queried with Athena.
- **Final project progress: about 95%**: the full system runs in production, with review and documentation remaining.
