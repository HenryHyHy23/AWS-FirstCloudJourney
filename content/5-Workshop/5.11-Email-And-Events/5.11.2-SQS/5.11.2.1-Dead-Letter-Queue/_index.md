---
title: "Create the dead-letter queue"
weight: 1
chapter: false
pre: " <b> 5.11.2.1. </b> "
---

1. Open **Amazon SQS → Queues → Create queue** in `ap-southeast-1`.

2. Select **Standard** and name the queue `btb-customer-events-dlq`.

3. Set **Message retention period** to **14 days**, keep the remaining defaults, and choose **Create queue**.

4. Open the queue and record its ARN for the EventBridge rule.

![Create the dead-letter queue](/images/5-Workshop/5.11-Email-And-Events/5.11.2-SQS/5.11.2.1-Dead-Letter-Queue/5.11.2.1.png)
