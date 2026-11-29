---
title: "SePay"
weight: 4
chapter: false
pre: " <b> 5.3.4. </b> "
---

## Objective

Prepare SePay so the application can create bank-transfer payments and receive transaction notifications through webhooks.

## 1. Sign in and select an environment

1. Open [my.sepay.vn](https://my.sepay.vn/) and sign in to a company account authorized to configure SePay.
2. Check the selected environment. The workshop describes the **Live** configuration; Live transactions can involve real money. To test first, enable **Test mode** in the sidebar and create separate test resources.

![SePay dashboard](/images/5-Workshop/5.3-External-Services/5.3.4-SePay/5.3.4-step-1.png)

## 2. Prepare the receiving account

1. In SePay, open **Bank accounts** and configure the receiving account for the selected environment.
2. If the payment flow uses a virtual account (VA), configure the corresponding VA and check the account information in SePay.
3. Record the information needed by the backend: the bank account and virtual account. Use the workshop environment's details.

![Receiving account](/images/5-Workshop/5.3-External-Services/5.3.4-SePay/5.3.4-step-2.png)

## 3. Configure the webhook

1. Open **Webhook integration → Add webhook** in the selected environment.
2. Choose to send to your application URL. Once the backend and API domain are available, enter:

   ```text
   https://<workshop-api-domain>/api/payments/sepay/webhook
   ```

3. Select the account and transaction filters that match the receiving account, payment code, and VA in use.
4. Under authentication, select **HMAC-SHA256** and generate a Secret Key. Store it securely to configure the same value in the backend.
5. Save the webhook and check its status. Send a test after deploying and configuring the backend.

The backend validates `X-SePay-Timestamp` and `X-SePay-Signature` using HMAC-SHA256; the SePay key must match the backend's `SEPAY_WEBHOOK_SECRET`.

![SePay webhook configuration](/images/5-Workshop/5.3-External-Services/5.3.4-SePay/5.3.4-step-3.png)

## 4. Prepare backend configuration

The following variables will be configured in the AWS Secrets Manager and ECS sections:

| Variable | Purpose |
| --- | --- |
| `SEPAY_BANK_ACCOUNT` | Bank account used to receive and reconcile transactions. |
| `SEPAY_VIRTUAL_ACCOUNT` | Virtual account displayed in payment details. |
| `SEPAY_WEBHOOK_SECRET` | Secret Key configured for the HMAC-SHA256 webhook. |
| `SEPAY_API_TOKEN` | User API token for reconciliation; leave empty when not used. |
