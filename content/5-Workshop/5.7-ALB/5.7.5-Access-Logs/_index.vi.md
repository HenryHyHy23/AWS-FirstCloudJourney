---
title: "ALB access logs"
weight: 5
chapter: false
pre: " <b> 5.7.5. </b> "
---

## 1. Tạo bucket lưu log

1. Mở **Amazon S3 → Create bucket** tại region `ap-southeast-1`.
2. Nhập tên bucket duy nhất toàn AWS, ví dụ `btb-alb-logs-357646930356-ap-southeast-1-an`. Giữ **Block Public Access** và chọn mã hóa **SSE-S3 (AES-256)**.
3. Tạo bucket và ghi lại tên bucket thực tế. ALB lưu logs với prefix `alb`.

![Tạo bucket ALB logs](/images/5-Workshop/5.7-ALB/5.7.5-Access-Logs/5.7.5-step-1.png)

## 2. Cấp quyền ghi log

Mở bucket → **Permissions → Bucket policy → Edit**. Thay `<BUCKET_NAME>` bằng tên bucket workshop và `<WORKSHOP_ACCOUNT_ID>` bằng ID tài khoản có ALB; `114774131450` là tài khoản log delivery ELB theo region Singapore, không phải ID tài khoản workshop.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AlbAccessLogs",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::114774131450:root"
      },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<BUCKET_NAME>/alb/AWSLogs/<WORKSHOP_ACCOUNT_ID>/*"
    }
  ]
}
```

![Bucket policy cho ALB](/images/5-Workshop/5.7-ALB/5.7.5-Access-Logs/5.7.5-step-2.png)

## 3. Bật access logs

1. Mở **EC2 → Load Balancers → btb-backend-alb**, chọn tab **Attributes** rồi chọn **Edit**.
2. Trong trang chỉnh sửa Attributes, tìm nhóm **Logging** và bật **Access logs – legacy**. Nhập S3 URI `s3://<BUCKET_NAME>/alb`, thay `<BUCKET_NAME>` bằng tên bucket workshop.
3. Lưu cấu hình. Mở bucket và kiểm tra object `alb/AWSLogs/<WORKSHOP_ACCOUNT_ID>/ELBAccessLogTestFile` được tạo; log thực tế sẽ xuất hiện sau khi ALB nhận request và AWS chuyển log.

![Bật ALB access logs](/images/5-Workshop/5.7-ALB/5.7.5-Access-Logs/5.7.5-step-3.png)
