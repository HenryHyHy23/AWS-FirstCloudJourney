---
title: "Vietmap"
weight: 3
chapter: false
pre: " <b> 5.3.3. </b> "
---

## Mục tiêu

Chuẩn bị Vietmap để hiển thị bản đồ và sử dụng các chức năng tìm địa chỉ, tọa độ và tuyến đường trong Bite to Business.

## 1. Đăng ký tài khoản

1. Truy cập [trang đăng ký Vietmap Maps API](https://maps.vietmap.vn/console-v2/register) và nhập thông tin theo yêu cầu.
2. Xác nhận email đăng ký và đăng nhập [Vietmap Console](https://maps.vietmap.vn/console-v2/).
3. Kiểm tra email thông tin tài khoản để nhận **Services key** và **Tilemap key**.

## 2. Quản lý API key

1. Trong Vietmap Console, mở **Consumers** và chọn **Detail** của project.
2. Kiểm tra các API và hạn mức được cấp cho project.
3. Với **Tilemap key**, cấu hình giới hạn domain được phép dùng bản đồ, bao gồm domain workshop khi đã sẵn sàng. Kiểm tra cấu hình cho localhost nếu cần chạy frontend trên máy.
4. Lưu **Services key** an toàn cho backend.

![Quản lý API key Vietmap](/images/5-Workshop/5.3-External-Services/5.3.3-Vietmap/5.3.3.png)

## 3. Cấu hình ứng dụng

- **Backend:** `VIETMAP_SERVICES_KEY` dùng cho tìm kiếm địa chỉ, tọa độ và tuyến đường. Cấu hình key trong AWS Secrets Manager và gắn vào ECS task ở các phần tiếp theo.
- **Frontend:** `VITE_VIETMAP_TILEMAP_KEY` dùng để hiển thị bản đồ. Cấu hình biến này khi build frontend và trong GitHub Actions nếu triển khai bằng CI/CD.

Tilemap key được đưa vào mã frontend khi build và có thể nhìn thấy trên trình duyệt; cấu hình giới hạn domain trong Vietmap Console. Services key chỉ dùng phía backend.

## 4. Kiểm tra sau triển khai

Sau khi cấu hình và triển khai ứng dụng, mở chức năng chọn địa chỉ trên bản đồ, kiểm tra gợi ý địa chỉ và thử xem tuyến đường giao hàng. Trong Vietmap Console, mở **Daily Report** để theo dõi mức sử dụng.
