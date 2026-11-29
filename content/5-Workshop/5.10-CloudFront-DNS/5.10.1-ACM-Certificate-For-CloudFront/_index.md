---
title: "ACM certificate for CloudFront"
weight: 1
chapter: false
pre: " <b> 5.10.1. </b> "
---

## 1. Request a certificate

1. Open **AWS Certificate Manager** and select **US East (N. Virginia) — `us-east-1`**.
2. Choose **Request → Request a public certificate**.
3. Enter the frontend domain and its `www` name, for example `bite2business.cloud` and `www.bite2business.cloud`. Select **DNS validation** and submit.

![Request the CloudFront certificate](/images/5-Workshop/5.10-CloudFront-DNS/5.10.1-ACM-Certificate-For-CloudFront/5.10.1-step-1.png)

## 2. Validate the domains

1. Open the certificate and copy the **CNAME name** and **CNAME value** for each domain.
2. Add each CNAME to the authoritative public hosted zone. If the zone is in the same account, use **Create records in Route 53**.
3. Wait for **Issued**, then select the certificate when configuring the distribution in 5.10.2.

![Validate the CloudFront certificate](/images/5-Workshop/5.10-CloudFront-DNS/5.10.1-ACM-Certificate-For-CloudFront/5.10.1-step-2.png)
