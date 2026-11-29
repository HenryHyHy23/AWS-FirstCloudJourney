---
title: "Create the frontend bucket"
weight: 1
chapter: false
pre: " <b> 5.9.1. </b> "
---

## 1. Create the bucket

1. Sign in to the workshop AWS account and open **Amazon S3 → General purpose buckets → Create bucket**.
2. Select **AWS Region: Asia Pacific (Singapore)** — `ap-southeast-1` and bucket type **General purpose**.
3. Enter a bucket name, for example `btb-frontend-357646930356`. S3 bucket names must be globally unique; if the name is taken, choose and record another unique name.
4. Under **Object Ownership**, select **ACLs disabled (recommended) / Bucket owner enforced**.
5. Keep **Block all public access** enabled, set bucket versioning to **Disable**, and select **Server-side encryption with Amazon S3 managed keys (SSE-S3/AES-256)** as default encryption.
6. Review the configuration and choose **Create bucket**.

![Create the frontend bucket](/images/5-Workshop/5.9-S3-Frontend/5.9.1-Create-Frontend-Bucket/5.9.1.png)
