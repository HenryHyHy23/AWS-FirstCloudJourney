---
title: "CloudFront và DNS"
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

## Mục tiêu

Phân phối frontend từ S3 qua CloudFront, chuyển yêu cầu API đến ALB và cấu hình HTTPS cùng DNS.

## Nội dung

1. [5.10.1 Chứng chỉ ACM cho CloudFront](./5.10.1-acm-certificate-for-cloudfront/)
2. [5.10.2 Origin và OAC](./5.10.2-origins-and-oac/)
3. [5.10.3 Cache và origin request policy](./5.10.3-cache-and-origin-policies/)
4. [5.10.4 API behavior](./5.10.4-api-behavior/)
5. [5.10.5 Function cho SPA](./5.10.5-spa-rewrite-function/)
6. [5.10.6 Bản ghi Route 53](./5.10.6-route53-records/)
7. [5.10.7 Kiểm tra distribution](./5.10.7-distribution-validation/)

Luồng triển khai: người dùng → CloudFront → S3 cho frontend; yêu cầu `/api/*` → CloudFront → ALB → ECS. Sử dụng domain và bucket đã cấu hình ở các mục trước.
