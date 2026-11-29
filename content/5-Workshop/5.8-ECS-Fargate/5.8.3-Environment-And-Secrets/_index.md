---
title: "Environment variables and secrets"
weight: 3
chapter: false
pre: " <b> 5.8.3. </b> "
---

## 1. Container environment variables

On the task definition container screen, add the following variables. Use the workshop domain and email values. This workshop uses the Supabase project.

| Variable | Value |
| --- | --- |
| `SPRING_PROFILES_ACTIVE` | `prod` |
| `JAVA_TOOL_OPTIONS` | `-XX:MaxRAMPercentage=60` |
| `APP_FRONTEND_BASE_URL` | Workshop frontend HTTPS URL |
| `APP_BACKEND_BASE_URL` | Workshop API HTTPS URL |
| `APP_CORS_ALLOWED_ORIGINS` | Allowed frontend origins, comma-separated |
| `APP_MAIL_FROM` | Sender address from the verified SES domain |
| `APP_MAIL_SUPPORT_EMAIL` | Workshop support email |
| `SPRING_MAIL_HOST` | `email-smtp.ap-southeast-1.amazonaws.com` |
| `SUPABASE_URL` | https://retniektrltcpakqixhx.supabase.co |
| `SUPABASE_AUTH_ISSUER` | `https://retniektrltcpakqixhx.supabase.co/auth/v1` |
| `SUPABASE_AUTH_JWK_SET_URI` | `https://retniektrltcpakqixhx.supabase.co/auth/v1/.well-known/jwks.json` |

## 2. Map secrets into the container

Map individual secret JSON keys to container variables. Under **Environment variables**, select **ValueFrom / Secrets Manager** as offered by the Console and enter the ARN in this form:

```text
<SECRET_ARN>:<JSON_KEY>::
```

Use these keys:

- Database/Auth: `SUPABASE_DB_URL`, `SUPABASE_DB_USERNAME`, `SUPABASE_DB_PASSWORD`, `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`.
- SMTP: `SPRING_MAIL_USERNAME`, `SPRING_MAIL_PASSWORD`.
- Cloudinary/Vietmap: `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, `VIETMAP_SERVICES_KEY`.
- SePay: `SEPAY_BANK_ACCOUNT`, `SEPAY_VIRTUAL_ACCOUNT`, `SEPAY_WEBHOOK_SECRET`, `SEPAY_API_TOKEN` if used.

Reference only keys that exist in the secret; map each key separately. The `prod` profile needs `SPRING_MAIL_USERNAME` and `SPRING_MAIL_PASSWORD`. Ensure the execution role can read the secret. Deploy a new task after changing a secret value so it receives the update.

![Environment variables and secrets](/images/5-Workshop/5.8-ECS-Fargate/5.8.3-Environment-And-Secrets/5.8.3.png)

## 3. Enable events and AI after creating services

Configure `APP_OUTBOX_ENABLED=true`, `APP_OUTBOX_RELAY_ENABLED=true`, `APP_OUTBOX_DEFAULT_DESTINATION=EVENTBRIDGE`, `APP_OUTBOX_EVENTBRIDGE_ENABLED=true`, `APP_OUTBOX_SQS_ENABLED=true`, the `btb-events` bus, and the queue URL. Add their URL, variables, and policies in 5.11. Configure `BEDROCK_GUARDRAIL_ID` and `BEDROCK_GUARDRAIL_VERSION` for the new Guardrail in 5.12.

To start before those resources exist, leave the corresponding features disabled by default; after 5.11–5.12, create a revision and redeploy with the configuration above.
