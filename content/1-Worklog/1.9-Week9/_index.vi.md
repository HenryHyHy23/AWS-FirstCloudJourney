---
title: "Báo cáo công việc Tuần 9"
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

- Tiếp tục Project cuối khoá.
- Ôn thi Coursera và tìm hiểu các mô hình triển khai container trên AWS.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc             | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------------------- | ------------ | --------------- | -------------- |
| 1 | **Amazon Lightsail Containers** <br> - Tìm hiểu cách triển khai image NGINX công khai, sau đó build và push image riêng từ CloudShell. Kiểm tra phiên bản mới qua endpoint HTTPS. <br> - **Coursera:** Ôn tập chuẩn bị thi. <br> - **Final project:** Tạo repository ECR, viết Dockerfile cho backend, build và push image đầu tiên. | 09/11/2026 | 09/11/2026 | [Module 5 - 1: Amazon Lightsail Containers](https://000046.awsfcaj.com/) |
| 2 | **Làm quen với Amazon EKS** <br> - Phân biệt control plane và worker node. Tìm hiểu cách tạo cluster bằng `eksctl`, kiểm tra Deployment và Service bằng `kubectl`, và vai trò của readiness probe, liveness probe. <br> - **Coursera:** Ôn tập chuẩn bị thi. <br> - **Final project:** Lưu chuỗi kết nối DB và các key tích hợp vào Secrets Manager; tạo task execution role và task role theo nguyên tắc quyền tối thiểu. | 10/11/2026 | 10/11/2026 | [Module 5 - 2: Getting Started with Amazon EKS](https://000126.awsfcaj.com/) |
| 3 | **CI/CD với AWS CodePipeline** <br> - Tìm hiểu các bước lấy mã nguồn, build, kiểm thử và triển khai. Theo dõi artifact giữa các bước và dùng lịch sử chạy, log build để xác định bước bị lỗi. <br> - **Coursera:** Ôn tập chuẩn bị thi. | 11/11/2026 | 11/11/2026 | [Module 5 - 3: CI/CD with CodePipeline](https://000152.awsfcaj.com/) |
| 4 | **Đóng gói ứng dụng monolith Mythical Mysfits** <br> - Tìm hiểu cách Dockerfile đóng gói ứng dụng cùng các thư viện phụ thuộc. Build và kiểm tra image ở máy cục bộ trước khi push lên Amazon ECR. <br> - **Coursera:** Ôn tập chuẩn bị thi. <br> - **Final project:** Tạo ECS cluster, task definition và Fargate service cho backend Spring Boot; kiểm tra CloudWatch Logs khi task chạy lần đầu. | 12/11/2026 | 12/11/2026 | [Module 5 - 4: Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/) |
| 5 | **Triển khai microservice với ECS và Fargate** <br> - Tìm hiểu task definition, ECS service và ALB target group. Xem cách tách một tính năng thành container riêng và kiểm tra health check, định tuyến sau khi cập nhật service. <br> - **Coursera:** Ôn tập chuẩn bị thi. <br> - **Final project:** Tạo Application Load Balancer và target group với health check /api/health; gắn Fargate service phía sau ALB. | 13/11/2026 | 13/11/2026 | [Module 5 - 4: Monolith to Microservices with Docker and AWS Fargate (continued)](https://000067.awsfcaj.com/) |
| 6 | **CI/CD trên Amazon EKS với CodePipeline và GitHub** <br> - Tìm hiểu cách thay đổi trên GitHub kích hoạt pipeline và cách CodeBuild kết nối với EKS để triển khai. Phân biệt service role của AWS với Kubernetes RBAC và kiểm tra quá trình rollout. <br> - **Coursera:** Ôn tập chuẩn bị thi. | 14/11/2026 | 14/11/2026 | [Module 5 - 5: CI/CD on EKS with CodePipeline and GitHub](https://000062.awsfcaj.com/) |

### Kết quả đạt được tuần 9:

- Nắm các cách triển khai container trên Lightsail, ECS/Fargate và EKS, cùng các bước CI/CD với CodePipeline.
- Ôn tập xong phần lý thuyết container và CI/CD để chuẩn bị thi Coursera.
- Backend được đóng gói Docker, đẩy lên ECR và chạy được trên ECS Fargate sau ALB, health check `/api/health` trả về kết quả.
- **Tiến độ final project: khoảng 40%**: hoàn thành ECR, Secrets Manager, IAM role cho task, ECS cluster/service và ALB.
