---
title: "Cấp quyền cho EventBridge"
weight: 3
chapter: false
pre: " <b> 5.11.2.3. </b> "
---

## Cập nhật access policy

Thực hiện sau khi tạo rule ở 5.11.3.2.

1. Mở **SQS → btb-customer-events → Access policy → Edit**.

2. Nếu policy chưa có quyền cho EventBridge, thêm statement sau vào mảng `Statement`, giữ nguyên các statement đang có:

```json

{
  "Sid": "AllowEventBridgeCustomerRule",
  "Effect": "Allow",
  "Principal": {
    "Service": "events.amazonaws.com"
  },
  "Action": "sqs:SendMessage",
  "Resource": "arn:aws:sqs:ap-southeast-1:357646930356:btb-customer-events",
  "Condition": {
    "ArnEquals": {
      "aws:SourceArn": "arn:aws:events:ap-southeast-1:357646930356:rule/btb-events/btb-customer-notifications"
    }
  }
}

```

3. Lưu policy. Nếu chọn DLQ cho EventBridge target, thêm statement tương tự vào policy của `btb-customer-events-dlq`, thay `Resource` bằng ARN DLQ.

![Queue access policy](/images/5-Workshop/5.11-Email-And-Events/5.11.2-SQS/5.11.2.3-Queue-Policies/5.11.2.3.png)
