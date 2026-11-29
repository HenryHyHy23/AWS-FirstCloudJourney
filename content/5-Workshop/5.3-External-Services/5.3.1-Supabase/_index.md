---
title: "Supabase"
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
---

## Objective

Create a separate Supabase project for the workshop and prepare PostgreSQL and Auth configuration for the Bite to Business backend.

## 1. Create a project

1. Sign in to the [Supabase Dashboard](https://supabase.com/dashboard) and choose **New project**.
2. Choose or create an organization, name the project, and create a database password.
3. Choose **Southeast Asia (Singapore)** if available, select a suitable plan, and create the project.
4. Wait for provisioning to finish and open the dashboard.

![Supabase project dashboard](/images/5-Workshop/5.3-External-Services/5.3.1-Supabase/5.3.1-step-1.png)

## 2. Prepare the database connection

1. In the dashboard, choose **Connect** and select **Session pooler** to obtain connection details. This mode is suitable when the backend needs IPv4; use the host and username supplied by your project.
2. Record the host, port, database name, and username; store the database password securely.
3. The backend uses a JDBC URL in the form `jdbc:postgresql://<pooler-host>:5432/postgres` and receives the username and password separately. Add SSL parameters appropriate to your environment when configuring database TLS.

![Database connection details](/images/5-Workshop/5.3-External-Services/5.3.1-Supabase/5.3.1-step-2.png)

## 3. Prepare API and Authentication

1. Open **Project Settings → API Keys** to find the publishable and secret keys; obtain the Project URL from **Connect** or project settings.
2. Open **Authentication** and review email settings for the application's registration, OTP verification, and password setup flows. Configure the workshop URL in URL Configuration when the domain is ready.
3. Record the Project URL to configure `SUPABASE_URL`, `SUPABASE_AUTH_ISSUER`, and `SUPABASE_AUTH_JWK_SET_URI` for the project. The Project URL is `https://retniektrltcpakqixhx.supabase.co`; the Auth addresses are `https://retniektrltcpakqixhx.supabase.co/auth/v1` and `https://retniektrltcpakqixhx.supabase.co/auth/v1/.well-known/jwks.json`.

## 4. Schema and data

The backend uses **Flyway** migrations in `src/main/resources/db/migration`. When the backend is correctly configured and started against the practice database, Flyway checks and runs the required migrations. Review the result in Supabase after deploying the backend in the ECS section.

Schema and product data are separate. If the workshop needs sample data, prepare an authorized data source and import it separately once the schema is ready.

## 5. Prepare configuration variables

In the IAM and Secrets Manager section, configure values for the practice project: `SUPABASE_DB_URL`, `SUPABASE_DB_USERNAME`, `SUPABASE_DB_PASSWORD`, `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`, `SUPABASE_AUTH_ISSUER`, and `SUPABASE_AUTH_JWK_SET_URI`.

Hide passwords, secret keys, and sensitive connection details in screenshots; use the secret key only in the backend.
