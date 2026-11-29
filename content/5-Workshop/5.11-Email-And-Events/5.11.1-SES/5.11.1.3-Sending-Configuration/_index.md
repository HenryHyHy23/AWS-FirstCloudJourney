---
title: "Configure email sending"
weight: 3
chapter: false
pre: " <b> 5.11.1.3. </b> "
---

## 1. Check sending access

1. In **SES → Account dashboard**, check sandbox status. In the sandbox, recipients must be verified; use **Verified identities → Create identity → Email address** to verify a test address.

2. To send to unverified customers, open **Account dashboard → Request production access** and submit the request.

## 2. Configure the backend

1. Open **ECS → Task definitions → btb-backend → Create new revision**.

2. Set `SPRING_MAIL_HOST=email-smtp.ap-southeast-1.amazonaws.com` and `APP_MAIL_FROM=no-reply@bite2business.cloud`. Map `SPRING_MAIL_USERNAME` and `SPRING_MAIL_PASSWORD` from `btb-backend` as in 5.8.3.

3. Save the revision, update the ECS service to use it, and test an OTP email.

![Configure email sending](/images/5-Workshop/5.11-Email-And-Events/5.11.1-SES/5.11.1.3-Sending-Configuration/5.11.1.3.png)
