---
title: "Test delivery and notifications"
weight: 4
chapter: false
pre: " <b> 5.15.4. </b> "
---

1. Sign in as logistics, check inventory, and process the test order.

![Paid order with packages awaiting delivery](/images/5-Workshop/5.15-Testing-And-Validation/5.15.4-Delivery-And-Notifications/5.15.4-step-1.png)

2. Sign in as delivery, accept the package, and update delivery status.

![Delivery Staff delivery history](/images/5-Workshop/5.15-Testing-And-Validation/5.15.4-Delivery-And-Notifications/5.15.4-step-2.png)

3. Sign in as the customer and check order status, notifications, and emails.

4. Check EventBridge rule `btb-customer-notifications` invocations, SQS queue and DLQ, and Lambda `btb-customer-notifier` logs.
