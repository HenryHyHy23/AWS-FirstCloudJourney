---
title: "API behavior"
weight: 4
chapter: false
pre: " <b> 5.10.4. </b> "
---

## Tạo behavior cho API

1. Mở distribution → **Behaviors → Create behavior**.
2. Nhập **Path pattern** `/api/*` và chọn origin `btb-backend-alb`.
3. Chọn **Redirect HTTP to HTTPS** và cho phép các method **GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE**.
4. Chọn cache policy **CachingDisabled**, origin request policy **AllViewerExceptHostHeader**, và tắt **Compress objects automatically**.
5. Không gắn SPA function vào behavior này. Chọn **Create behavior**.

![Tạo API behavior](/images/5-Workshop/5.10-CloudFront-DNS/5.10.4-API-Behavior/5.10.4.png)
