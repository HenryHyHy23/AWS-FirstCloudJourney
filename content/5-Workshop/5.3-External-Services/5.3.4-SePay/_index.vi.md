---
title: "SePay"
weight: 4
chapter: false
pre: " <b> 5.3.4. </b> "
---

## Mục tiêu

Chuẩn bị SePay để ứng dụng tạo thanh toán chuyển khoản và nhận webhook thông báo giao dịch từ ngân hàng.

## 1. Đăng nhập và chọn môi trường

1. Truy cập [my.sepay.vn](https://my.sepay.vn/) và đăng nhập tài khoản công ty có quyền cấu hình SePay.
2. Kiểm tra môi trường đang sử dụng. Workshop mô tả cấu hình **Live**; giao dịch Live có thể sử dụng tiền thật. Nếu muốn thử trước, bật **Test mode** trên sidebar và tạo tài nguyên thử riêng.

![Trang tổng quan SePay](/images/5-Workshop/5.3-External-Services/5.3.4-SePay/5.3.4-step-1.png)

## 2. Chuẩn bị tài khoản nhận thanh toán

1. Trên SePay, mở phần **Tài khoản ngân hàng** và cấu hình tài khoản nhận giao dịch của môi trường đang dùng.
2. Nếu luồng thanh toán sử dụng tài khoản ảo (VA), cấu hình VA tương ứng và kiểm tra thông tin tài khoản trong SePay.
3. Ghi lại thông tin cần cho backend: tài khoản ngân hàng và tài khoản ảo. Sử dụng thông tin của môi trường workshop.

![Tài khoản nhận giao dịch](/images/5-Workshop/5.3-External-Services/5.3.4-SePay/5.3.4-step-2.png)

## 3. Cấu hình webhook

1. Mở **Tích hợp Webhook → Thêm webhook** trong môi trường đã chọn.
2. Chọn gửi đến URL của ứng dụng. Sau khi backend và domain API đã sẵn sàng, nhập endpoint:

   ```text
   https://<api-domain-workshop>/api/payments/sepay/webhook
   ```

3. Chọn tài khoản và bộ lọc giao dịch phù hợp với tài khoản nhận thanh toán, mã thanh toán và VA đang sử dụng.
4. Tại phần xác thực, chọn **HMAC-SHA256** và tạo Secret Key. Lưu key an toàn để cấu hình cùng giá trị cho backend.
5. Lưu webhook và kiểm tra trạng thái. Thực hiện bước gửi thử sau khi backend đã được triển khai và cấu hình xong.

Backend xác minh `X-SePay-Timestamp` và `X-SePay-Signature` bằng HMAC-SHA256; key trong SePay phải khớp `SEPAY_WEBHOOK_SECRET` của backend.

![Cấu hình webhook SePay](/images/5-Workshop/5.3-External-Services/5.3.4-SePay/5.3.4-step-3.png)

## 4. Chuẩn bị cấu hình backend

Các biến sau sẽ được cấu hình trong phần AWS Secrets Manager và ECS:

| Biến                    | Nội dung                                                             |
| ----------------------- | -------------------------------------------------------------------- |
| `SEPAY_BANK_ACCOUNT`    | Tài khoản ngân hàng dùng để nhận và đối chiếu giao dịch.             |
| `SEPAY_VIRTUAL_ACCOUNT` | Tài khoản ảo hiển thị trong thông tin thanh toán.                    |
| `SEPAY_WEBHOOK_SECRET`  | Secret Key đã cấu hình trong webhook HMAC-SHA256.                    |
| `SEPAY_API_TOKEN`       | Token User API dùng cho tác vụ đối soát; để trống khi không sử dụng. |
