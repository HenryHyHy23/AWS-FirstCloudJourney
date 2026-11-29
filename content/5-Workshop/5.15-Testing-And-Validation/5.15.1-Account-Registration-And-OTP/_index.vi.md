---
title: "Kiểm thử đăng ký và OTP"
weight: 1
chapter: false
pre: " <b> 5.15.1. </b> "
---

1. Mở `https://bite2business.cloud` → **Đăng ký**, nhập thông tin khách hàng thử và gửi hồ sơ.

2. Đăng nhập admin, mở yêu cầu đăng ký và duyệt hồ sơ.

3. Kiểm tra email nhận OTP, mở trang xác minh, nhập email và OTP, sau đó tạo mật khẩu và đăng nhập.

4. Kiểm tra chức năng gửi lại OTP theo thời gian chờ; đối chiếu email và log `/ecs/btb-backend`.

5. Nếu SES còn sandbox, sử dụng địa chỉ nhận đã được xác thực trong SES.

![Ảnh cấu hình](/images/5-Workshop/5.15-Testing-And-Validation/5.15.1-Account-Registration-And-OTP/5.15.1.png)
