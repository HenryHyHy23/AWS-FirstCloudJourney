---
title: "ALB access logs trên S3"
weight: 4
chapter: false
pre: " <b> 5.13.4. </b> "
---

1. Mở **EC2 → Load Balancers → btb-backend-alb → Attributes** và kiểm tra **Access logs** đã bật.

2. Kiểm tra S3 URI `s3://btb-alb-logs-357646930356-ap-southeast-1-an/alb`.

3. Mở bucket log trong S3 → **Objects → alb → AWSLogs → 357646930356 → elasticloadbalancing → ap-southeast-1**.

4. Gửi request tới API workshop và đợi AWS phân phối các file `.log.gz`; kiểm tra folder theo năm/tháng/ngày.

![Ảnh cấu hình](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.4-ALB-Logs-S3/5.13.4.png)
