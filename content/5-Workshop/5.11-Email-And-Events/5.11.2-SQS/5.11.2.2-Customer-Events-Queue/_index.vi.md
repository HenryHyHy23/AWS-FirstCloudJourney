---
title: "Tạo customer events queue"
weight: 2
chapter: false
pre: " <b> 5.11.2.2. </b> "
---

1. Trong **SQS → Queues**, chọn **Create queue**, loại **Standard**, tên `btb-customer-events`.

2. Đặt **Visibility timeout** `180` giây và **Message retention period** `4 days`.

3. Bật **Dead-letter queue**, chọn `btb-customer-events-dlq`, đặt **Maximum receives** `5`.

4. Chọn **Create queue**. Mở queue, ghi lại **URL** và **ARN**.

5. Ở ECS, đặt `APP_OUTBOX_SQS_QUEUE_URL` bằng URL này khi bật kết nối SQS.

![Tạo customer queue](/images/5-Workshop/5.11-Email-And-Events/5.11.2-SQS/5.11.2.2-Customer-Events-Queue/5.11.2.2.png)
