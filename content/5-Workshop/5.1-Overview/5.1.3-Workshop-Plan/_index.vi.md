---
title: "Kế hoạch thực hiện workshop"
weight: 3
chapter: false
pre: " <b> 5.1.3. </b> "
---

## Mục tiêu

Dựng môi trường Bite to Business trên AWS. Trong mỗi phần, bạn sẽ cấu hình dịch vụ, kiểm tra kết quả và chụp ảnh các bước trên Console để bổ sung vào tài liệu workshop.

## Thứ tự thực hiện

| Phần          | Nội dung                                         | Kết quả cần đạt                                                                |
| ------------- | ------------------------------------------------ | ------------------------------------------------------------------------------ |
| **5.2–5.3**   | Chuẩn bị tài khoản, công cụ và dịch vụ bên ngoài | Có quyền truy cập AWS, mã nguồn và thông tin kết nối cho môi trường thực hành. |
| **5.4–5.5**   | VPC, IAM và Secrets Manager                      | Có cấu hình mạng, quyền và nơi lưu thông tin kết nối.                          |
| **5.6–5.8**   | ECR, ALB và ECS Fargate                          | Backend được đóng gói, triển khai và có thể kiểm tra health check.             |
| **5.9–5.10**  | S3, CloudFront và DNS                            | Frontend được phân phối qua HTTPS; yêu cầu API được chuyển đến backend.        |
| **5.11–5.12** | Email, sự kiện và Bedrock                        | Các thành phần thông báo, email và AI được cấu hình và kết nối.                |
| **5.13–5.14** | Giám sát, bảo mật và CI/CD                       | Có cấu hình theo dõi, bảo vệ và triển khai ứng dụng.                           |
| **5.15** | Kiểm thử và đánh giá | Kiểm tra các luồng ứng dụng, logs và metrics. |
| **5.16** | Dọn dẹp tài nguyên | Xóa tài nguyên thực hành sau khi hoàn tất. |

Một số tài nguyên phụ thuộc lẫn nhau.

## Chuẩn bị nội dung và ảnh

1. Thực hiện lần lượt các bước trong từng mục trên AWS Console.
2. Chụp màn hình cấu hình và kết quả ở những bước cần minh họa.
3. Kiểm tra ảnh và nội dung hướng dẫn sau khi hoàn thành mỗi phần.
