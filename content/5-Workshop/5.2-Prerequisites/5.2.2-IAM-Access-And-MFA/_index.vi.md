---
title: "Quyền truy cập IAM và MFA"
weight: 2
chapter: false
pre: " <b> 5.2.2. </b> "
---

## Mục tiêu

Bật xác thực đa yếu tố (MFA) cho tài khoản root và tạo danh tính quản trị riêng để thực hành trên AWS Console.

## 1. Bật MFA cho root user

1. Đăng nhập [AWS Management Console](https://console.aws.amazon.com/) bằng **root user** của tài khoản vừa tạo.
2. Chọn tên tài khoản ở góc trên bên phải, sau đó chọn **Security credentials**.
3. Tại **Multi-factor authentication (MFA)**, chọn **Assign MFA device**.
4. Nhập tên thiết bị, chọn **Authenticator app** và chọn **Next**.
5. Dùng ứng dụng xác thực trên điện thoại quét mã QR hiển thị trên Console.
6. Nhập hai mã liên tiếp do ứng dụng tạo vào **MFA code 1** và **MFA code 2**, sau đó chọn **Add MFA**.
7. Kiểm tra thiết bị đã xuất hiện trong danh sách MFA của root user.

![Trang Security credentials](/images/5-Workshop/5.2-Prerequisites/5.2.2-IAM-Access-And-MFA/5.2.2-step-1.png)

## 2. Bật IAM Identity Center

Workshop sử dụng IAM Identity Center để tạo danh tính quản trị và đăng nhập AWS Console bằng quyền được cấp. Cần quyền quản trị để thực hiện phần này.

1. Tìm **IAM Identity Center** trên thanh tìm kiếm AWS Console và mở dịch vụ.
2. Kiểm tra region đang chọn là **Asia Pacific (Singapore)**, sau đó chọn **Enable**.
3. Tại **Instance configuration**, chọn **Single-Region instance** để tạo IAM Identity Center tại region Singapore. Nếu AWS yêu cầu thiết lập AWS Organizations, làm theo hướng dẫn trên màn hình. Tùy chọn này mặc định bật permission sets để cấp quyền truy cập AWS account.
4. Sau khi bật, mở **Settings** và ghi nhận **AWS access portal URL** để đăng nhập ở bước sau.

![IAM Identity Center sau khi bật](/images/5-Workshop/5.2-Prerequisites/5.2.2-IAM-Access-And-MFA/5.2.2-step-2.png)

## 3. Tạo người dùng và cấp quyền quản trị

1. Trong IAM Identity Center, chọn **Users → Add user**.
2. Nhập username, email và thông tin người dùng. Chọn cách gửi lời mời qua email theo hướng dẫn trên màn hình, sau đó tạo người dùng.
3. Mở email mời, hoàn tất kích hoạt và tạo mật khẩu theo hướng dẫn của AWS.
4. Trong IAM Identity Center, chọn **Permission sets → Create permission set**. Chọn loại **Predefined permission set** và chọn **AdministratorAccess**; kiểm tra rồi tạo.
5. Chọn **AWS accounts**, đánh dấu tài khoản workshop và chọn **Assign users or groups**.
6. Chọn người dùng vừa tạo, chọn permission set **AdministratorAccess**, xem lại rồi gửi cấu hình. Chờ trạng thái gán thành công.

![Danh sách người dùng](/images/5-Workshop/5.2-Prerequisites/5.2.2-IAM-Access-And-MFA/5.2.2-step-3-1.png)

![Permission set quản trị](/images/5-Workshop/5.2-Prerequisites/5.2.2-IAM-Access-And-MFA/5.2.2-step-3-2.png)

## 4. Đăng nhập bằng danh tính quản trị

1. Đăng xuất root user và mở **AWS access portal URL** đã ghi ở bước 2.
2. Đăng nhập bằng người dùng vừa tạo.
3. Chọn tài khoản workshop và vai trò **AdministratorAccess** để mở **Management console**.
4. Kiểm tra Console mở thành công và chọn region **Asia Pacific (Singapore)**.

![Đăng nhập AWS Console bằng danh tính quản trị](/images/5-Workshop/5.2-Prerequisites/5.2.2-IAM-Access-And-MFA/5.2.2-step-4.png)
