---
title: "Dịch vụ bên ngoài"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

## Mục tiêu

Chuẩn bị các dịch vụ bên ngoài AWS mà Bite to Business sử dụng, trước khi cấu hình kết nối cho backend và frontend.

## Các dịch vụ cần thiết

| Dịch vụ        | Vai trò                               | Nội dung cấu hình                                         |
| -------------- | ------------------------------------- | --------------------------------------------------------- |
| **Supabase**   | PostgreSQL và xác thực người dùng     | Project, kết nối database, Auth và migration.             |
| **Cloudinary** | Quản lý hình ảnh sản phẩm và nội dung | Tài khoản và thông tin kết nối API.                       |
| **Vietmap**    | Bản đồ, tìm địa chỉ và tuyến đường    | Khóa API và cấu hình cho ứng dụng.                        |
| **SePay**      | Thanh toán chuyển khoản và webhook    | Tài khoản, cấu hình thanh toán và webhook.                |
| **Mắt Bão**    | Quản lý domain của dự án              | Domain hoặc subdomain và nameserver kết nối tới Route 53. |

## Nội dung thực hiện

1. [5.3.1 Supabase](./5.3.1-supabase/)
2. [5.3.2 Cloudinary](./5.3.2-cloudinary/)
3. [5.3.3 Vietmap](./5.3.3-vietmap/)
4. [5.3.4 SePay](./5.3.4-sepay/)
5. [5.3.5 Nhà đăng ký domain](./5.3.5-domain-registrar/)
