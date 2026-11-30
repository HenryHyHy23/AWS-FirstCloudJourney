---
title: "Báo cáo công việc Tuần 11"
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

- Ôn tập để chuẩn bị thi Coursera.
- Tiếp tục hoàn thiện final project.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc                                              | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | ------------------------------------------------------ | ------------ | --------------- | -------------- |
| 1 | - Ôn thi Coursera. | 23/11/2026 | 23/11/2026 | |
| 2 | - Ôn thi Coursera. <br> - **Final project:** Tối ưu chi phí: bỏ NAT Gateway, chạy task ở public subnet, giảm task xuống 0,5 vCPU / 2 GB và thêm ECS auto scaling theo CPU (1–3 task). | 24/11/2026 | 24/11/2026 | |
| 3 | - Ôn thi Coursera. <br> - **Final project:** Xác minh domain trên Amazon SES (DKIM, SPF, DMARC), xin production access, rồi tạo SQS kèm dead-letter queue và Lambda gửi thông báo. | 25/11/2026 | 25/11/2026 | |
| 4 | - Ôn thi Coursera. <br> - **Final project:** Setup CloudWatch RUM với Cognito identity pool, và lưu access log của ALB trên S3 để truy vấn bằng Amazon Athena. | 26/11/2026 | 26/11/2026 | |
| 5 | - Ôn thi Coursera. <br> - **Final project:** Đưa /api/* qua CloudFront tới ALB thành một cửa vào duy nhất; khóa ALB bằng header bí mật do WAF kiểm tra. | 27/11/2026 | 27/11/2026 | |
| 6 | - Ôn thi Coursera. <br> - **Final project:** Setup EventBridge bus và rule chuyển sự kiện đơn hàng, thanh toán, kiện hàng sang SQS; chuyển webhook SePay sang domain production. | 28/11/2026 | 28/11/2026 | |

### Kết quả đạt được tuần 11:

- Ôn tập đủ nội dung để chuẩn bị thi Coursera.
- Giảm chi phí hạ tầng: bỏ NAT Gateway (khoảng 43 USD/tháng), task 0,5 vCPU / 2 GB, auto scaling 1–3 task theo CPU.
- Email gửi từ `no-reply@bite2business.cloud` qua Amazon SES (đã có production access); luồng EventBridge → SQS → Lambda → SES gửi thông báo đơn hàng, thanh toán và kiện hàng.
- CloudFront trở thành cửa vào duy nhất cho cả web và API; ALB chỉ nhận request từ CloudFront (trừ webhook SePay).
- Theo dõi được hiệu năng phía trình duyệt bằng CloudWatch RUM và truy vấn log ALB bằng Athena.
- **Tiến độ final project: khoảng 95%**: hệ thống chạy đầy đủ trên production, còn rà soát và viết tài liệu.
