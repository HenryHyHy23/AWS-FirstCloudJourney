---
title: "CloudWatch RUM và identity pool"
weight: 3
chapter: false
pre: " <b> 5.13.3. </b> "
---

## 1. Tạo app monitor

1. Mở **CloudWatch → Application monitoring → RUM → Create application monitor**.

2. Nhập tên `btb-frontend-performance`, application domain `bite2business.cloud`.

3. Chọn telemetry **Performance**, **JavaScript errors**, **HTTP**, sample rate `100%`; tạo Cognito identity pool cho unauthenticated users theo wizard.

4. Tạo app monitor và ghi lại **Application monitor ID**, **Identity pool ID**, region `ap-southeast-1`.

## 2. Tích hợp frontend

1. Mở `src code FE và tạo file rum.ts`.

2. Thay app monitor ID và `identityPoolId` bằng giá trị ở bước 1; cập nhật `urlsToInclude` cho `https://bite2business.cloud/api/`.

3. Build và triển khai frontend theo 5.14, mở website và thực hiện vài request.

4. Quay lại **CloudWatch → RUM → btb-frontend-performance** kiểm tra page views, JavaScript errors và HTTP events.

![Ảnh cấu hình](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.3-RUM-And-Identity-Pool/5.13.3.png)
