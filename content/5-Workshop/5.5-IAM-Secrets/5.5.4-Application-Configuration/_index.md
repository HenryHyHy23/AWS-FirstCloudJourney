---
title: "Application configuration"
weight: 4
chapter: false
pre: " <b> 5.5.4. </b> "
---

## 1. Supabase connection

Prepare these values from the workshop Supabase project:

| Variable                                          | Value to enter                                                                                          |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `SUPABASE_DB_URL`                                 | JDBC URL, for example `jdbc:postgresql://<pooler-host>:5432/postgres`, with suitable SSL configuration. |
| `SUPABASE_DB_USERNAME`                            | Username from the Supabase project Session pooler.                                                         |
| `SUPABASE_DB_PASSWORD`                            | Supabase project database password.                                                                                  |
| `SUPABASE_URL`                                    | `https://retniektrltcpakqixhx.supabase.co`.                                                                                        |
| `SUPABASE_AUTH_ISSUER`                            | `https://retniektrltcpakqixhx.supabase.co/auth/v1`.                                                                                |
| `SUPABASE_AUTH_JWK_SET_URI`                       | `https://retniektrltcpakqixhx.supabase.co/auth/v1/.well-known/jwks.json`.                                                          |
| `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY` | Keys from the Supabase project; use the secret key only in the backend.                                      |

Configure `SUPABASE_URL`, issuer, and JWKS for the Supabase project. `SUPABASE_DB_URL` is a JDBC URL.

| Variable | Value |
| --- | --- |
| `APP_FRONTEND_BASE_URL` | `https://bite2business.cloud` |
| `APP_BACKEND_BASE_URL` | `https://api.bite2business.cloud` |
| `APP_CORS_ALLOWED_ORIGINS` | `https://bite2business.cloud,https://www.bite2business.cloud` |
| `APP_MAIL_FROM` | `no-reply@bite2business.cloud` |
| `SPRING_MAIL_HOST` | `email-smtp.ap-southeast-1.amazonaws.com` |

## 2. Domains and runtime environment

In the ECS task, configure `SPRING_PROFILES_ACTIVE=prod`, `APP_FRONTEND_BASE_URL`, `APP_BACKEND_BASE_URL`, and `APP_CORS_ALLOWED_ORIGINS` for the workshop domains. Configure `APP_MAIL_FROM` and `SPRING_MAIL_HOST` for SES after completing the email section. The `prod` profile requires `SPRING_MAIL_USERNAME` and `SPRING_MAIL_PASSWORD`; prepare SMTP credentials before starting a task with this profile.

The backend also uses `VIETMAP_SERVICES_KEY`, `CLOUDINARY_*`, and `SEPAY_*` variables. Sensitive values come from the secret in 5.5.3; frontend/backend domains are regular environment variables. The frontend receives `VITE_VIETMAP_TILEMAP_KEY` at build time in section 5.14.

## 3. Check during deployment

In section 5.8, map each secret key and variable into the container. After the task starts, check its health and database connection; Flyway runs migrations according to the backend configuration. Validate email, maps, and payment features after their corresponding services have been configured.

{{% notice info %}}
**Expected result (demo)**

```text
CloudWatch → /ecs/btb-backend → ecs/btb-backend/<task-id>

INFO  HikariPool-1 - Start completed.
INFO  Flyway: Successfully validated <n> migrations
INFO  Flyway: Schema "public" is up to date. No migration necessary.
INFO  Tomcat started on port 8080 (http) with context path '/'
INFO  Started GenerateUiBeApplication in <x> seconds

PS> curl.exe -s https://api.bite2business.cloud/api/health
{"status":"UP","service":"Bite to Business API"}
```
{{% /notice %}}
