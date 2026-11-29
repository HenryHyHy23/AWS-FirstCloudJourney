---
title: "Glue và Athena"
weight: 5
chapter: false
pre: " <b> 5.13.5. </b> "
---

## 1. Tạo database và bảng

1. Mở **Amazon Athena → Query editor** tại `ap-southeast-1`. Trong **Settings → Manage**, đặt query result location `s3://btb-alb-logs-357646930356-ap-southeast-1-an/athena-results/` và lưu.

2. Mở file `docs/ALB_ACCESS_LOGS_ATHENA.sql` trong bộ tài liệu mã nguồn dự án trên máy. Chạy lệnh `CREATE DATABASE IF NOT EXISTS btb_logs`.

3. Sao chép lệnh `CREATE EXTERNAL TABLE` trong file. Thay cả `LOCATION` và `storage.location.template` bằng đường dẫn bucket và account workshop; giữ `${day}` ở cuối template.

4. Dùng path `s3://btb-alb-logs-357646930356-ap-southeast-1-an/alb/AWSLogs/357646930356/elasticloadbalancing/ap-southeast-1/`, chọn `projection.day.range` bắt đầu từ ngày có log rồi chạy lệnh; kiểm tra bảng trong Glue Data Catalog.

## 2. Truy vấn

1. Trong Athena query editor, chạy:

```sql

SELECT count(*) AS requests FROM btb_logs.alb_access_logs;

```

2. Chạy các query mẫu trong file SQL để xem request, mã lỗi và thời gian phản hồi.

![Ảnh cấu hình](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.5-Glue-And-Athena/5.13.5.png)
