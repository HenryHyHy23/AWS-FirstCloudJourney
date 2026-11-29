---
title: "Build backend và ECR"
weight: 2
chapter: false
pre: " <b> 5.14.2. </b> "
---

1. Mở file `.github/workflows/deploy-production.yml` trong thư mục mã nguồn backend (BE).

2. Trong `aws-actions/configure-aws-credentials`, đặt role ARN `arn:aws:iam::357646930356:role/btb-github-actions-be` và region `ap-southeast-1`.

3. Thay URI image bằng `357646930356.dkr.ecr.ap-southeast-1.amazonaws.com/generate-ui-be:${{ github.sha }}`.

4. Commit workflow trong repository backend và chạy **GitHub → Actions → Deploy backend → Run workflow**, chọn branch `feat/prod`.

![Lịch sử chạy workflow Deploy backend](/images/5-Workshop/5.14-CICD/5.14.2-Backend-Build-And-ECR/5.14.2.png)

5. Mở **ECR → generate-ui-be → Images**, kiểm tra image tag là commit SHA.
