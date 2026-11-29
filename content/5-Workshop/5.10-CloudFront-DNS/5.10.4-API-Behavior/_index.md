---
title: "API behavior"
weight: 4
chapter: false
pre: " <b> 5.10.4. </b> "
---

## Create the API behavior

1. Open the distribution → **Behaviors → Create behavior**.
2. Enter **Path pattern** `/api/*` and select origin `btb-backend-alb`.
3. Select **Redirect HTTP to HTTPS** and allow **GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE**.
4. Select cache policy **CachingDisabled**, origin request policy **AllViewerExceptHostHeader**, and turn off **Compress objects automatically**.
5. Do not associate the SPA function with this behavior. Choose **Create behavior**.

![Create the API behavior](/images/5-Workshop/5.10-CloudFront-DNS/5.10.4-API-Behavior/5.10.4.png)
