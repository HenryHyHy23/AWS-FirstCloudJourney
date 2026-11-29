---
title: "Tạo dead-letter queue"
weight: 1
chapter: false
pre: " <b> 5.11.2.1. </b> "
---

1. Mở **Amazon SQS → Queues → Create queue** tại `ap-southeast-1`.

2. Chọn **Standard**, đặt tên `btb-customer-events-dlq`.

3. Đặt **Message retention period** là **14 days**, giữ các thiết lập còn lại mặc định và chọn **Create queue**.

4. Mở queue vừa tạo, ghi lại ARN để dùng khi cấu hình rule EventBridge.

![Tạo dead-letter queue](/images/5-Workshop/5.11-Email-And-Events/5.11.2-SQS/5.11.2.1-Dead-Letter-Queue/5.11.2.1.png)
