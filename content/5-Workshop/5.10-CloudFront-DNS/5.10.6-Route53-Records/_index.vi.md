---
title: "Bản ghi Route 53"
weight: 6
chapter: false
pre: " <b> 5.10.6. </b> "
---

## Cấu hình DNS

1. Mở **Route 53 → Hosted zones** và chọn public hosted zone của domain.
2. Tạo bản ghi **A – Alias** cho domain frontend trỏ đến CloudFront distribution. Tạo thêm bản ghi `www` dạng **A – Alias** trỏ đến cùng distribution.
3. Tạo bản ghi **A – Alias** cho domain API, ví dụ `api.bite2business.cloud`, trỏ đến `btb-backend-alb`.
4. Trong CloudFront, kiểm tra hai frontend domain nằm trong **Alternate domain names** và certificate tương ứng đã được chọn.

![Bản ghi DNS frontend và API](/images/5-Workshop/5.10-CloudFront-DNS/5.10.6-Route53-Records/5.10.6.png)
