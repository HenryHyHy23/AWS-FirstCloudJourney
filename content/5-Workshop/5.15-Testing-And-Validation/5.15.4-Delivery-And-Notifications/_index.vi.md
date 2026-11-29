---
title: "Kiểm thử giao hàng và thông báo"
weight: 4
chapter: false
pre: " <b> 5.15.4. </b> "
---

1. Đăng nhập logistics, kiểm tra tồn kho và xử lý đơn thử theo quy trình.

![Đơn đã thanh toán, các kiện đang chờ giao](/images/5-Workshop/5.15-Testing-And-Validation/5.15.4-Delivery-And-Notifications/5.15.4-step-1.png)

2. Đăng nhập delivery, nhận gói giao và cập nhật trạng thái giao hàng.

![Lịch sử chuyến giao của Delivery Staff](/images/5-Workshop/5.15-Testing-And-Validation/5.15.4-Delivery-And-Notifications/5.15.4-step-2.png)

3. Đăng nhập khách hàng, kiểm tra trạng thái đơn, thông báo và email tương ứng.

4. Mở EventBridge rule `btb-customer-notifications`, kiểm tra invocations; kiểm tra SQS queue, DLQ và log Lambda `btb-customer-notifier`.
