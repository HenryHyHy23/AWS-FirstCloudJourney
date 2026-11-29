---
title: "AWS WAF for the ALB"
weight: 7
chapter: false
pre: " <b> 5.13.7. </b> "
---

Behind CloudFront the ALB only sees CloudFront IP addresses, so per-IP rate limits do not belong here. The ALB Web ACL only lets in requests that come from CloudFront, plus the SePay payment webhook.

## 1. Prepare the secret header

1. Generate a 40-character random value on your machine and keep it private:

```powershell
-join ((48..57) + (65..90) + (97..122) | Get-Random -Count 40 | ForEach-Object {[char]$_})
```

2. In **CloudFront → `E25S0WFMJSV8J` → Origins → `btb-backend-alb` → Edit → Add custom header**, set name `X-Origin-Verify` and paste the value. Use exactly the same value in step 2.3 below.

## 2. Create the rules

1. Open **AWS WAF → Web ACLs**, region `ap-southeast-1`, and open (or create) `btb-backend-waf` associated with ALB `btb-backend-alb`.

2. Create **Rate-based rule** `btb-sepay-webhook-rate-limit`: limit `100` requests per 5 minutes, aggregation **Source IP address**, scope URI path **Exactly matches** `/api/payments/sepay/webhook`, action **Block** with response code **429**.

![Rate-based rule limited to 100 requests per 5 minutes](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.7-WAF-ALB/5.13.7-step-1.png)

![Scope limited to URI path /api/payments/sepay/webhook](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.7-WAF-ALB/5.13.7-step-2.png)

![Rule name btb-sepay-webhook-rate-limit](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.7-WAF-ALB/5.13.7-step-3.png)

3. Create **Custom rule** `btb-allow-only-cloudfront`, **If a request matches all the statements (AND)**:
   - Statement 1, **Negate** ticked: inspect **Single header** `x-origin-verify`, **Exactly matches string** = the secret value, text transformation **None**.
   - Statement 2, **Negate** ticked: inspect **URI path**, **Exactly matches string** `/api/payments/sepay/webhook`.
   - Action **Block** (HTTP 403).

4. Order the rules: `btb-sepay-webhook-rate-limit` first, then `btb-allow-only-cloudfront`. Remove any old per-IP rate rules from this Web ACL.

## 3. Harden the ALB

1. In the ALB security group `btb-alb-sg`, keep only inbound **HTTPS 443**; remove any HTTP 80 rule.
2. Delete the **HTTP:80** listener if it exists.
3. In **ALB → Attributes**, enable **Drop invalid header fields** and **Deletion protection**.

## 4. Verify

```powershell
curl.exe -s -o NUL -w "%{http_code}`n" https://api.bite2business.cloud/api/health
curl.exe -s -o NUL -w "%{http_code}`n" https://bite2business.cloud/api/health
```

The direct call to the ALB must return `403`; the call through CloudFront must return `200`. Then send a test webhook from SePay and confirm it still reaches the backend.
