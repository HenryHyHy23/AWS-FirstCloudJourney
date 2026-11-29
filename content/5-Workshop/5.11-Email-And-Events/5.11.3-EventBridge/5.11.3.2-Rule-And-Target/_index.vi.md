---
title: "Tạo rule và target"
weight: 2
chapter: false
pre: " <b> 5.11.3.2. </b> "
---

## 1. Tạo rule

1. Mở **EventBridge → Rules → Create rule**. Đặt tên `btb-customer-notifications`, chọn bus `btb-events` và **Rule with an event pattern**.

2. Chọn event source **Other** và nhập custom event pattern:

```json

{
  "source": [
    "bitetobusiness.backend"
  ],
  "detail-type": [
    {
      "prefix": "order."
    },
    {
      "prefix": "payment."
    },
    {
      "prefix": "package."
    },
    {
      "prefix": "registration."
    }
  ]
}

```

## 2. Kết nối SQS

1. Ở **Select targets**, chọn AWS service **SQS queue** → `btb-customer-events`.

2. Trong **Additional settings → Configure target input**, chọn **Part of the matched event** và nhập `$.detail`.

3. Đặt maximum event age `1 hour`, retry attempts `20`; chọn `btb-customer-events-dlq` cho target DLQ.

4. Tạo rule, kiểm tra access policy hai queue theo 5.11.2.3.

5. Vào IAM task role `btb-backend-bedrock-role`, thêm policy `btb-eventbridge-put-events` theo 5.5.5 với ARN bus `arn:aws:events:ap-southeast-1:357646930356:event-bus/btb-events`.

![Tạo rule EventBridge](/images/5-Workshop/5.11-Email-And-Events/5.11.3-EventBridge/5.11.3.2-Rule-And-Target/5.11.3.2.png)
