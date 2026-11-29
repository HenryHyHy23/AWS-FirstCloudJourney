---
title: "Chặn truy cập public"
weight: 2
chapter: false
pre: " <b> 5.9.2. </b> "
---

## 1. Kiểm tra Block Public Access

1. Mở **Amazon S3 → bucket frontend → Permissions**.
2. Trong **Block public access (bucket settings)**, kiểm tra **Block all public access** đang bật, bao gồm bốn tùy chọn bên dưới.
3. Trong **Object Ownership**, kiểm tra **Bucket owner enforced** và ACLs đã tắt.

![Block Public Access](/images/5-Workshop/5.9-S3-Frontend/5.9.2-Block-Public-Access/5.9.2-step-1.png)

## 2. Kết nối CloudFront ở bước sau

Bucket vẫn private. Ở phần **5.10**, sau khi tạo CloudFront distribution và OAC, cấu hình bucket policy cho CloudFront service principal `cloudfront.amazonaws.com` đọc object, giới hạn theo ARN của distribution workshop.

Không tạo public bucket policy hoặc bật static website hosting để mở website. Trước khi hoàn thành OAC và bucket policy, CloudFront chưa thể đọc nội dung từ bucket này.

![Kiểm tra quyền của bucket](/images/5-Workshop/5.9-S3-Frontend/5.9.2-Block-Public-Access/5.9.2-step-2.png)
