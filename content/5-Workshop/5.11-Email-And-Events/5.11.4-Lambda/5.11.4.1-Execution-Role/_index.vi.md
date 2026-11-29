---
title: "Tạo Lambda execution role"
weight: 1
chapter: false
pre: " <b> 5.11.4.1. </b> "
---

1. Mở **IAM → Roles → Create role**; chọn **AWS service → Lambda**.

2. Gắn `AWSLambdaBasicExecutionRole`, đặt tên `btb-customer-notifier-role` và tạo role.

3. Mở role → **Add permissions → Create inline policy → JSON**, dán policy sau, đặt tên `btb-customer-notifier-access`:

```json

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumeQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes",
        "sqs:ChangeMessageVisibility"
      ],
      "Resource": "arn:aws:sqs:ap-southeast-1:357646930356:btb-customer-events"
    },
    {
      "Sid": "ReadDbSecret",
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:ap-southeast-1:357646930356:secret:btb-backend-BZhTb0"
    },
    {
      "Sid": "SendEmail",
      "Effect": "Allow",
      "Action": "ses:SendEmail",
      "Resource": "arn:aws:ses:ap-southeast-1:357646930356:identity/*",
      "Condition": {
        "StringEquals": {
          "ses:FromAddress": "no-reply@bite2business.cloud"
        }
      }
    }
  ]
}

```

4. Kiểm tra policy đã xuất hiện trong tab **Permissions**.

![Tạo Lambda role](/images/5-Workshop/5.11-Email-And-Events/5.11.4-Lambda/5.11.4.1-Execution-Role/5.11.4.1.png)
