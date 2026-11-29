---
title: "ALB access logs"
weight: 5
chapter: false
pre: " <b> 5.7.5. </b> "
---

## 1. Create a log bucket

1. Open **Amazon S3 → Create bucket** in region `ap-southeast-1`.
2. Enter a globally unique bucket name, for example `btb-alb-logs-357646930356-ap-southeast-1-an`. Keep **Block Public Access** enabled and select **SSE-S3 (AES-256)** encryption.
3. Create the bucket and record its actual name. Store ALB logs under the `alb` prefix.

![Create the ALB logs bucket](/images/5-Workshop/5.7-ALB/5.7.5-Access-Logs/5.7.5-step-1.png)

## 2. Grant log delivery access

Open the bucket → **Permissions → Bucket policy → Edit**. Replace `<BUCKET_NAME>` with the workshop bucket name and `<WORKSHOP_ACCOUNT_ID>` with the account ID owning the ALB; `114774131450` is the regional Singapore ELB log delivery account, not the workshop account ID.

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

![ALB bucket policy](/images/5-Workshop/5.7-ALB/5.7.5-Access-Logs/5.7.5-step-2.png)

## 3. Enable access logs

1. Open **EC2 → Load Balancers → btb-backend-alb**, select the **Attributes** tab, then choose **Edit**.
2. On the Edit Attributes page, find the **Logging** section and enable **Access logs – legacy**. Enter the S3 URI `s3://<BUCKET_NAME>/alb`, replacing `<BUCKET_NAME>` with the workshop bucket name.
3. Save. Open the bucket and check for the object `alb/AWSLogs/<WORKSHOP_ACCOUNT_ID>/ELBAccessLogTestFile`; actual logs appear after the ALB receives requests and AWS delivers them.

![Enable ALB access logs](/images/5-Workshop/5.7-ALB/5.7.5-Access-Logs/5.7.5-step-3.png)
