---
title: "Configure IAM for Bedrock"
weight: 3
chapter: false
pre: " <b> 5.12.3. </b> "
---

## 1. Grant model invocation access

1. Open **IAM → Roles → btb-backend-bedrock-role → Add permissions → Create inline policy**.

2. Select **JSON**, paste the following policy, then choose **Next**:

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

3. Name it `btb-nova-pro-invoke` and choose **Create policy**.

![Create inline policy btb-nova-pro-invoke](/images/5-Workshop/5.12-Bedrock/5.12.3-IAM-And-Optional-Cross-Account/5.12.3-step-1.png)

## 2. Grant Guardrail access

1. In the same role, choose **Add permissions → Create inline policy → JSON**.

2. Paste the policy below and replace `<GUARDRAIL_ID>` with the ID from 5.12.2:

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

3. Name the policy `btb-bedrock-guardrail` and create it.

![JSON of policy btb-bedrock-guardrail](/images/5-Workshop/5.12-Bedrock/5.12.3-IAM-And-Optional-Cross-Account/5.12.3-step-2.png)

4. Confirm `btb-backend-bedrock-role` is selected as the **Task role** in the ECS task definition.
