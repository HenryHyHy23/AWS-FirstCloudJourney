---
title: "Create the customer events queue"
weight: 2
chapter: false
pre: " <b> 5.11.2.2. </b> "
---

1. In **SQS → Queues**, choose **Create queue**, type **Standard**, name `btb-customer-events`.

2. Set **Visibility timeout** to `180` seconds and **Message retention period** to `4 days`.

3. Enable **Dead-letter queue**, select `btb-customer-events-dlq`, and set **Maximum receives** to `5`.

4. Choose **Create queue**, open it, and record its **URL** and **ARN**.

5. In ECS, set `APP_OUTBOX_SQS_QUEUE_URL` to that URL when enabling the SQS connection.

![Create the customer queue](/images/5-Workshop/5.11-Email-And-Events/5.11.2-SQS/5.11.2.2-Customer-Events-Queue/5.11.2.2.png)
