---
title: "AWS WAF cho ALB"
weight: 7
chapter: false
pre: " <b> 5.13.7. </b> "
---

Khi đứng sau CloudFront, ALB chỉ thấy IP của CloudFront nên không đặt rule giới hạn tốc độ theo IP ở đây. Web ACL của ALB chỉ cho qua request đến từ CloudFront, cùng webhook thanh toán SePay.

## 1. Chuẩn bị header bí mật

1. Tạo chuỗi ngẫu nhiên 40 ký tự trên máy và giữ kín:

```powershell
-join ((48..57) + (65..90) + (97..122) | Get-Random -Count 40 | ForEach-Object {[char]$_})
```

2. Trong **CloudFront → `E25S0WFMJSV8J` → Origins → `btb-backend-alb` → Edit → Add custom header**, đặt tên `X-Origin-Verify` và dán giá trị vừa tạo. Ở bước 2.3 bên dưới phải dùng đúng giá trị này.

## 2. Tạo rule

1. Mở **AWS WAF → Web ACLs**, region `ap-southeast-1`, mở (hoặc tạo) `btb-backend-waf` gắn với ALB `btb-backend-alb`.

2. Tạo **Rate-based rule** `btb-sepay-webhook-rate-limit`: giới hạn `100` request mỗi 5 phút, aggregation **Source IP address**, scope URI path **Exactly matches** `/api/payments/sepay/webhook`, action **Block** với response code **429**.

![Rate-based rule giới hạn 100 request mỗi 5 phút](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.7-WAF-ALB/5.13.7-step-1.png)

![Chỉ áp dụng cho URI path /api/payments/sepay/webhook](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.7-WAF-ALB/5.13.7-step-2.png)

![Tên rule btb-sepay-webhook-rate-limit](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.7-WAF-ALB/5.13.7-step-3.png)

3. Tạo **Custom rule** `btb-allow-only-cloudfront`, **If a request matches all the statements (AND)**:
   - Statement 1, tick **Negate**: inspect **Single header** `x-origin-verify`, **Exactly matches string** = giá trị bí mật, text transformation **None**.
   - Statement 2, tick **Negate**: inspect **URI path**, **Exactly matches string** `/api/payments/sepay/webhook`.
   - Action **Block** (HTTP 403).

4. Sắp xếp rule: `btb-sepay-webhook-rate-limit` trước, `btb-allow-only-cloudfront` sau. Xóa các rule giới hạn theo IP cũ trong Web ACL này (nếu có).

## 3. Gia cố ALB

1. Trong security group của ALB `btb-alb-sg`, chỉ giữ inbound **HTTPS 443**; xóa rule HTTP 80.
2. Xóa listener **HTTP:80** nếu có.
3. Trong **ALB → Attributes**, bật **Drop invalid header fields** và **Deletion protection**.

## 4. Kiểm tra

```powershell
curl.exe -s -o NUL -w "%{http_code}`n" https://api.bite2business.cloud/api/health
curl.exe -s -o NUL -w "%{http_code}`n" https://bite2business.cloud/api/health
```

Gọi thẳng ALB phải trả `403`; gọi qua CloudFront phải trả `200`. Sau đó gửi webhook thử từ SePay để chắc webhook vẫn tới được backend.
