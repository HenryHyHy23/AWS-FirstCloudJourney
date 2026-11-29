---
title: "Cấu hình IAM cho Bedrock"
weight: 3
chapter: false
pre: " <b> 5.12.3. </b> "
---

## 1. Cấp quyền gọi model

1. Mở **IAM → Roles → btb-backend-bedrock-role → Add permissions → Create inline policy**.

2. Chọn **JSON**, dán policy sau rồi chọn **Next**:

```json

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "InvokeNovaProProfile",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource": "arn:aws:bedrock:ap-southeast-1:357646930356:inference-profile/apac.amazon.nova-pro-v1:0"
    },
    {
      "Sid": "InvokeNovaProThroughProfile",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource": "arn:aws:bedrock:*::foundation-model/amazon.nova-pro-v1:0",
      "Condition": {
        "StringEquals": {
          "bedrock:InferenceProfileArn": "arn:aws:bedrock:ap-southeast-1:357646930356:inference-profile/apac.amazon.nova-pro-v1:0"
        }
      }
    }
  ]
}

```

3. Đặt tên `btb-nova-pro-invoke` và chọn **Create policy**.

![Tạo inline policy btb-nova-pro-invoke](/images/5-Workshop/5.12-Bedrock/5.12.3-IAM-And-Optional-Cross-Account/5.12.3-step-1.png)

## 2. Cấp quyền dùng Guardrail

1. Trong cùng role, chọn **Add permissions → Create inline policy → JSON**.

2. Dán policy sau và thay `<GUARDRAIL_ID>` bằng ID ở 5.12.2:

```json

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ApplyGuardrail",
      "Effect": "Allow",
      "Action": "bedrock:ApplyGuardrail",
      "Resource": "arn:aws:bedrock:ap-southeast-1:357646930356:guardrail/<GUARDRAIL_ID>"
    }
  ]
}

```

3. Đặt tên `btb-bedrock-guardrail` và tạo policy.

![JSON của policy btb-bedrock-guardrail](/images/5-Workshop/5.12-Bedrock/5.12.3-IAM-And-Optional-Cross-Account/5.12.3-step-2.png)

4. Kiểm tra role `btb-backend-bedrock-role` được chọn ở **Task role** trong ECS task definition.
