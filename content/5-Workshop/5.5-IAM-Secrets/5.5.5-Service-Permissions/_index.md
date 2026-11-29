---
title: "AWS service permissions"
weight: 5
chapter: false
pre: " <b> 5.5.5. </b> "
---

## Objective

Add inline policies to the `btb-backend-bedrock-role` task role so the backend can call AWS services. Complete this in stages because some policies require ARNs for resources that have not been created yet.

## 1. Create the CloudWatch metrics policy

1. Open **IAM → Roles → btb-backend-bedrock-role**.
2. Choose **Add permissions → Create inline policy → JSON**.
3. Replace the example content with this JSON:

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

4. Choose **Next**, enter policy name `btb-cloudwatch-read-metrics`, and choose **Create policy**.
5. Confirm the policy appears in the task role's **Permissions** tab. If it already exists, review it instead of creating a duplicate.

{{% notice info %}}
**Expected result (demo)**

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

## 2. Policies to complete later

| When | Inline policy | Resources to prepare |
| --- | --- | --- |
| After 5.11 | `btb-eventbridge-put-events` | `btb-events` event bus |
| After 5.11 | `btb-outbox-sqs-send` | `btb-customer-events` queue |
| After 5.12 | `btb-nova-pro-invoke` | Nova Pro inference profile |
| After 5.12 | `btb-bedrock-guardrail` | Guardrail and profile according to the actual configuration |
| After 5.13 | `btb-admin-monitoring-read-logs` | CloudWatch Logs, RUM, Athena, Glue, and the ALB logs bucket |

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
      "Resource": [
        "<GUARDRAIL_ARN>",
        "<GUARDRAIL_PROFILE_ARN>"
      ]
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
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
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
