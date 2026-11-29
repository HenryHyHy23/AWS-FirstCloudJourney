---
title: "Create the customer notifier"
weight: 2
chapter: false
pre: " <b> 5.11.4.2. </b> "
---

## 1. Create the function

1. Open **Lambda → Functions → Create function → Author from scratch**.

2. Name it `btb-customer-notifier`, select **Node.js 22.x**, architecture **arm64** (about 20% cheaper than x86_64), and existing role `btb-customer-notifier-role`. Create the function.

3. Under **Code → Upload from → .zip file**, select the `aws-lambda/btb-customer-notifier.zip` file in the project source materials, then **Save**.

4. Under **Runtime settings**, set handler `index.handler`; under **General configuration**, set memory `256 MB` and timeout `30 seconds`.

## 2. Configure variables

The production function has **no environment variables**: the code already defaults to `DB_SECRET_ID=btb-backend`, `FROM_EMAIL=Bite to Business <no-reply@bite2business.cloud>`, `APP_BASE_URL=https://bite2business.cloud`, `DB_PORT=6543` (Supabase transaction pooler), and `SUPPORT_EMAIL` for the support link in emails.

Only if your names differ, open **Configuration → Environment variables → Edit**, add the variables to override, and choose **Save**. The function reads database credentials from the secret and calls SES to send email.

![Configure the customer notifier](/images/5-Workshop/5.11-Email-And-Events/5.11.4-Lambda/5.11.4.2-Customer-Notifier/5.11.4.2.png)
