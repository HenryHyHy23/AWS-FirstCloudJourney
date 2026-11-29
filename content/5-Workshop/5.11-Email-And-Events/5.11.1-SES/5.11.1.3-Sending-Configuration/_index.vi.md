---
title: "Cấu hình gửi email"
weight: 3
chapter: false
pre: " <b> 5.11.1.3. </b> "
---

## 1. Kiểm tra quyền gửi

1. Trong **SES → Account dashboard**, kiểm tra trạng thái sandbox. Trong sandbox, địa chỉ nhận phải được xác thực; vào **Verified identities → Create identity → Email address** để xác thực địa chỉ thử nghiệm.

2. Để gửi tới khách hàng chưa xác thực, mở **Account dashboard → Request production access** và hoàn tất yêu cầu.

## 2. Cấu hình backend

1. Mở **ECS → Task definitions → btb-backend → Create new revision**.

2. Đặt `SPRING_MAIL_HOST=email-smtp.ap-southeast-1.amazonaws.com` và `APP_MAIL_FROM=no-reply@bite2business.cloud`. Map `SPRING_MAIL_USERNAME` và `SPRING_MAIL_PASSWORD` từ secret `btb-backend` theo 5.8.3.

3. Lưu revision, cập nhật ECS service sang revision đó. Thử gửi email OTP và kiểm tra hộp thư.

![Cấu hình gửi email](/images/5-Workshop/5.11-Email-And-Events/5.11.1-SES/5.11.1.3-Sending-Configuration/5.11.1.3.png)
