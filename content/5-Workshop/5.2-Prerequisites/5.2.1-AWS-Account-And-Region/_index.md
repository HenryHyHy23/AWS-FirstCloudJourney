---
title: "AWS Account and Region"
weight: 1
chapter: false
pre: " <b> 5.2.1. </b> "
---

## Objective

Create a new AWS account for the workshop, sign in to the AWS Management Console, and select the region for deploying resources.

## 1. Create an AWS account

1. Open the [AWS sign-up page](https://portal.aws.amazon.com/billing/signup).
2. Choose the **AWS account** sign-up flow that supports full service and region configuration.
3. Enter the **root user** email address and AWS account name. Verify the email using the code sent by AWS.
4. Create a root password that meets the on-screen requirements.
5. Enter contact and payment information and complete identity verification as prompted by AWS.
6. Wait for the account activation email before creating resources. Follow AWS instructions if verification or activation is still pending.

## 2. Sign in to the AWS Console

1. Open the [AWS Management Console](https://console.aws.amazon.com/).
2. Sign in with the new account to complete the initial setup.
3. Confirm that the Console opens. In section **5.2.2**, configure MFA and a separate administrative identity for day-to-day work.

![AWS Console sign-in](/images/5-Workshop/5.2-Prerequisites/5.2.1-AWS-Account-And-Region/5.2.1-step-1.png)

## 3. Select the Singapore region

1. On the AWS Console navigation bar, choose the currently displayed **Region**.
2. Select **Asia Pacific (Singapore)** — `ap-southeast-1`.
3. Check the region in the navigation bar before creating resources in subsequent sections.

![Singapore region selected](/images/5-Workshop/5.2-Prerequisites/5.2.1-AWS-Account-And-Region/5.2.1-step-2.png)

Most workshop resources use `ap-southeast-1`. The ACM certificate for CloudFront will be configured in **US East (N. Virginia)** — `us-east-1`. Some AWS services are global and do not depend on the region selected in the Console.
