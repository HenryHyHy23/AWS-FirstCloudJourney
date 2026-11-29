---
title: "Tạo customer notifier"
weight: 2
chapter: false
pre: " <b> 5.11.4.2. </b> "
---

## 1. Tạo function

1. Mở **Lambda → Functions → Create function → Author from scratch**.

2. Đặt tên `btb-customer-notifier`, chọn runtime **Node.js 22.x**, kiến trúc **arm64** (rẻ hơn x86_64 khoảng 20%) và existing role `btb-customer-notifier-role`. Tạo function.

3. Trong **Code → Upload from → .zip file**, chọn file `aws-lambda/btb-customer-notifier.zip` trong bộ mã nguồn dự án, rồi **Save**.

4. Trong **Runtime settings**, đặt handler `index.handler`; trong **General configuration**, đặt memory `256 MB`, timeout `30 seconds`.

## 2. Cấu hình biến

Function trên production **không đặt biến môi trường nào**: code đã có giá trị mặc định `DB_SECRET_ID=btb-backend`, `FROM_EMAIL=Bite to Business <no-reply@bite2business.cloud>`, `APP_BASE_URL=https://bite2business.cloud`, `DB_PORT=6543` (transaction pooler của Supabase) và `SUPPORT_EMAIL` cho link hỗ trợ trong email.

Chỉ khi tên tài nguyên của bạn khác, mở **Configuration → Environment variables → Edit**, thêm biến cần ghi đè rồi chọn **Save**. Function dùng thông tin database từ secret và gọi SES để gửi email.

![Cấu hình customer notifier](/images/5-Workshop/5.11-Email-And-Events/5.11.4-Lambda/5.11.4.2-Customer-Notifier/5.11.4.2.png)
