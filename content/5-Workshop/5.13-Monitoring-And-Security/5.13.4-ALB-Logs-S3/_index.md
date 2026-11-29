---
title: "ALB access logs in S3"
weight: 4
chapter: false
pre: " <b> 5.13.4. </b> "
---

1. Open **EC2 → Load Balancers → btb-backend-alb → Attributes** and verify **Access logs** are enabled.

2. Check S3 URI `s3://btb-alb-logs-357646930356-ap-southeast-1-an/alb`.

3. Open the log bucket → **Objects → alb → AWSLogs → 357646930356 → elasticloadbalancing → ap-southeast-1**.

4. Make requests to the workshop API and wait for AWS to deliver `.log.gz` files in year/month/day folders.

![Configuration screenshot](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.4-ALB-Logs-S3/5.13.4.png)
