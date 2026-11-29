---
title: "Mã nguồn và công cụ"
weight: 4
chapter: false
pre: " <b> 5.2.4. </b> "
---

## Mục tiêu

Chuẩn bị mã nguồn và các công cụ trên máy để build frontend, đóng gói backend và triển khai trong các phần tiếp theo.

## 1. Chuẩn bị mã nguồn

Tạo các repository của dự án:

- Frontend: `https://github.com/AWS-FP/FE-MD-Foods.git`
- Backend: `https://github.com/AWS-FP/BE-MD-Foods.git`

{{% notice info %}}
**Cấu trúc thư mục mã nguồn (minh họa)**

```text
Generate UI/
├── Generate-UI-FE/        # frontend: Vite + React
│   ├── .github/workflows/deploy-production.yml
│   ├── package.json
│   └── src/
└── Generate-UI-BE/        # backend: Spring Boot (Java 21)
    ├── .github/workflows/deploy-production.yml
    ├── Dockerfile
    ├── pom.xml
    └── src/
```
{{% /notice %}}

## 2. Cài đặt công cụ

Cài đặt **Git**, **Node.js và npm**, **Java 21**, **Docker Desktop** và **AWS CLI phiên bản 2**. Frontend hiện dùng Vite yêu cầu Node.js `20.19+` trong nhánh 20 hoặc `22.12+`; chọn phiên bản phù hợp với mã nguồn tại thời điểm thực hành. Backend Dockerfile sử dụng Java 21 và Maven trong image build.

Sau khi cài đặt, mở PowerShell mới và kiểm tra:

```powershell
git --version
node --version
npm --version
java -version
docker --version
aws --version
```

{{% notice info %}}
**Kết quả mong đợi (minh họa)**

```text
PS> git --version
git version 2.x.x.windows.1
PS> node --version
v24.x.x
PS> npm --version
11.x.x
PS> java -version
openjdk version "21.0.x" LTS
PS> docker --version
Docker version 28.x.x
PS> aws --version
aws-cli/2.x.x Python/3.x Windows/11 exe/AMD64
```
{{% /notice %}}

## 3. Chuẩn bị cấu hình

Các kết nối Supabase, Cloudinary, Vietmap, SePay và AWS sẽ được cấu hình ở những phần tương ứng.
