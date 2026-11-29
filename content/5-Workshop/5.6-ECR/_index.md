---
title: "Amazon ECR"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## Objective

Create an Amazon ECR repository, build the backend image from source, and push it to the registry for ECS Fargate.

## Sections

1. [5.6.1 Create the repository](./5.6.1-create-repository/)
2. [5.6.2 Build the backend image](./5.6.2-build-backend-image/)
3. [5.6.3 Push the image to ECR](./5.6.3-push-image/)

The project uses the `generate-ui-be` repository in `ap-southeast-1`. GitHub Actions automatically builds and pushes images tagged with the commit SHA, so the manual commands in 5.6.2 and 5.6.3 are not needed for normal deployment. They are included as examples; CI/CD is configured in section 5.14.

For the first ECS task before CI/CD is configured, build and push the `workshop` image using the commands in sections 5.6.2 and 5.6.3.
