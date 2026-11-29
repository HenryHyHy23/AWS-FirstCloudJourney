---
title: "Xác thực domain SES"
weight: 1
chapter: false
pre: " <b> 5.11.1.1. </b> "
---

## 1. Tạo identity

1. Chọn region **Asia Pacific (Singapore)** → mở **Amazon SES → Configuration → Verified identities → Create identity**.

2. Chọn **Domain**, nhập `bite2business.cloud`, chọn **Easy DKIM** và **RSA 2048-bit**, rồi chọn **Create identity**.

3. Mở identity vừa tạo, tìm **DKIM** và sao chép ba cặp **CNAME name / value**.

## 2. Thêm bản ghi DNS

1. Mở **Route 53 → Hosted zones → bite2business.cloud** tại tài khoản quản lý DNS.

2. Chọn **Create record**, thêm lần lượt ba bản ghi **CNAME** theo thông tin SES. Với mỗi bản ghi, nhập tên tương đối trước `.bite2business.cloud` và value được cung cấp.

3. Quay lại SES, chờ **Identity status: Verified** và **DKIM: Successful**.

![Xác thực domain SES](/images/5-Workshop/5.11-Email-And-Events/5.11.1-SES/5.11.1.1-Domain-Verification/5.11.1.1.png)
