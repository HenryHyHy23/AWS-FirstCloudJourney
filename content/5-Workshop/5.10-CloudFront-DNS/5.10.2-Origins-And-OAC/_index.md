---
title: "Origins and OAC"
weight: 2
chapter: false
pre: " <b> 5.10.2. </b> "
---

## 1. Create the distribution

1. Open **CloudFront → Distributions → Create distribution**. Select the frontend S3 bucket from 5.9, for example `btb-frontend-357646930356`.
2. Select **Origin access control (OAC)** and create an S3 OAC with **Sign requests** / **Signing behavior: always**.
3. Configure the default behavior: **Redirect HTTP to HTTPS**, methods **GET, HEAD**, and cache policy **CachingOptimized**.
4. Set **Default root object** to `index.html`. Enter the frontend and `www` domains in **Alternate domain names**, select the `us-east-1` ACM certificate from 5.10.1, and create the distribution.
5. Copy the CloudFront bucket policy into **S3 → frontend bucket → Permissions → Bucket policy** to allow the distribution to read objects.

![Create the distribution and S3 origin](/images/5-Workshop/5.10-CloudFront-DNS/5.10.2-Origins-And-OAC/5.10.2-step-1.png)

## 2. Add the API origin

1. In the distribution, open **Origins → Create origin**.
2. Enter the API domain pointing to the ALB, for example `api.bite2business.cloud`; select **HTTPS only**, port `443`, minimum TLS `TLSv1.2`, and origin name `btb-backend-alb`.
3. Set response timeout to `60` seconds, keep-alive timeout to `60` seconds, and connection attempts to `3`, then create the origin.
4. The ALB certificate in `ap-southeast-1` must cover the API origin name.

![Add the API origin](/images/5-Workshop/5.10-CloudFront-DNS/5.10.2-Origins-And-OAC/5.10.2-step-2.png)
