---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Triển khai Bite to Business trên AWS

Workshop hướng dẫn triển khai môi trường thực hành cho **Bite to Business**, một ứng dụng thương mại điện tử B2B về thực phẩm. Hệ thống gồm frontend React, backend Spring Boot chạy trên AWS và các dịch vụ bên ngoài cho cơ sở dữ liệu, hình ảnh, bản đồ và thanh toán.

Tạo tài nguyên trên AWS, cấu hình từng dịch vụ bằng AWS Management Console và chụp ảnh các bước thực hiện.

{{% notice note %}}
**Lưu ý về ảnh minh họa:** Ảnh chụp trong lab guide được thực hiện trên một tài khoản AWS thực hành khác (`341853290594`), tạo riêng cho hướng dẫn này. Vì vậy một số thông tin trong ảnh như account ID, ARN, tên tài nguyên, tên bucket hay tên budget sẽ khác với giá trị tham chiếu trong phần chữ, vốn theo tài khoản production (`357646930356`). Khi thực hành, hãy dùng giá trị trong tài khoản của bạn.
{{% /notice %}}

## Kiến trúc tổng quan

Người dùng truy cập website qua **Amazon CloudFront**. Frontend được lưu trong bucket **Amazon S3**; các yêu cầu `/api/*` được chuyển đến **Application Load Balancer** và backend chạy trên **Amazon ECS Fargate**. Backend kết nối **Supabase** để quản lý dữ liệu và xác thực.Đồng thời kết nối với các dịch vụ khác để phục vụ các nghiệp vụ của website.

Hệ thống sử dụng **Amazon Bedrock** cho các tính năng AI; **Amazon EventBridge, Amazon SQS, AWS Lambda và Amazon SES** cho các luồng sự kiện và email; **Amazon CloudWatch** để theo dõi hoạt động. Cloudinary, Vietmap và SePay cung cấp chức năng hình ảnh, bản đồ và thanh toán.

Phần **Giới thiệu kiến trúc (5.1)** sẽ trình bày chi tiết các thành phần và luồng dữ liệu.

## Mục tiêu

Sau workshop, bạn có thể:

- Tạo hạ tầng mạng, triển khai frontend và backend trên AWS.
- Kết nối ứng dụng với các dịch vụ ngoài và quản lý thông tin cấu hình bằng AWS Secrets Manager.
- Cấu hình AI, hàng đợi, email, bảo mật, giám sát và quy trình triển khai.
- Kiểm tra các luồng ứng dụng và dọn tài nguyên thực hành sau khi hoàn tất.

## Nội dung workshop

1. **Tổng quan:** Kiến trúc, dịch vụ và luồng dữ liệu.
2. **Chuẩn bị:** Tài khoản AWS, region, ngân sách, mã nguồn và công cụ.
3. **Dịch vụ bên ngoài:** Supabase, Cloudinary, Vietmap, SePay và domain.
4. **Amazon VPC:** Mạng, subnet, route, security group và S3 endpoint.
5. **IAM và Secrets Manager:** Role, quyền truy cập và cấu hình bảo mật.
6. **Amazon ECR:** Đóng gói và lưu image backend.
7. **Application Load Balancer:** Target group, HTTPS và access logs.
8. **Amazon ECS Fargate:** Task, service, networking và auto scaling.
9. **Amazon S3:** Bucket frontend và nội dung website.
10. **CloudFront và DNS:** OAC, HTTPS, định tuyến API và SPA.
11. **Email và sự kiện:** SES, SQS, EventBridge và Lambda.
12. **Amazon Bedrock:** Model, Guardrails và tích hợp AI.
13. **Giám sát và bảo mật:** CloudWatch, RUM, Athena và AWS WAF.
14. **CI/CD:** GitHub Actions triển khai backend và frontend.
15. **Kiểm thử và đánh giá:** Kiểm tra luồng ứng dụng, thanh toán thử, logs và metrics.
16. **Dọn dẹp tài nguyên:** Xóa tài nguyên thực hành sau khi hoàn tất.
17. **Link demo:** Xem video demo hệ thống đã triển khai.
