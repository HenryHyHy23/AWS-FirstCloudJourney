---
title: "Verify the SES domain"
weight: 1
chapter: false
pre: " <b> 5.11.1.1. </b> "
---

## 1. Create the identity

1. Select **Asia Pacific (Singapore)** → open **Amazon SES → Configuration → Verified identities → Create identity**.

2. Choose **Domain**, enter `bite2business.cloud`, select **Easy DKIM** and **RSA 2048-bit**, then choose **Create identity**.

3. Open the identity, find **DKIM**, and copy the three **CNAME name / value** pairs.

## 2. Add DNS records

1. Open **Route 53 → Hosted zones → bite2business.cloud** in the account managing DNS.

2. Choose **Create record** and add the three **CNAME** records from SES. Enter the name relative to `.bite2business.cloud` and the supplied value.

3. Return to SES and wait for **Identity status: Verified** and **DKIM: Successful**.

![Verify SES domain](/images/5-Workshop/5.11-Email-And-Events/5.11.1-SES/5.11.1.1-Domain-Verification/5.11.1.1.png)
