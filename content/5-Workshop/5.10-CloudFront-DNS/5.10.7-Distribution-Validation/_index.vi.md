---
title: "Kiểm tra distribution"
weight: 7
chapter: false
pre: " <b> 5.10.7. </b> "
---

## Kiểm tra

1. Trong **CloudFront → Distributions**, chờ distribution hoàn tất triển khai.
2. Mở frontend domain bằng HTTPS và kiểm tra trang chủ tải thành công.
3. Truy cập trực tiếp một đường dẫn frontend, ví dụ `/login`, rồi tải lại trang để kiểm tra SPA function.
4. Kiểm tra `https://<frontend-domain>/api/health` trả về phản hồi từ backend.
5. Mở **Developer Tools → Network**, kiểm tra các request frontend và API cùng kết quả phản hồi.
6. Sau khi upload bản build frontend mới ở 5.9, tạo invalidation `/*` trong **CloudFront → Invalidations** để cập nhật nội dung cache.

{{% notice info %}}
**Kết quả mong đợi (minh họa)**

```text
PS> curl.exe -sI https://bite2business.cloud/login
HTTP/1.1 200 OK
Content-Type: text/html
X-Cache: Hit from cloudfront

PS> curl.exe -s https://bite2business.cloud/api/health
{"status":"UP","service":"Bite to Business API"}
```
{{% /notice %}}
