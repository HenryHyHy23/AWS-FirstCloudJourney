---
title: "GitHub OIDC and IAM roles"
weight: 1
chapter: false
pre: " <b> 5.14.1. </b> "
---

1. Open **IAM → Identity providers → Add provider**. Select **OpenID Connect**, provider URL `https://token.actions.githubusercontent.com`, audience `sts.amazonaws.com`, and create the provider.

2. Open **IAM → Roles → Create role → Web identity**, then select the provider and audience.

3. Restrict organization `AWS-FP`, the actual backend repository, and branch `feat/prod`; create role `btb-github-actions-be`.

4. Create `btb-github-actions-fe` similarly for the frontend repository and `feat/prod`.

5. Grant backend role ECR push, ECS describe/register/update, and `iam:PassRole` limited to the ECS roles; grant frontend role S3 list/write and CloudFront invalidation.

6. Keep `permissions: id-token: write` and `contents: read` in the workflows; verify exact repository names in the trust policies.

{{% notice info %}}
**Expected result (demo)**

```text
GitHub Actions → Configure AWS credentials

Run aws-actions/configure-aws-credentials@v4
Assuming role with OIDC
Authenticated as assumedRoleId AROA****************:GitHubActions

IAM → Identity providers
token.actions.githubusercontent.com    OpenID Connect    sts.amazonaws.com
```
{{% /notice %}}

## Backend policy

Open role `btb-github-actions-be` → **Add permissions → Create inline policy → JSON**; paste and create `btb-github-actions-bePolicy`:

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

## Frontend policy

Open role `btb-github-actions-fe` and create inline policy `btb-github-actions-fePolicy` with:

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
