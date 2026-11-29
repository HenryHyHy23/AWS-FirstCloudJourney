---
title: "ACM certificate for ALB"
weight: 3
chapter: false
pre: " <b> 5.7.3. </b> "
---

## 1. Request a certificate

1. In the workshop account, select **Asia Pacific (Singapore)** — `ap-southeast-1` and open **AWS Certificate Manager → Request a certificate**.
2. Choose **Request a public certificate**. Enter the workshop API domain, for example `api.workshop.example.com`.
3. Select **DNS validation** and submit the request. Use a domain you control.

## 2. Validate DNS

1. Open the requested certificate and find the **CNAME name** and **CNAME value** under domain validation.
2. Add the CNAME to the domain public hosted zone in Route 53, or choose **Create records in Route 53**.
3. Wait until the certificate status is **Issued**, then return to 5.7.2.

![DNS certificate validation](/images/5-Workshop/5.7-ALB/5.7.3-ACM-Certificate/5.7.3.png)

This certificate is for the ALB and must be in `ap-southeast-1`. A separate CloudFront certificate is created in `us-east-1` in section 5.10.
