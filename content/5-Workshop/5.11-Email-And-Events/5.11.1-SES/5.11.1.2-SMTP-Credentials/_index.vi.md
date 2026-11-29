---
title: "Tạo SMTP credentials"
weight: 2
chapter: false
pre: " <b> 5.11.1.2. </b> "
---

## Tạo thông tin SMTP

1. Trong SES Singapore, mở **SMTP settings**. Ở khung **IAM SMTP credentials**, chọn **Create IAM credentials**. Không dùng **Mail Manager SMTP** vì dịch vụ này tính thêm phí xử lý Mail Manager.

2. Giữ nguyên tên IAM user được tạo sẵn (dạng `ses-smtp-user.<ngày-giờ>`, ví dụ `ses-smtp-user.20261122-194047` trên production) và chọn **Create user**.

3. Chọn **Download .csv file**; SMTP password chỉ hiện một lần. Chỉ dùng hai cột **SMTP user name** và **SMTP password**; cột **IAM user name** không dùng để đăng nhập SMTP.

4. Mở **Secrets Manager → btb-backend → Retrieve secret value → Edit**, cập nhật hai key `SPRING_MAIL_USERNAME` và `SPRING_MAIL_PASSWORD` bằng thông tin SMTP, rồi lưu.

![Key SMTP trong secret btb-backend (đã làm mờ giá trị)](/images/5-Workshop/5.11-Email-And-Events/5.11.1-SES/5.11.1.2-SMTP-Credentials/5.11.1.2.png)
