---
title: "Chứng chỉ ACM cho ALB"
weight: 3
chapter: false
pre: " <b> 5.7.3. </b> "
---

## 1. Yêu cầu chứng chỉ

1. Trong tài khoản workshop, chọn region **Asia Pacific (Singapore)** — `ap-southeast-1` và mở **AWS Certificate Manager → Request a certificate**.
2. Chọn **Request a public certificate**. Nhập domain API của môi trường workshop, ví dụ `api.workshop.example.com`.
3. Chọn **DNS validation**, sau đó gửi yêu cầu. Sử dụng domain bạn quản lý.

## 2. Xác thực DNS

1. Mở certificate vừa yêu cầu, tìm bản ghi **CNAME name** và **CNAME value** trong phần domain validation.
2. Thêm CNAME vào public hosted zone của domain trong Route 53 hoặc chọn **Create records in Route 53**.
3. Chờ certificate chuyển sang **Issued** rồi quay lại 5.7.2.

![Xác thực chứng chỉ DNS](/images/5-Workshop/5.7-ALB/5.7.3-ACM-Certificate/5.7.3.png)

Chứng chỉ này dành cho ALB và phải ở `ap-southeast-1`. Chứng chỉ CloudFront được tạo riêng tại `us-east-1` ở phần 5.10.
