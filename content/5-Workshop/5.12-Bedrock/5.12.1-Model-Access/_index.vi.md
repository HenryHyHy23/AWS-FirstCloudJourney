---
title: "Model và inference profile"
weight: 1
chapter: false
pre: " <b> 5.12.1. </b> "
---

## 1. Kiểm tra model

1. Chọn tài khoản workshop `357646930356`, region **Asia Pacific (Singapore) — `ap-southeast-1`**.

2. Mở **Amazon Bedrock → Model catalog**, tìm **Amazon Nova Pro** và mở trang model.

3. Kiểm tra cách sử dụng model và chọn **Open in playground** nếu Console có lựa chọn này.

## 2. Kiểm tra inference profile

1. Mở **Bedrock → Inference profiles** và tìm `apac.amazon.nova-pro-v1:0`.

2. Ghi lại profile ID `apac.amazon.nova-pro-v1:0` và ARN `arn:aws:bedrock:ap-southeast-1:357646930356:inference-profile/apac.amazon.nova-pro-v1:0`.

3. Kiểm tra profile có trạng thái **Active**. Quyền gọi model sẽ được cấu hình ở 5.12.3.

![Inference profile](/images/5-Workshop/5.12-Bedrock/5.12.1-Model-Access/5.12.1.png)
