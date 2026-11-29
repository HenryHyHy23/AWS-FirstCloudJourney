---
title: "Block public access"
weight: 2
chapter: false
pre: " <b> 5.9.2. </b> "
---

## 1. Check Block Public Access

1. Open **Amazon S3 → frontend bucket → Permissions**.
2. Under **Block public access (bucket settings)**, verify **Block all public access** is enabled, including all four options.
3. Under **Object Ownership**, verify **Bucket owner enforced** is selected and ACLs are disabled.

![Block Public Access](/images/5-Workshop/5.9-S3-Frontend/5.9.2-Block-Public-Access/5.9.2-step-1.png)

## 2. Connect CloudFront later

The bucket remains private. In section **5.10**, after creating the CloudFront distribution and OAC, configure a bucket policy allowing the CloudFront service principal `cloudfront.amazonaws.com` to read objects, restricted to the workshop distribution ARN.

Do not create a public bucket policy or enable static website hosting to serve the site. CloudFront cannot read the bucket until OAC and the bucket policy are configured.

![Review bucket permissions](/images/5-Workshop/5.9-S3-Frontend/5.9.2-Block-Public-Access/5.9.2-step-2.png)
