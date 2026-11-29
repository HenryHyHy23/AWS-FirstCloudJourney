---
title: "Grant EventBridge access"
weight: 3
chapter: false
pre: " <b> 5.11.2.3. </b> "
---

## Update the access policy

Complete this after creating the rule in 5.11.3.2.

1. Open **SQS → btb-customer-events → Access policy → Edit**.

2. If EventBridge access is absent, add the following statement to `Statement`, preserving existing statements:

```json

{
  "Sid": "AllowEventBridgeCustomerRule",
  "Effect": "Allow",
  "Principal": {
    "Service": "events.amazonaws.com"
  },
  "Action": "sqs:SendMessage",
  "Resource": "arn:aws:sqs:ap-southeast-1:357646930356:btb-customer-events",
  "Condition": {
    "ArnEquals": {
      "aws:SourceArn": "arn:aws:events:ap-southeast-1:357646930356:rule/btb-events/btb-customer-notifications"
    }
  }
}

```

3. Save. If using an EventBridge target DLQ, add an equivalent statement to `btb-customer-events-dlq`, changing `Resource` to the DLQ ARN.

![Queue access policy](/images/5-Workshop/5.11-Email-And-Events/5.11.2-SQS/5.11.2.3-Queue-Policies/5.11.2.3.png)
