---
title: "Build and upload the frontend"
weight: 3
chapter: false
pre: " <b> 5.9.3. </b> "
---

## Deployment flow

Use GitHub Actions: install Node.js **24**, run `npm ci` and `npm run build`, then run `aws s3 sync` to upload `dist/` to the frontend bucket and create a CloudFront invalidation. The workflow runs on pushes to the `feat/prod` branch or through manual dispatch.

The frontend needs these values at build time:

| Variable | Workshop value |
| --- | --- |
| `VITE_API_BASE_URL` | The workshop frontend HTTPS URL whose CloudFront `/api/*` route points to the backend. |
| `VITE_VIETMAP_TILEMAP_KEY` | Workshop Tilemap key, configured as a GitHub Actions secret and restricted by domain in Vietmap. |

`VITE_*` values are included in the frontend build; the Tilemap key can be viewed in the browser. Do not put backend secrets in these variables.

## Configure CI/CD

In section **5.14**, configure GitHub OIDC/role and update the workflow for the workshop account: AWS role ARN, S3 bucket, CloudFront distribution ID, frontend URL, and Vietmap GitHub secret.

Initially, the bucket can remain empty until CloudFront is created in 5.10 and CI/CD is configured. After the pipeline succeeds, open the frontend bucket → **Objects** and check for `index.html` and the assets folder; then validate the website through CloudFront.

To populate S3 before CloudFront exists, run the build/upload step separately with workshop configuration; run invalidation only after the distribution is created.

{{% notice info %}}
**Expected result (demo)**

```text
GitHub Actions → Deploy frontend → Upload to S3

upload: dist/index.html to s3://btb-frontend-357646930356/index.html
upload: dist/assets/index-<hash>.js to s3://btb-frontend-357646930356/assets/index-<hash>.js
upload: dist/assets/index-<hash>.css to s3://btb-frontend-357646930356/assets/index-<hash>.css
upload: dist/images/... to s3://btb-frontend-357646930356/images/...
```
{{% /notice %}}
