---
title: "Amazon S3 frontend"
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

## Objective

Create a private S3 bucket for the React frontend build. CloudFront will read the bucket through Origin Access Control (OAC) in section 5.10.

## Sections

1. [5.9.1 Create the frontend bucket](./5.9.1-create-frontend-bucket/)
2. [5.9.2 Block public access](./5.9.2-block-public-access/)
3. [5.9.3 Build and upload the frontend](./5.9.3-build-and-upload/)

The frontend is stored in S3 in `ap-southeast-1`, blocks public access, and does not enable S3 static website hosting. GitHub Actions builds the frontend, syncs the `dist` directory to S3, and creates a CloudFront invalidation.
