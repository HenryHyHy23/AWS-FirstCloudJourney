---
title: "Build frontend và S3"
weight: 4
chapter: false
pre: " <b> 5.14.4. </b> "
---

1. Trong repository frontend → **Settings → Secrets and variables → Actions**, tạo secret `VITE_VIETMAP_TILEMAP_KEY` bằng Tilemap key.

2. Mở file `.github/workflows/deploy-production.yml` trong thư mục mã nguồn frontend (FE).

3. Đặt `VITE_API_BASE_URL=https://bite2business.cloud`, role ARN `arn:aws:iam::357646930356:role/btb-github-actions-fe` và bucket `btb-frontend-357646930356`.

4. Workflow sử dụng Node.js `24`, chạy `npm ci`, `npm run build` và `aws s3 sync dist/ s3://btb-frontend-357646930356/`.

5. Commit workflow, chạy **GitHub → Actions → Deploy frontend → Run workflow** trên branch `feat/prod`; kiểm tra `index.html` và assets trong bucket.

![Lịch sử chạy workflow Deploy frontend](/images/5-Workshop/5.14-CICD/5.14.4-Frontend-Build-And-S3/5.14.4.png)
