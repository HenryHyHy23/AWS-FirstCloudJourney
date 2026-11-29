---
title: "AWS WAF cho CloudFront"
weight: 6
chapter: false
pre: " <b> 5.13.6. </b> "
---

Web ACL của CloudFront được tạo từ phần bảo vệ của distribution nên AWS tự đặt tên (`CreatedByCloudFront-eb99ca4f` trên account production). Web ACL này thấy IP thật của khách nên mọi rule giới hạn tốc độ theo IP đặt ở đây. Hệ thống cố ý không chặn theo quốc gia hay VPN vì website phục vụ cả khách nước ngoài.

## 1. Bật bảo vệ

1. Mở **CloudFront → Distributions → `E25S0WFMJSV8J` → Security**, chọn **Enable/Disable protections** và bật AWS WAF. Giữ **Protection against Layer 7 DDoS attacks**; không bật **Rate limiting** hay **SQL protections** dạng đơn giản trên màn hình này.

2. Chọn **View details of your configuration** để mở Web ACL trong AWS WAF (phạm vi **Global (CloudFront)**). Sau đó không bật/tắt **Use monitor mode** trên màn hình CloudFront nữa, vì tùy chọn này ghi đè mọi rule group cùng lúc.

## 2. Thêm rate-based rule

Trong **Rules → Add rules → Add my own rules and rule groups**, tạo 5 **Rate-based rule**. Mỗi rule: evaluation window **5 minutes**, aggregation **Source IP address**, scope **Only consider requests that match the criteria in a rule statement**, inspect **URI path**, text transformation **None**, action **Block** với custom response code **429**.

| Priority | Tên | Giới hạn | Điều kiện |
| --- | --- | --- | --- |
| 0 | `btb-login-rate-limit-per-ip` | `30` | Exactly matches `/api/auth/login` |
| 1 | `btb-verify-otp-rate-limit-per-ip` | `10` | Exactly matches `/api/auth/verify-otp` |
| 2 | `btb-resend-otp-rate-limit-per-ip` | `10` | AND: starts with `/api/admin/registration-requests/` và ends with `/resend-otp` |
| 3 | `btb-ai-rate-limit-per-ip` | `30` | Exactly matches `/api/ai/agent` |
| 4 | `btb-api-rate-limit-per-ip` | `2000` | Starts with `/api/` |

Tạo và lưu từng rule một, nhập priority cụ thể, để tránh lỗi "Rule names and priorities must be present and unique".

![Chọn Rate-based rule và nhập rate limit](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-add-rule-1.png)

![Evaluation window, Source IP và phạm vi áp dụng](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-add-rule-2.png)

![Action Block với response code 429](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-add-rule-3.png)

![Đặt tên rule và priority](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-add-rule-4.png)

## 3. Managed rule group

| Priority | Rule group | Action |
| --- | --- | --- |
| 5 | `AWS-AWSManagedRulesAntiDDoSRuleSet` | Count (challenge đã miễn cho `/api/` và file tĩnh) |
| 6 | `AWS-AWSManagedRulesAmazonIpReputationList` | Block (override **None**) |
| 7 | `AWS-AWSManagedRulesCommonRuleSet` | Count cho tới khi sampled requests xác nhận không chặn nhầm, ví dụ `SizeRestrictions_BODY` với body API lớn |
| 8 | `AWS-AWSManagedRulesKnownBadInputsRuleSet` | Block (override **None**) |

Để chuyển một rule group từ Count sang Block, sửa JSON của rule, đổi `"OverrideAction": { "Count": {} }` thành `"OverrideAction": { "None": {} }`.

![AntiDDoS: Count, exempt /api/ và file tĩnh](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-code-3.png)

![JSON của AmazonIpReputationList với OverrideAction None](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-code-1.png)

![JSON của CommonRuleSet đang ở Count](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-code-4.png)

![JSON của KnownBadInputsRuleSet với OverrideAction None](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.6-WAF-CloudFront/5.13.6-code-2.png)

## 4. Kiểm tra

Mở **Traffic overview / Sampled requests**, sau đó thử website, đăng nhập, tìm kiếm AI và API. Request vượt giới hạn phải trả HTTP `429`.
