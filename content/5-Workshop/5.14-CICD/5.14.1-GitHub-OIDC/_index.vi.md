---
title: "GitHub OIDC và IAM role"
weight: 1
chapter: false
pre: " <b> 5.14.1. </b> "
---

1. Mở **IAM → Identity providers → Add provider**. Chọn **OpenID Connect**, provider URL `https://token.actions.githubusercontent.com`, audience `sts.amazonaws.com`; tạo provider.

2. Mở **IAM → Roles → Create role → Web identity**, chọn provider và audience vừa tạo.

3. Giới hạn GitHub organization `AWS-FP`, repository backend thực tế và branch `feat/prod`; tạo role `btb-github-actions-be`.

4. Tạo role `btb-github-actions-fe` tương tự, giới hạn repository frontend và branch `feat/prod`.

5. Cấp backend role quyền ECR push, ECS describe/register/update và `iam:PassRole` giới hạn vào hai ECS role; cấp frontend role S3 list/write bucket frontend và CloudFront create invalidation.

6. Trong workflows, giữ `permissions: id-token: write` và `contents: read`; đối chiếu chính xác tên repository trên GitHub với trust policy.

{{% notice info %}}
**Kết quả mong đợi (minh họa)**

```text
GitHub Actions → Configure AWS credentials

Run aws-actions/configure-aws-credentials@v4
Assuming role with OIDC
Authenticated as assumedRoleId AROA****************:GitHubActions

IAM → Identity providers
token.actions.githubusercontent.com    OpenID Connect    sts.amazonaws.com
```
{{% /notice %}}

## Policy backend

Mở role `btb-github-actions-be` → **Add permissions → Create inline policy → JSON**; dán và tạo policy `btb-github-actions-bePolicy`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "ecs:RegisterTaskDefinition",
        "ecs:DescribeTaskDefinition"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:CompleteLayerUpload",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:PutImage"
      ],
      "Resource": "arn:aws:ecr:ap-southeast-1:357646930356:repository/generate-ui-be"
    },
    {
      "Effect": "Allow",
      "Action": ["ecs:DescribeServices", "ecs:UpdateService"],
      "Resource": "arn:aws:ecs:ap-southeast-1:357646930356:service/btb-cluster/btb-backend-service"
    },
    {
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": [
        "arn:aws:iam::357646930356:role/ecsTaskExecutionRole",
        "arn:aws:iam::357646930356:role/btb-backend-bedrock-role"
      ],
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "ecs-tasks.amazonaws.com"
        }
      }
    }
  ]
}
```

## Policy frontend

Mở role `btb-github-actions-fe`, tạo inline policy `btb-github-actions-fePolicy` với JSON:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::btb-frontend-357646930356"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::btb-frontend-357646930356/*"
    },
    {
      "Effect": "Allow",
      "Action": "cloudfront:CreateInvalidation",
      "Resource": "arn:aws:cloudfront::357646930356:distribution/E25S0WFMJSV8J"
    }
  ]
}
```
