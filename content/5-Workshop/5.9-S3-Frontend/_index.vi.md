---
title: "Amazon S3 frontend"
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

## Mục tiêu

Tạo bucket S3 private để lưu bản build frontend React. CloudFront sẽ đọc bucket qua Origin Access Control (OAC) ở phần 5.10.

## Nội dung

1. [5.9.1 Tạo bucket frontend](./5.9.1-create-frontend-bucket/)
2. [5.9.2 Chặn truy cập public](./5.9.2-block-public-access/)
3. [5.9.3 Build và tải frontend](./5.9.3-build-and-upload/)

Frontend được lưu trên S3 tại `ap-southeast-1`, chặn truy cập public và không bật S3 static website hosting. GitHub Actions build frontend, đồng bộ thư mục `dist` lên S3 và tạo CloudFront invalidation.
