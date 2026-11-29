---
title: "Chứng chỉ ACM cho CloudFront"
weight: 1
chapter: false
pre: " <b> 5.10.1. </b> "
---

## 1. Yêu cầu chứng chỉ

1. Mở **AWS Certificate Manager** và chọn region **US East (N. Virginia) — `us-east-1`**.
2. Chọn **Request → Request a public certificate**.
3. Nhập domain frontend và tên `www` tương ứng, ví dụ `bite2business.cloud` và `www.bite2business.cloud`. Chọn **DNS validation** rồi gửi yêu cầu.

![Yêu cầu chứng chỉ CloudFront](/images/5-Workshop/5.10-CloudFront-DNS/5.10.1-ACM-Certificate-For-CloudFront/5.10.1-step-1.png)

## 2. Xác thực domain

1. Mở certificate và sao chép **CNAME name** cùng **CNAME value** của từng domain.
2. Trong public hosted zone đang quản lý domain, thêm từng bản ghi CNAME. Nếu zone nằm cùng tài khoản, có thể chọn **Create records in Route 53**.
3. Chờ certificate chuyển sang **Issued**; chọn certificate này khi cấu hình distribution ở 5.10.2.

![Xác thực chứng chỉ CloudFront](/images/5-Workshop/5.10-CloudFront-DNS/5.10.1-ACM-Certificate-For-CloudFront/5.10.1-step-2.png)
