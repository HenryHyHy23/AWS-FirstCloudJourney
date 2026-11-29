---
title: "Frontend build and S3"
weight: 4
chapter: false
pre: " <b> 5.14.4. </b> "
---

1. In the frontend repository → **Settings → Secrets and variables → Actions**, create `VITE_VIETMAP_TILEMAP_KEY` with the Tilemap key.

2. Open the `.github/workflows/deploy-production.yml` file in the frontend (FE) source directory.

3. Set `VITE_API_BASE_URL=https://bite2business.cloud`, role ARN `arn:aws:iam::357646930356:role/btb-github-actions-fe`, and bucket `btb-frontend-357646930356`.

4. The workflow uses Node.js `24`, runs `npm ci`, `npm run build`, and `aws s3 sync dist/ s3://btb-frontend-357646930356/`.

5. Commit the workflow, run **GitHub → Actions → Deploy frontend → Run workflow** on `feat/prod`, and check `index.html` and assets in the bucket.

![Deploy frontend workflow runs](/images/5-Workshop/5.14-CICD/5.14.4-Frontend-Build-And-S3/5.14.4.png)
