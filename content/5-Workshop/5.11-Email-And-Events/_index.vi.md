---
title: "Email và sự kiện"
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
---

## Mục tiêu

Cấu hình Amazon SES gửi email và luồng sự kiện từ backend qua EventBridge, SQS đến Lambda.

## Nội dung

1. [5.11.1 Amazon SES](./5.11.1-ses/)

2. [5.11.2 Amazon SQS](./5.11.2-sqs/)

3. [5.11.3 Amazon EventBridge](./5.11.3-eventbridge/)

4. [5.11.4 AWS Lambda](./5.11.4-lambda/)

Luồng: ECS → EventBridge → SQS → Lambda → Supabase và SES. Backend cũng gửi trực tiếp các email như OTP, kết quả duyệt đăng ký, đặt lại mật khẩu qua SES SMTP. Chọn region `ap-southeast-1` cho các bước.
