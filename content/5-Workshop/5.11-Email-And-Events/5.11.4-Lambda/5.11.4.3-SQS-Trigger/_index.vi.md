---
title: "Gắn SQS trigger"
weight: 3
chapter: false
pre: " <b> 5.11.4.3. </b> "
---

1. Mở Lambda `btb-customer-notifier` → **Add trigger** → chọn **SQS**.

2. Chọn queue `btb-customer-events`, đặt **Batch size** `10`, **Batch window** `0` giây.

3. Trong **Additional settings**, đặt **Maximum concurrency** `2` (giới hạn số kết nối tới Supabase; tài khoản mới chỉ có 10 lượt chạy đồng thời nên không dùng được reserved concurrency) và bật **Report batch item failures**, rồi chọn **Add**.

4. Kiểm tra trigger được bật trong tab **Configuration → Triggers**.

![Gắn SQS trigger](/images/5-Workshop/5.11-Email-And-Events/5.11.4-Lambda/5.11.4.3-SQS-Trigger/5.11.4.3.png)
