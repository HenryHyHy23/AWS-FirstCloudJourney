---
title: "CloudFront invalidation"
weight: 5
chapter: false
pre: " <b> 5.14.5. </b> "
---

1. Trong workflow frontend, cập nhật distribution ID thành `E25S0WFMJSV8J (giá trị mẫu)`.

2. Sau bước upload S3, chạy `aws cloudfront create-invalidation --distribution-id E25S0WFMJSV8J --paths "/*"`.

3. Mở **CloudFront → distribution → Invalidations**, kiểm tra invalidation chuyển sang **Completed**.

4. Mở `https://bite2business.cloud`, tải lại trang và kiểm tra bản build mới.

![Ảnh cấu hình](/images/5-Workshop/5.14-CICD/5.14.5-CloudFront-Invalidation/5.14.5.png)
