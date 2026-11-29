---
title: "Cache and origin request policies"
weight: 3
chapter: false
pre: " <b> 5.10.3. </b> "
---

## Configure policies

1. Open the distribution → **Behaviors** → select the default behavior → **Edit**.
2. Select the frontend S3 origin, viewer protocol **Redirect HTTP to HTTPS**, and AWS managed cache policy **CachingOptimized**. Save.
3. The API behavior in 5.10.4 uses **CachingDisabled** and origin request policy **AllViewerExceptHostHeader** to forward requests to the backend.

![Frontend cache policy](/images/5-Workshop/5.10-CloudFront-DNS/5.10.3-Cache-And-Origin-Policies/5.10.3.png)
