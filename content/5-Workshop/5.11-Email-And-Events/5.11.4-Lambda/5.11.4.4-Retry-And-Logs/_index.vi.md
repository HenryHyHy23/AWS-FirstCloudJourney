---
title: "Kiểm tra retry và logs"
weight: 4
chapter: false
pre: " <b> 5.11.4.4. </b> "
---

## 1. Bật luồng backend

1. Mở **ECS → Task definitions → btb-backend → Create new revision**.

2. Đặt `APP_OUTBOX_ENABLED=true`, `APP_OUTBOX_RELAY_ENABLED=true`, `APP_OUTBOX_DEFAULT_DESTINATION=EVENTBRIDGE`, `APP_OUTBOX_EVENTBRIDGE_ENABLED=true`, `APP_OUTBOX_EVENTBRIDGE_BUS_NAME=btb-events`.

3. Nếu sử dụng relay SQS, đặt `APP_OUTBOX_SQS_ENABLED=true` và `APP_OUTBOX_SQS_QUEUE_URL` bằng URL queue. Lưu revision và cập nhật service.

## 2. Kiểm tra

1. Thực hiện một thao tác tạo đơn hoặc thanh toán thử trong ứng dụng.

2. Mở **EventBridge → Rules → btb-customer-notifications → Monitoring** để xem matched events và invocations.

![Matched events và invocations của rule](/images/5-Workshop/5.11-Email-And-Events/5.11.4-Lambda/5.11.4.4-Retry-And-Logs/5.11.4.4-step-1.png)

3. Mở **Lambda → btb-customer-notifier → Monitor → View CloudWatch logs**, kiểm tra log xử lý; kiểm tra thông báo và email của người nhận thử.

![Log stream của Lambda btb-customer-notifier](/images/5-Workshop/5.11-Email-And-Events/5.11.4-Lambda/5.11.4.4-Retry-And-Logs/5.11.4.4-step-2.png)

4. Mở **SQS → btb-customer-events-dlq → Send and receive messages** để kiểm tra message lỗi.

![Gửi và nhận message trong SQS](/images/5-Workshop/5.11-Email-And-Events/5.11.4-Lambda/5.11.4.4-Retry-And-Logs/5.11.4.4-step-3.png)
