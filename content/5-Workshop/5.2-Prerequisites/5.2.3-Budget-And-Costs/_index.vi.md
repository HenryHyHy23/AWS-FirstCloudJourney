---
title: "Ngân sách và chi phí"
weight: 3
chapter: false
pre: " <b> 5.2.3. </b> "
---

## Mục tiêu

Tạo ngân sách theo tháng trong AWS Budgets và cấu hình email cảnh báo để theo dõi chi phí của tài khoản workshop.

## 1. Mở AWS Budgets

1. Đăng nhập AWS Console bằng danh tính có quyền truy cập Billing và AWS Budgets.
2. Tìm **Billing and Cost Management** trên thanh tìm kiếm và mở dịch vụ.
3. Trong menu bên trái, chọn **Budgets**, sau đó chọn **Create budget**.

## 2. Cấu hình ngân sách

1. Chọn **Customize (advanced)**, chọn **Cost budget** rồi chọn **Next**.
2. Tại **Budget name**, nhập `b2b-monthly`.
3. Chọn chu kỳ **Monthly** và loại ngân sách định kỳ; nhập mức ngân sách; cấu hình tham chiếu đặt `80` USD mỗi tháng.
4. Kiểm tra phạm vi chi phí và các tùy chọn còn lại, sau đó chọn **Next**.

![Cấu hình cost budget](/images/5-Workshop/5.2-Prerequisites/5.2.3-Budget-And-Costs/5.2.3-step-1.png)

## 3. Thêm cảnh báo

1. Chọn **Add an alert threshold**.
2. Nhập ngưỡng cảnh báo theo phần trăm ngân sách.
3. Nhập email nhận thông báo.
4. Chọn **Next**; xem lại cấu hình và chọn **Create budget**. Xác nhận địa chỉ email nhận thông báo nếu AWS yêu cầu.

![Cấu hình cảnh báo ngân sách](/images/5-Workshop/5.2-Prerequisites/5.2.3-Budget-And-Costs/5.2.3-step-2.png)

## 4. Kiểm tra kết quả

Quay lại danh sách **Budgets** và xác nhận `b2b-monthly` đã được tạo. Mở budget để xem mức ngân sách và trạng thái cảnh báo.

![Budget đã được tạo](/images/5-Workshop/5.2-Prerequisites/5.2.3-Budget-And-Costs/5.2.3-step-3.png)
