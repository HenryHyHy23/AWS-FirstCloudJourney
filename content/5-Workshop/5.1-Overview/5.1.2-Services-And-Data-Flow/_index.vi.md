---
title: "Dịch vụ và luồng dữ liệu"
weight: 2
chapter: false
pre: " <b> 5.1.2. </b> "
---

## Các dịch vụ sử dụng

| Dịch vụ | Vai trò trong hệ thống |
| --- | --- |
| **Mắt Bão và Amazon Route 53** | Đăng ký domain, cấu hình nameserver và quản lý các bản ghi DNS. |
| **Amazon CloudFront và Amazon S3** | Phân phối frontend từ bucket S3 private qua Origin Access Control (OAC); định tuyến các yêu cầu API. |
| **AWS Certificate Manager (ACM)** | Cấp chứng chỉ HTTPS cho CloudFront và Application Load Balancer. |
| **Amazon VPC và Application Load Balancer (ALB)** | Cấu hình mạng, kiểm soát kết nối và chuyển yêu cầu đến backend. |
| **Amazon ECR và ECS Fargate** | Lưu container image và chạy backend Spring Boot. |
| **AWS IAM, Secrets Manager và KMS** | Cấp quyền cho ứng dụng và quản lý các thông tin cấu hình nhạy cảm, được mã hóa bằng KMS. |
| **Amazon Bedrock và Guardrails** | Xử lý các chức năng AI và kiểm tra nội dung đầu vào theo cấu hình. |
| **Amazon EventBridge, SQS, Lambda và SES** | Chuyển sự kiện, xử lý thông báo và gửi email. |
| **Amazon CloudWatch, SNS và AWS WAF** | Theo dõi log, metrics, hiệu năng frontend, gửi email cảnh báo qua SNS và bảo vệ các điểm truy cập. |
| **Amazon Cognito** | Cung cấp Identity Pool để CloudWatch RUM gửi dữ liệu từ trình duyệt. |
| **Amazon Athena và AWS Glue Data Catalog** | Truy vấn ALB access logs trên S3; Data Catalog lưu thông tin bảng phục vụ truy vấn. |
| **Supabase** | Lưu dữ liệu PostgreSQL và cung cấp xác thực người dùng. |
| **Cloudinary, Vietmap và SePay** | Cung cấp dịch vụ hình ảnh, bản đồ và thanh toán. |
| **GitHub Actions** | Tự động build và triển khai frontend, backend. |

## Luồng dữ liệu chính

### 1. Truy cập website và API

1. Người dùng truy cập domain; DNS phân giải đến CloudFront.
2. CloudFront nhận nội dung frontend từ S3 thông qua OAC và trả về trình duyệt. CloudFront Function xử lý đường dẫn các trang frontend.
3. Các yêu cầu `/api/*` đi từ trình duyệt qua CloudFront đến ALB, sau đó đến backend trên ECS Fargate.
4. Backend xử lý nghiệp vụ, truy cập Supabase hoặc dịch vụ ngoài khi cần, rồi trả kết quả về frontend.

### 2. Xác thực người dùng

1. Người dùng gửi thông tin đăng ký hoặc đăng nhập từ frontend đến backend.
2. Backend làm việc với Supabase Auth để xử lý xác thực; thông tin nghiệp vụ được lưu trong Supabase PostgreSQL.
3. Các email gửi trực tiếp như mã OTP, kết quả duyệt đăng ký, đặt lại mật khẩu do backend gửi qua SMTP của Amazon SES.

### 3. Tìm kiếm và AI

1. Frontend gửi yêu cầu của người dùng đến backend.
2. Backend lấy dữ liệu ứng dụng cần thiết và gọi Amazon Bedrock; Guardrails được sử dụng theo cấu hình để kiểm tra đầu vào.
3. Backend xử lý kết quả AI và trả về frontend. Giá, tồn kho và các thao tác nghiệp vụ do hệ thống backend kiểm tra.

### 4. Thanh toán và thông báo

1. Khách hàng tạo đơn và thanh toán theo phương thức được cấu hình; SePay gửi webhook đến backend để đối soát.
2. Khi có sự kiện nghiệp vụ phù hợp, backend ghi sự kiện vào outbox và chuyển đến EventBridge.
3. EventBridge chuyển sự kiện đến SQS; Lambda đọc hàng đợi, xử lý thông báo và gửi email qua SES theo luồng được cấu hình. Dead-letter queue lưu các thông điệp không xử lý thành công theo chính sách hàng đợi.

### 5. Giám sát và triển khai

- Backend và Lambda ghi log vào CloudWatch; CloudWatch metrics, alarms và RUM hỗ trợ theo dõi hệ thống và frontend.
- ALB ghi access logs vào S3; Athena truy vấn dữ liệu dựa trên bảng trong Glue Data Catalog.
- GitHub Actions build backend, đưa image lên ECR và cập nhật ECS; frontend được build, đưa lên S3 và cập nhật cache CloudFront.
