---
title: "Validate the distribution"
weight: 7
chapter: false
pre: " <b> 5.10.7. </b> "
---

## Validate

1. In **CloudFront → Distributions**, wait for the distribution deployment to complete.
2. Open the frontend domain over HTTPS and check that the home page loads.
3. Open a frontend route directly, for example `/login`, and refresh to check the SPA function.
4. Check that `https://<frontend-domain>/api/health` returns a backend response.
5. Open **Developer Tools → Network** and check frontend and API requests and responses.
6. After uploading a new frontend build in 5.9, create a `/*` invalidation under **CloudFront → Invalidations** to refresh cached content.

{{% notice info %}}
**Expected result (demo)**

```text
PS> curl.exe -sI https://bite2business.cloud/login
HTTP/1.1 200 OK
Content-Type: text/html
X-Cache: Hit from cloudfront

PS> curl.exe -s https://bite2business.cloud/api/health
{"status":"UP","service":"Bite to Business API"}
```
{{% /notice %}}
