---
title: "Báo cáo công việc Tuần 10"
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

- Tiếp tục Project cuối khoá.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc             | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------------------- | ------------ | --------------- | -------------- |
| 1   | - Làm Project cuối kì <br> - **Final project:** Setup GitHub OIDC provider và role deploy; viết workflow GitHub Actions cho backend (ECR → ECS) và frontend (S3 → CloudFront). | 16/11/2026   | 16/11/2026      |                |
| 2   | - Làm Project cuối kì <br> - **Final project:** Tạo S3 bucket riêng tư cho frontend và CloudFront distribution dùng Origin Access Control. | 17/11/2026   | 17/11/2026      |                |
| 3   | - Làm Project cuối kì <br> - **Final project:** Setup Route 53 hosted zone cho bite2business.cloud và chứng chỉ ACM (us-east-1 cho CloudFront, Singapore cho ALB); bật HTTPS. | 18/11/2026   | 18/11/2026      |                |
| 4   | - Làm Project cuối kì <br> - **Final project:** Bật Amazon Bedrock (Nova Pro qua inference profile APAC), tạo Bedrock Guardrail kiểm tra câu người dùng và cấp quyền IAM. | 19/11/2026   | 19/11/2026      |                |
| 5   | - Làm Project cuối kì <br> - **Final project:** Setup AWS WAF: giới hạn tốc độ theo IP cho API, AI, đăng nhập và OTP trên ALB, cùng các bộ managed rule của AWS trên CloudFront. | 20/11/2026   | 20/11/2026      |                |
| 6   | - Làm Project cuối kì <br> - **Final project:** Đặt thời gian lưu CloudWatch Logs, tạo alarm cho lỗi 5xx của ALB, CPU và bộ nhớ, gửi email cho nhóm qua SNS. | 21/11/2026 | 21/11/2026 | |

### Kết quả đạt được tuần 10:

- GitHub Actions tự động build và triển khai backend (ECR → ECS) và frontend (S3 → CloudFront) qua OIDC, không dùng access key.
- Website chạy trên tên miền `bite2business.cloud` với HTTPS; frontend phục vụ từ S3 riêng tư qua CloudFront.
- Tính năng AI gọi được Bedrock Nova Pro, câu người dùng được Guardrail kiểm tra trước.
- Hệ thống có WAF giới hạn tốc độ, CloudWatch alarm và email cảnh báo qua SNS.
- **Tiến độ final project: khoảng 70%**: hoàn thành CI/CD, CloudFront, DNS, HTTPS, Bedrock, WAF và giám sát cơ bản.
