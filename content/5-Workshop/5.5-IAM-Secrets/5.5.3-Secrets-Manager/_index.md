---
title: "Create the backend secret"
weight: 3
chapter: false
pre: " <b> 5.5.3. </b> "
---

## 1. Create a secret

1. In **Asia Pacific (Singapore)**, open **Secrets Manager → Store a new secret**.
2. Choose **Other type of secret** and **Key/value**. Add keys whose workshop values are available; key names must match the application variables.
3. Choose an appropriate encryption key, select **Next**, name the secret `btb-backend`, and create it.
4. Open the new secret and record its full **Secret ARN** in the new account. Return to 5.5.1 to grant `secretsmanager:GetSecretValue` to the execution role.

{{% notice info %}}
**Expected result (demo)**

```text
Secret name:  btb-backend
Region:       ap-southeast-1
Secret ARN:   arn:aws:secretsmanager:ap-southeast-1:<ACCOUNT_ID>:secret:btb-backend-XXXXXX

Secret key                 Secret value
SUPABASE_DB_URL            jdbc:postgresql://<pooler-host>:5432/postgres?sslmode=require
SUPABASE_DB_USERNAME       ********
SUPABASE_DB_PASSWORD       ********
SUPABASE_PUBLISHABLE_KEY   ********
SUPABASE_SECRET_KEY        ********
CLOUDINARY_CLOUD_NAME      ********
CLOUDINARY_API_KEY         ********
CLOUDINARY_API_SECRET      ********
VIETMAP_SERVICES_KEY       ********
SPRING_MAIL_USERNAME       ********
SPRING_MAIL_PASSWORD       ********
SEPAY_BANK_ACCOUNT         ********
SEPAY_VIRTUAL_ACCOUNT      ********
SEPAY_WEBHOOK_SECRET       ********
SEPAY_API_TOKEN            ********
```
{{% /notice %}}

## 2. Keys to prepare

| Group             | Key names                                                                                                          |
| ----------------- | ------------------------------------------------------------------------------------------------------------------ |
| Supabase database | `SUPABASE_DB_URL`, `SUPABASE_DB_USERNAME`, `SUPABASE_DB_PASSWORD`                                                  |
| Supabase API      | `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`                                                                  |
| Cloudinary        | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`                                             |
| Vietmap           | `VIETMAP_SERVICES_KEY`                                                                                             |
| SMTP email        | `SPRING_MAIL_USERNAME`, `SPRING_MAIL_PASSWORD`                                                                     |
| SePay             | `SEPAY_BANK_ACCOUNT`, `SEPAY_VIRTUAL_ACCOUNT`, `SEPAY_WEBHOOK_SECRET`, `SEPAY_API_TOKEN` if reconciliation is used |

Configure the keys above in the `btb-backend` secret. Before creating the ECS task, ensure each referenced key exists; a missing key can prevent the task from starting.

The secret's JSON elements will be mapped individually to container environment variables in section 5.8.3. Hide secret values in screenshots.
