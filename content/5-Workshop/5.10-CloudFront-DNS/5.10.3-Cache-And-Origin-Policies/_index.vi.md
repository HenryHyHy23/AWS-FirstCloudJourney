---
title: "Cache và origin request policy"
weight: 3
chapter: false
pre: " <b> 5.10.3. </b> "
---

## Cấu hình policy

1. Mở distribution → **Behaviors** → chọn behavior mặc định → **Edit**.
2. Chọn origin S3 frontend, viewer protocol **Redirect HTTP to HTTPS** và cache policy AWS managed **CachingOptimized**. Lưu cấu hình.
3. Behavior API ở 5.10.4 sử dụng **CachingDisabled** và origin request policy **AllViewerExceptHostHeader** để chuyển request đến backend.

![Cache policy của frontend](/images/5-Workshop/5.10-CloudFront-DNS/5.10.3-Cache-And-Origin-Policies/5.10.3.png)
