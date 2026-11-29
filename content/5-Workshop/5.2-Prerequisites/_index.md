---
title: "Prerequisites"
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

## Objective

Prepare the account, tools, and information needed to deploy the Bite to Business practice environment on AWS.

## 1. AWS account

- Create a new AWS account for the workshop and complete AWS account verification and payment setup.
- Enable multi-factor authentication (MFA) for the root account. Set up a separate administrative identity for day-to-day access and workshop activities.
- Sign in to the AWS Management Console and select **Asia Pacific (Singapore) — `ap-southeast-1`**. This is the main workshop region. The ACM certificate for CloudFront will be created in **US East (N. Virginia) — `us-east-1`** in the CloudFront section.

## 2. Budget

A standard budget sends alerts and may update with a delay; it does not stop resources by default when the threshold is exceeded. ALB, ECS, CloudFront, and other services can incur charges.

## 3. Source code and tools

Prepare access to the **Generate-UI-FE** and **Generate-UI-BE** repositories, Git, Node.js/npm, Java 21, Docker, and AWS CLI. AWS Console is used for service configuration; building the image and uploading the frontend require command-line tools. Specific versions and commands will be covered in the relevant sections.

## 4. External services and information

- **Supabase:** a practice project for PostgreSQL and Auth with separate connection information.
- **Cloudinary and Vietmap:** accounts and API keys for the practice environment.
- **SePay:** an account and payment configuration for the environment being validated. The introduction currently specifies **Live**, so transactions can involve real money.
- **Domain:** a domain or subdomain you control for DNS, HTTPS, and email.
- **GitHub:** repository access for CI/CD configuration.

These services and connection details will be configured in detail in section 5.3.

## Preparation sections

1. [5.2.1 AWS account and region](./5.2.1-aws-account-and-region/)
2. [5.2.2 IAM access and MFA](./5.2.2-iam-access-and-mfa/)
3. [5.2.3 Budget and costs](./5.2.3-budget-and-costs/)
4. [5.2.4 Source code and tools](./5.2.4-source-code-and-tools/)
