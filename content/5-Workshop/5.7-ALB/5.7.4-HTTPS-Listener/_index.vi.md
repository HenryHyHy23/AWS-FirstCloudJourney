---
title: "HTTPS listener"
weight: 4
chapter: false
pre: " <b> 5.7.4. </b> "
---

## Kiểm tra listener

1. Mở **EC2 → Load Balancers → btb-backend-alb → Listeners and rules**.
2. Kiểm tra listener **HTTPS:443**. Nếu chưa có, chọn **Add listener**, chọn HTTPS và port `443`.
3. Chọn default action **Forward** đến `btb-backend-tg`.
4. Tại phần chứng chỉ, chọn ACM certificate đã cấp cho API workshop ở `ap-southeast-1`.
5. Chọn security policy `ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09`, nếu có trong Console.
6. Lưu và xác nhận listener hiển thị **HTTPS:443 → btb-backend-tg**. WAF được cấu hình riêng ở 5.13.

![HTTPS listener](/images/5-Workshop/5.7-ALB/5.7.4-HTTPS-Listener/5.7.4.png)
