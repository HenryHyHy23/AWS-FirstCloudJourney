---
title: "Create the ECR repository"
weight: 1
chapter: false
pre: " <b> 5.6.1. </b> "
---

## 1. Create the repository

1. Sign in to the AWS Console using the workshop administrator identity and select **Asia Pacific (Singapore)** — `ap-southeast-1`.
2. Open **Amazon ECR → Private registry → Repositories → Create repository**.
3. Select **Private** if prompted and enter the repository name `generate-ui-be`.
4. Choose **Mutable** image tags and **AES-256** encryption. Set repository scan on push to **false**.
5. Review the settings and choose **Create repository**.

![Create the ECR repository](/images/5-Workshop/5.6-ECR/5.6.1-Create-Repository/5.6.1.png)

## 2. Check the repository URI

Open the new repository and record its **URI**, which has the form:

```text
<ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/generate-ui-be
```

Replace `<ACCOUNT_ID>` with the AWS-assigned workshop account ID.
