---
title: "Origin và OAC"
weight: 2
chapter: false
pre: " <b> 5.10.2. </b> "
---

## 1. Tạo distribution

1. Mở **CloudFront → Distributions → Create distribution**. Chọn origin S3 là bucket frontend ở 5.9, ví dụ `btb-frontend-357646930356`.
2. Chọn **Origin access control (OAC)**, tạo OAC cho S3 với **Sign requests** / **Signing behavior: always**.
3. Cấu hình default behavior: **Redirect HTTP to HTTPS**, methods **GET, HEAD**, cache policy **CachingOptimized**.
4. Đặt **Default root object** là `index.html`. Nhập frontend domain và `www` tại **Alternate domain names**, chọn certificate ACM `us-east-1` từ 5.10.1, rồi tạo distribution.
5. Sao chép bucket policy do CloudFront cung cấp và thêm vào **S3 → frontend bucket → Permissions → Bucket policy** để distribution đọc object.

![Tạo distribution và S3 origin](/images/5-Workshop/5.10-CloudFront-DNS/5.10.2-Origins-And-OAC/5.10.2-step-1.png)

## 2. Thêm API origin

1. Trong distribution, mở **Origins → Create origin**.
2. Nhập domain API trỏ tới ALB, ví dụ `api.bite2business.cloud`; chọn **HTTPS only**, port `443`, TLS tối thiểu `TLSv1.2`, origin name `btb-backend-alb`.
3. Đặt response timeout `60` giây, keep-alive timeout `60` giây và connection attempts `3`, rồi tạo origin.
4. Certificate trên ALB tại `ap-southeast-1` phải bao phủ đúng tên API origin.

![Thêm API origin](/images/5-Workshop/5.10-CloudFront-DNS/5.10.2-Origins-And-OAC/5.10.2-step-2.png)
