---
title: "Kiểm thử SePay Live mode"
weight: 3
chapter: false
pre: " <b> 5.15.3. </b> "
---

## 1. Kiểm tra cấu hình Live

1. Đăng nhập SePay, chọn **Live mode**.
2. Kiểm tra tài khoản ngân hàng nhận tiền và webhook Live đang bật, trỏ tới endpoint HTTPS của backend tương ứng: `https://<api-domain>/api/payments/sepay/webhook`.

## 2. Thanh toán đơn hàng

1. Trên website, tạo một đơn hàng và chọn phương thức chuyển khoản SePay.
2. Kiểm tra số tiền, tài khoản nhận và nội dung chuyển khoản hiển thị trên trang thanh toán.
3. Dùng ứng dụng ngân hàng quét mã QR hoặc nhập thông tin chuyển khoản; xác nhận chính xác số tiền và nội dung theo đơn hàng, rồi thực hiện chuyển khoản.

![Trang thanh toán với mã QR SePay](/images/5-Workshop/5.15-Testing-And-Validation/5.15.3-SePay-Sandbox-Payment/5.15.3-step-1.png)

## 3. Kiểm tra kết quả

1. Trong SePay Live, mở **Giao dịch** để kiểm tra giao dịch tiền vào.

![Giao dịch tiền vào trên SePay](/images/5-Workshop/5.15-Testing-And-Validation/5.15.3-SePay-Sandbox-Payment/5.15.3-step-3.png)

2. Mở **Webhook Logs** hoặc lịch sử webhook để kiểm tra lần gửi và phản hồi của backend.
3. Quay lại đơn hàng, kiểm tra trạng thái thanh toán; đối chiếu log backend, EventBridge/SQS và email xác nhận.

Live mode sử dụng giao dịch ngân hàng thật và tiền thật.

![Đơn hàng chuyển sang Đã thanh toán](/images/5-Workshop/5.15-Testing-And-Validation/5.15.3-SePay-Sandbox-Payment/5.15.3-step-2.png)
