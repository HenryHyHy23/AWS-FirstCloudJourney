---
title: "ECS execution role"
weight: 1
chapter: false
pre: " <b> 5.5.1. </b> "
---

## 1. Create the role

1. In the AWS Console, open **IAM → Roles → Create role**.
2. Choose **AWS service**, use case **Elastic Container Service → Elastic Container Service Task**, then **Next**.
3. Attach the AWS managed policy **AmazonECSTaskExecutionRolePolicy** and continue.
4. Name the role `ecsTaskExecutionRole` and create it. If this name already exists in the new account, inspect its trust relationship and policies before using it.

![Create the ECS execution role](/images/5-Workshop/5.5-IAM-Secrets/5.5.1-ECS-Execution-Role/5.5.1.png)

## 2. Grant secret access

After creating the `btb-backend` secret in section 5.5.3, return to the role → **Add permissions → Create inline policy**. Paste the following JSON and save the policy as `ReadBtbBackendSecret`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:ap-southeast-1:357646930356:secret:btb-backend-BZhTb0"
    }
  ]
}
```

When creating the secret in section 5.5.3, keep the default Secrets Manager key (`aws/secretsmanager`).
The execution role only needs `secretsmanager:GetSecretValue` for that secret as described above.
A separate `kms:Decrypt` policy is not required in this case.
