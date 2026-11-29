---
title: "Test SePay Live mode"
weight: 3
chapter: false
pre: " <b> 5.15.3. </b> "
---

## 1. Check Live configuration

1. Sign in to SePay and select **Live mode**.
2. Check the receiving bank account and enabled Live webhook pointing to the corresponding HTTPS backend endpoint: `https://<api-domain>/api/payments/sepay/webhook`.

## 2. Pay for an order

1. Create an order on the website and choose the SePay bank transfer payment method.
2. Check the amount, receiving account, and transfer content shown on the payment page.
3. Scan the QR code with a banking app or enter the transfer details; confirm the exact amount and order transfer content, then make the transfer.

![Payment page with the SePay QR code](/images/5-Workshop/5.15-Testing-And-Validation/5.15.3-SePay-Sandbox-Payment/5.15.3-step-1.png)

## 3. Check the result

1. In SePay Live, open **Transactions** and check the incoming transfer.

![Incoming transaction in SePay](/images/5-Workshop/5.15-Testing-And-Validation/5.15.3-SePay-Sandbox-Payment/5.15.3-step-3.png)

2. Open **Webhook Logs** or webhook history to inspect delivery and the backend response.
3. Return to the order and check payment status; compare backend logs, EventBridge/SQS, and the confirmation email.

Live mode uses real bank transactions and real money.

![Order marked as paid](/images/5-Workshop/5.15-Testing-And-Validation/5.15.3-SePay-Sandbox-Payment/5.15.3-step-2.png)
