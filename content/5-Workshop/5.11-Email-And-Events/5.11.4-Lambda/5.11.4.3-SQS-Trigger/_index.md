---
title: "Attach the SQS trigger"
weight: 3
chapter: false
pre: " <b> 5.11.4.3. </b> "
---

1. Open Lambda `btb-customer-notifier` → **Add trigger** → select **SQS**.

2. Select `btb-customer-events`, set **Batch size** to `10` and **Batch window** to `0` seconds.

3. Under **Additional settings**, set **Maximum concurrency** to `2` (limits database connections to Supabase; reserved concurrency is not available on new accounts with a 10-execution limit) and enable **Report batch item failures**, then choose **Add**.

4. Check that the trigger is enabled under **Configuration → Triggers**.

![Attach the SQS trigger](/images/5-Workshop/5.11-Email-And-Events/5.11.4-Lambda/5.11.4.3-SQS-Trigger/5.11.4.3.png)
