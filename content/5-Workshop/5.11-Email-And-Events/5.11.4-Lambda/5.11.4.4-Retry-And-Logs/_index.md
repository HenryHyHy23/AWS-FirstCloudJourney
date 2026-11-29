---
title: "Check retries and logs"
weight: 4
chapter: false
pre: " <b> 5.11.4.4. </b> "
---

## 1. Enable the backend flow

1. Open **ECS → Task definitions → btb-backend → Create new revision**.

2. Set `APP_OUTBOX_ENABLED=true`, `APP_OUTBOX_RELAY_ENABLED=true`, `APP_OUTBOX_DEFAULT_DESTINATION=EVENTBRIDGE`, `APP_OUTBOX_EVENTBRIDGE_ENABLED=true`, and `APP_OUTBOX_EVENTBRIDGE_BUS_NAME=btb-events`.

3. If using the SQS relay, set `APP_OUTBOX_SQS_ENABLED=true` and `APP_OUTBOX_SQS_QUEUE_URL` to the queue URL. Save the revision and update the service.

## 2. Validate

1. Create a test order or simulate a test payment in the application.

2. Open **EventBridge → Rules → btb-customer-notifications → Monitoring** and check matched events and invocations.

![Rule matched events and invocations](/images/5-Workshop/5.11-Email-And-Events/5.11.4-Lambda/5.11.4.4-Retry-And-Logs/5.11.4.4-step-1.png)

3. Open **Lambda → btb-customer-notifier → Monitor → View CloudWatch logs**, inspect processing logs, and check the test recipient notification and email.

![btb-customer-notifier log streams](/images/5-Workshop/5.11-Email-And-Events/5.11.4-Lambda/5.11.4.4-Retry-And-Logs/5.11.4.4-step-2.png)

4. Open **SQS → btb-customer-events-dlq → Send and receive messages** to inspect failed messages.

![Send and receive SQS messages](/images/5-Workshop/5.11-Email-And-Events/5.11.4-Lambda/5.11.4.4-Retry-And-Logs/5.11.4.4-step-3.png)
