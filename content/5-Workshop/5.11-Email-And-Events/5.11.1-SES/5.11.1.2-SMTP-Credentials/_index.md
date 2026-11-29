---
title: "Create SMTP credentials"
weight: 2
chapter: false
pre: " <b> 5.11.1.2. </b> "
---

## Create SMTP credentials

1. In SES Singapore, open **SMTP settings**. In the **IAM SMTP credentials** box, choose **Create IAM credentials**. Do not use **Mail Manager SMTP**, which adds Mail Manager processing charges.

2. Keep the generated IAM user name (format `ses-smtp-user.<date-time>`, for example `ses-smtp-user.20261122-194047` in production) and choose **Create user**.

3. Choose **Download .csv file**; the SMTP password is shown only once. Use only the **SMTP user name** and **SMTP password** columns; the **IAM user name** column is not used for SMTP sign-in.

4. Open **Secrets Manager → btb-backend → Retrieve secret value → Edit**, update `SPRING_MAIL_USERNAME` and `SPRING_MAIL_PASSWORD` with the SMTP credentials, and save.

![SMTP keys in the btb-backend secret (values blurred)](/images/5-Workshop/5.11-Email-And-Events/5.11.1-SES/5.11.1.2-SMTP-Credentials/5.11.1.2.png)
