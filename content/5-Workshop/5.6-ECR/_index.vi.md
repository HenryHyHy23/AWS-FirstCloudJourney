---
title: "Amazon ECR"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## Mục tiêu

Tạo repository Amazon ECR, build image backend từ mã nguồn và đẩy image lên registry để ECS Fargate sử dụng.

## Nội dung

1. [5.6.1 Tạo repository](./5.6.1-create-repository/)
2. [5.6.2 Build image backend](./5.6.2-build-backend-image/)
3. [5.6.3 Đẩy image lên ECR](./5.6.3-push-image/)

Dự án sử dụng repository `generate-ui-be` tại `ap-southeast-1`. GitHub Actions tự động build và push image với tag là commit SHA, nên dự án không cần thực hiện các lệnh thủ công ở 5.6.2 và 5.6.3 trong quy trình triển khai thông thường. Các lệnh được giữ lại để minh họa; CI/CD được cấu hình tại phần 5.14.

Để tạo task ECS lần đầu trước khi cấu hình CI/CD, build và push image tag `workshop` theo các lệnh ở 5.6.2 và 5.6.3.
