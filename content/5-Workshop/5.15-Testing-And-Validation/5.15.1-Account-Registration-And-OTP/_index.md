---
title: "Test registration and OTP"
weight: 1
chapter: false
pre: " <b> 5.15.1. </b> "
---

1. Open `https://bite2business.cloud` → **Register**, enter test customer details, and submit.

2. Sign in as admin, open the registration request, and approve it.

3. Check the OTP email, open verification, submit the email and OTP, set a password, and sign in.

4. Test resending OTP after the cooldown; compare email delivery with `/ecs/btb-backend` logs.

5. If SES remains in sandbox, use a verified recipient.

![Configuration screenshot](/images/5-Workshop/5.15-Testing-And-Validation/5.15.1-Account-Registration-And-OTP/5.15.1.png)
