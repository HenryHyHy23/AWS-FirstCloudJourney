---
title: "Kiến trúc dự án"
weight: 1
chapter: false
pre: " <b> 5.1.1. </b> "
---

## Sơ đồ kiến trúc

Sơ đồ dưới đây mô tả các thành phần chính của hệ thống Bite to Business và kết nối giữa ứng dụng, AWS và các dịch vụ bên ngoài.

![Kiến trúc AWS của Bite to Business](/images/2-Proposal/B2B-AWS-Architecture.webp)

## Các lớp trong kiến trúc

### 1. Truy cập và phân phối frontend

Domain của dự án được đăng ký tại **Mắt Bão**; cấu hình nameserver tại Mắt Bão và hosted zone trên **Amazon Route 53** kết nối domain với hạ tầng AWS. Người dùng truy cập domain và kết nối HTTPS đến **Amazon CloudFront**. CloudFront phân phối frontend React từ bucket **Amazon S3** private thông qua Origin Access Control (OAC). CloudFront Function xử lý đường dẫn ứng dụng để người dùng có thể mở trực tiếp các trang frontend.

### 2. Backend và mạng

Yêu cầu `/api/*` đi qua CloudFront đến **Application Load Balancer (ALB)**, sau đó được chuyển đến backend Spring Boot chạy trên **Amazon ECS Fargate**. Backend được đóng gói thành container image và lưu trên **Amazon ECR**.

Hệ thống sử dụng **Amazon VPC**, subnet, route và security group để cấu hình kết nối. ECS service sử dụng auto scaling để điều chỉnh số task theo tải.

### 3. Dữ liệu và các dịch vụ bên ngoài

**Supabase PostgreSQL** lưu dữ liệu nghiệp vụ; **Supabase Auth** cung cấp xác thực tài khoản. Backend kết nối **Cloudinary** để quản lý hình ảnh, **Vietmap** cho bản đồ và địa chỉ, và **SePay** cho thanh toán. AWS Secrets Manager lưu thông tin cấu hình nhạy cảm cho các kết nối này, được mã hóa bằng AWS KMS.

### 4. AI và thông báo

Backend kết nối **Amazon Bedrock** và Guardrails để xử lý các chức năng AI. Trong luồng thông báo theo sự kiện, EventBridge chuyển sự kiện đến SQS; Lambda xử lý các thông báo và Amazon SES gửi email. Backend cũng gửi trực tiếp các email như mã OTP, kết quả duyệt đăng ký, đặt lại mật khẩu qua SMTP của Amazon SES.

### 5. Giám sát và triển khai

**Amazon CloudWatch** thu thập log, metrics và cảnh báo; CloudWatch RUM ghi nhận hiệu năng và lỗi phía trình duyệt. Alarm gửi thông báo cho team qua **Amazon SNS**. ALB access logs được lưu trên S3 và truy vấn bằng **Amazon Athena**. **AWS WAF** được cấu hình cho các điểm truy cập của hệ thống.

Mã nguồn được triển khai qua GitHub Actions: backend được build và đưa lên ECR trước khi cập nhật ECS; frontend được build, tải lên S3 và cập nhật cache CloudFront.
