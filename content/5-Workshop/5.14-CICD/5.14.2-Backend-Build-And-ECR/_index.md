---
title: "Backend build and ECR"
weight: 2
chapter: false
pre: " <b> 5.14.2. </b> "
---

1. Open the `.github/workflows/deploy-production.yml` file in the backend (BE) source directory.

2. In `aws-actions/configure-aws-credentials`, set role ARN `arn:aws:iam::357646930356:role/btb-github-actions-be` and region `ap-southeast-1`.

3. Replace the image URI with `357646930356.dkr.ecr.ap-southeast-1.amazonaws.com/generate-ui-be:${{ github.sha }}`.

4. Commit the workflow and run **GitHub → Actions → Deploy backend → Run workflow** on `feat/prod`.

![Deploy backend workflow runs](/images/5-Workshop/5.14-CICD/5.14.2-Backend-Build-And-ECR/5.14.2.png)

5. Open **ECR → generate-ui-be → Images** and verify the image tag is the commit SHA.
