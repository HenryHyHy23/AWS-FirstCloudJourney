---
title: "Email and events"
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
---

## Objective

Configure Amazon SES email and the event flow from the backend through EventBridge and SQS to Lambda.

## Sections

1. [5.11.1 Amazon SES](./5.11.1-ses/)

2. [5.11.2 Amazon SQS](./5.11.2-sqs/)

3. [5.11.3 Amazon EventBridge](./5.11.3-eventbridge/)

4. [5.11.4 AWS Lambda](./5.11.4-lambda/)

Flow: ECS → EventBridge → SQS → Lambda → Supabase and SES. The backend also sends direct emails (OTP, registration results, password resets, and similar) through SES SMTP. Use region `ap-southeast-1`.
