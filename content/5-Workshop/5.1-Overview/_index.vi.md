---
title: "Giới thiệu"
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Giới thiệu dự án

**Bite to Business** là ứng dụng thương mại điện tử B2B dành cho ngành thực phẩm. Khách hàng có thể tìm kiếm sản phẩm, đánh giá sản phẩm, tạo đơn hàng, chia hàng thành nhiều gói giao, thanh toán, theo dõi đơn hàng và yêu cầu thêm sản phẩm mới mà website chưa có. Hệ thống gồm đội ngũ nhân viên chia thành 4 roles, gồm admin và 3 staff (E-commerce Staff, Delivery Staff, Logistics/Inventory Staff).

Workshop này dựng một môi trường thực hành dựa trên kiến trúc AWS của dự án theo step by step và có hình ảnh các bước.

## Kiến trúc tổng quan

![Sơ đồ kiến trúc Bite to Business](/images/2-Proposal/B2B-AWS-Architecture.webp)

Các thành phần và luồng chính:

1. **Truy cập website:** Route 53 định tuyến domain đến CloudFront. CloudFront phân phối frontend từ S3 private qua Origin Access Control (OAC).
2. **Xử lý API:** CloudFront chuyển yêu cầu `/api/*` đến Application Load Balancer, sau đó đến backend Spring Boot chạy trên ECS Fargate. Amazon ECR lưu container image của backend.
3. **Dữ liệu và xác thực:** Backend kết nối Supabase PostgreSQL và Supabase Auth. Cấu hình nhạy cảm được quản lý bằng AWS Secrets Manager,KWS và IAM role.
4. **AI:** Backend sử dụng Amazon Bedrock và Guardrails cho các chức năng trợ lý và giao diện AI.
5. **Sự kiện và thông báo:** EventBridge, SQS và Lambda xử lý các sự kiện; Amazon SES gửi email theo các luồng được cấu hình.
6. **Giám sát và bảo mật:** CloudWatch Logs, metrics, alarms và RUM hỗ trợ theo dõi hệ thống; ALB access logs có thể được truy vấn bằng Athena. AWS WAF bảo vệ các điểm truy cập đã cấu hình.
7. **Tích hợp ngoài:** Cloudinary quản lý hình ảnh, Vietmap cung cấp bản đồ và SePay hỗ trợ thanh toán. Workshop sử dụng môi trường Live khi kiểm tra thanh toán (có thể thanh toán bằng tiền thật).

## Các bước thực hiện

- Chuẩn bị tài khoản AWS, mã nguồn và các dịch vụ bên ngoài.
- Tạo mạng VPC, IAM role, secrets, ECR, ALB và ECS Fargate.
- Triển khai frontend lên S3, cấu hình CloudFront, DNS và HTTPS.
- Cấu hình email, sự kiện, AI, giám sát, bảo mật và CI/CD.
- Kiểm tra luồng ứng dụng và dọn tài nguyên thực hành.

Các tài nguyên và thông số được cấu hình theo từng bước trong workshop.
