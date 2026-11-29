---
title: "Create the rule and target"
weight: 2
chapter: false
pre: " <b> 5.11.3.2. </b> "
---

## 1. Create the rule

1. Open **EventBridge → Rules → Create rule**. Name it `btb-customer-notifications`, select bus `btb-events`, and choose **Rule with an event pattern**.

2. Select event source **Other** and enter the custom event pattern:

```json

{
  "source": [
    "bitetobusiness.backend"
  ],
  "detail-type": [
    {
      "prefix": "order."
    },
    {
      "prefix": "payment."
    },
    {
      "prefix": "package."
    },
    {
      "prefix": "registration."
    }
  ]
}

```

## 2. Connect SQS

1. Under **Select targets**, choose AWS service **SQS queue** → `btb-customer-events`.

2. Under **Additional settings → Configure target input**, select **Part of the matched event** and enter `$.detail`.

3. Set maximum event age to `1 hour`, retry attempts to `20`, and select `btb-customer-events-dlq` as the target DLQ.

4. Create the rule and check both queue policies as described in 5.11.2.3.

5. Add the `btb-eventbridge-put-events` policy from 5.5.5 to ECS task role `btb-backend-bedrock-role` using bus ARN `arn:aws:events:ap-southeast-1:357646930356:event-bus/btb-events`.

![Create the EventBridge rule](/images/5-Workshop/5.11-Email-And-Events/5.11.3-EventBridge/5.11.3.2-Rule-And-Target/5.11.3.2.png)
