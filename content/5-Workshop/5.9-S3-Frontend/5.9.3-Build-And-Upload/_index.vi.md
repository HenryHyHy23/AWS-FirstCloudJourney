---
title: "Build và tải frontend"
weight: 3
chapter: false
pre: " <b> 5.9.3. </b> "
---

## Luồng triển khai

Sử dụng GitHub Actions: cài Node.js **24**, chạy `npm ci` và `npm run build`, sau đó `aws s3 sync` thư mục `dist/` lên bucket frontend và tạo CloudFront invalidation. Workflow chạy khi push nhánh `feat/prod` hoặc được kích hoạt thủ công.

Frontend cần các biến khi build:

| Biến                       | Giá trị workshop                                                                                     |
| -------------------------- | ---------------------------------------------------------------------------------------------------- |
| `VITE_API_BASE_URL`        | URL HTTPS frontend workshop có CloudFront route `/api/*` đến backend.                                |
| `VITE_VIETMAP_TILEMAP_KEY` | Tilemap key của môi trường workshop, cấu hình GitHub Actions secret và giới hạn domain trên Vietmap. |

Biến `VITE_*` được đưa vào frontend khi build; tilemap key có thể nhìn thấy trên trình duyệt. Không đưa secret của backend vào các biến này.

## Cấu hình CI/CD

Ở phần **5.14**, cấu hình GitHub OIDC/role và cập nhật workflow cho tài khoản workshop: AWS role ARN, bucket S3, CloudFront distribution ID, URL frontend và GitHub secret Vietmap.

Lần đầu, bucket có thể để trống cho đến khi tạo CloudFront ở 5.10 và cấu hình CI/CD. Sau khi pipeline chạy thành công, mở bucket frontend → **Objects** để kiểm tra `index.html` và thư mục assets; sau đó kiểm tra website qua CloudFront.

Nếu muốn tạo nội dung S3 trước khi có CloudFront, chạy riêng bước build/upload với cấu hình workshop; bước invalidation chỉ thực hiện sau khi distribution đã được tạo.

{{% notice info %}}
**Kết quả mong đợi (minh họa)**

```text
GitHub Actions → Deploy frontend → Upload to S3

upload: dist/index.html to s3://btb-frontend-357646930356/index.html
upload: dist/assets/index-<hash>.js to s3://btb-frontend-357646930356/assets/index-<hash>.js
upload: dist/assets/index-<hash>.css to s3://btb-frontend-357646930356/assets/index-<hash>.css
upload: dist/images/... to s3://btb-frontend-357646930356/images/...
```
{{% /notice %}}
