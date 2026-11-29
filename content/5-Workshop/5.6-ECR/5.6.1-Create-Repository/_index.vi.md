---
title: "Tạo ECR repository"
weight: 1
chapter: false
pre: " <b> 5.6.1. </b> "
---

## 1. Tạo repository

1. Đăng nhập AWS Console bằng danh tính quản trị workshop và chọn **Asia Pacific (Singapore)** — `ap-southeast-1`.
2. Mở **Amazon ECR → Private registry → Repositories → Create repository**.
3. Chọn repository **Private** nếu Console yêu cầu; nhập tên `generate-ui-be`.
4. Chọn **Mutable** cho image tag và mã hóa **AES-256**. Cấu hình scan on push của repository là **false**.
5. Kiểm tra lại và chọn **Create repository**.

![Tạo ECR repository](/images/5-Workshop/5.6-ECR/5.6.1-Create-Repository/5.6.1.png)

## 2. Kiểm tra repository URI

Mở repository vừa tạo và ghi lại **URI** có dạng:

```text
<ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/generate-ui-be
```

Thay `<ACCOUNT_ID>` bằng ID tài khoản workshop do AWS cấp.
