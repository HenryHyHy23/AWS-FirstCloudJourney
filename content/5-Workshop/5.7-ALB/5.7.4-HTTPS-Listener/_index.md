---
title: "HTTPS listener"
weight: 4
chapter: false
pre: " <b> 5.7.4. </b> "
---

## Check the listener

1. Open **EC2 → Load Balancers → btb-backend-alb → Listeners and rules**.
2. Check for an **HTTPS:443** listener. If missing, choose **Add listener**, select HTTPS and port `443`.
3. Select the default **Forward** action to `btb-backend-tg`.
4. Under certificates, select the issued workshop API ACM certificate in `ap-southeast-1`.
5. Choose security policy `ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09`, if available in the Console.
6. Save and confirm the listener shows **HTTPS:443 → btb-backend-tg**. Configure WAF separately in 5.13.

![HTTPS listener](/images/5-Workshop/5.7-ALB/5.7.4-HTTPS-Listener/5.7.4.png)
