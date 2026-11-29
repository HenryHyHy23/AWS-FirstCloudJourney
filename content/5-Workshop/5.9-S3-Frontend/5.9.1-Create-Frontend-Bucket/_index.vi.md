---
title: "Tạo bucket frontend"
weight: 1
chapter: false
pre: " <b> 5.9.1. </b> "
---

## 1. Tạo bucket

1. Đăng nhập tài khoản AWS workshop, mở **Amazon S3 → General purpose buckets → Create bucket**.
2. Chọn **AWS Region: Asia Pacific (Singapore)** — `ap-southeast-1` và loại bucket **General purpose**.
3. Nhập tên bucket, ví dụ `btb-frontend-357646930356`. Tên bucket phải duy nhất trên S3; nếu tên đã được dùng, chọn tên duy nhất khác và ghi lại.
4. Ở **Object Ownership**, chọn **ACLs disabled (recommended) / Bucket owner enforced**.
5. Giữ **Block all public access** bật, để bucket versioning **Disable**, và chọn default encryption **Server-side encryption with Amazon S3 managed keys (SSE-S3/AES-256)**.
6. Kiểm tra cấu hình và chọn **Create bucket**.

![Tạo bucket frontend](/images/5-Workshop/5.9-S3-Frontend/5.9.1-Create-Frontend-Bucket/5.9.1.png)
