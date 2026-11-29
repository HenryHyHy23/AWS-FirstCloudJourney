---
title: "Quyền cho các dịch vụ AWS"
weight: 5
chapter: false
pre: " <b> 5.5.5. </b> "
---

## Mục tiêu

Thêm các inline policy cho task role `btb-backend-bedrock-role` để backend gọi các dịch vụ AWS. Phần này thực hiện theo từng giai đoạn vì một số policy cần ARN của tài nguyên chưa được tạo.

## 1. Tạo policy đọc CloudWatch metrics

1. Mở **IAM → Roles → btb-backend-bedrock-role**.
2. Chọn **Add permissions → Create inline policy → JSON**.
3. Xóa nội dung mẫu và dán JSON sau:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadMetricsForAdminMonitoring",
      "Effect": "Allow",
      "Action": "cloudwatch:GetMetricData",
      "Resource": "*"
    }
  ]
}
```

4. Chọn **Next**, nhập policy name `btb-cloudwatch-read-metrics` và chọn **Create policy**.
5. Kiểm tra policy xuất hiện trong tab **Permissions** của task role. Nếu đã có policy này, kiểm tra nội dung thay vì tạo trùng.

{{% notice info %}}
**Kết quả mong đợi (minh họa)**

```text
IAM → Roles → btb-backend-bedrock-role → Permissions

Policy name                     Type
btb-cloudwatch-read-metrics     Customer inline
btb-eventbridge-put-events      Customer inline
btb-outbox-sqs-send             Customer inline
btb-nova-pro-invoke             Customer inline
btb-bedrock-guardrail           Customer inline
```
{{% /notice %}}

## 2. Các policy cần hoàn thiện sau

| Khi nào  | Inline policy                    | Tài nguyên cần chuẩn bị                               |
| -------- | -------------------------------- | ----------------------------------------------------- |
| Sau 5.11 | `btb-eventbridge-put-events`     | Event bus `btb-events`                                |
| Sau 5.11 | `btb-outbox-sqs-send`            | Queue `btb-customer-events`                           |
| Sau 5.12 | `btb-nova-pro-invoke`            | Nova Pro inference profile                            |
| Sau 5.12 | `btb-bedrock-guardrail`          | Guardrail và profile theo cấu hình thực tế            |
| Sau 5.13 | `btb-admin-monitoring-read-logs` | CloudWatch Logs, RUM, Athena, Glue và bucket ALB logs |

## `btb-eventbridge-put-events`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishDomainEvents",
      "Effect": "Allow",
      "Action": "events:PutEvents",
      "Resource": "<EVENT_BUS_ARN>"
    }
  ]
}
```

## `btb-outbox-sqs-send`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishOutbox",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage",
        "sqs:GetQueueUrl",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "<QUEUE_ARN>"
    }
  ]
}
```

## `btb-nova-pro-invoke`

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
      "Resource": "<INFERENCE_PROFILE_ARN>"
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
          "bedrock:InferenceProfileArn": "<INFERENCE_PROFILE_ARN>"
        }
      }
    }
  ]
}
```

## `btb-bedrock-guardrail`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ApplyGuardrail",
      "Effect": "Allow",
      "Action": "bedrock:ApplyGuardrail",
      "Resource": ["<GUARDRAIL_ARN>", "<GUARDRAIL_PROFILE_ARN>"]
    }
  ]
}
```

## `btb-admin-monitoring-read-logs`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "QueryBackendLogGroup",
      "Effect": "Allow",
      "Action": "logs:StartQuery",
      "Resource": "<LOG_GROUP_ARN>"
    },
    {
      "Sid": "ReadQueryResults",
      "Effect": "Allow",
      "Action": "logs:GetQueryResults",
      "Resource": "*"
    },
    {
      "Sid": "ReadFrontendEvents",
      "Effect": "Allow",
      "Action": "rum:GetAppMonitorData",
      "Resource": "<RUM_APP_MONITOR_ARN>"
    },
    {
      "Sid": "QueryAlbAccessLogs",
      "Effect": "Allow",
      "Action": [
        "athena:StartQueryExecution",
        "athena:GetQueryExecution",
        "athena:GetQueryResults",
        "athena:GetWorkGroup"
      ],
      "Resource": "<ATHENA_WORKGROUP_ARN>"
    },
    {
      "Sid": "ReadAlbCatalog",
      "Effect": "Allow",
      "Action": [
        "glue:GetDatabase",
        "glue:GetTable",
        "glue:GetPartitions",
        "glue:GetPartition"
      ],
      "Resource": [
        "<GLUE_CATALOG_ARN>",
        "<GLUE_DATABASE_ARN>",
        "<GLUE_TABLE_ARN>"
      ]
    },
    {
      "Sid": "ListAlbLogs",
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:GetBucketLocation"],
      "Resource": "<ALB_LOG_BUCKET_ARN>"
    },
    {
      "Sid": "ReadAlbObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": [
        "<ALB_LOG_BUCKET_ARN>/alb/*",
        "<ALB_LOG_BUCKET_ARN>/athena-results/admin-monitoring/*"
      ]
    },
    {
      "Sid": "WriteMonitoringQueryResults",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "<ALB_LOG_BUCKET_ARN>/athena-results/admin-monitoring/*"
    }
  ]
}
```
