---
title: "CloudFront invalidation"
weight: 5
chapter: false
pre: " <b> 5.14.5. </b> "
---

1. In the frontend workflow, set distribution ID to `E25S0WFMJSV8J` (example value).

2. After uploading to S3, run `aws cloudfront create-invalidation --distribution-id E25S0WFMJSV8J --paths "/*"`.

3. Open **CloudFront → distribution → Invalidations** and confirm the invalidation is **Completed**.

4. Open `https://bite2business.cloud`, reload, and check the new build.

![Configuration screenshot](/images/5-Workshop/5.14-CICD/5.14.5-CloudFront-Invalidation/5.14.5.png)
