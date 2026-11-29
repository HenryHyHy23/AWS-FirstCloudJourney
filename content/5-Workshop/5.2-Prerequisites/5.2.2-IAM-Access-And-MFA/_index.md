---
title: "IAM Access and MFA"
weight: 2
chapter: false
pre: " <b> 5.2.2. </b> "
---

## Objective

Enable multi-factor authentication (MFA) for the root user and create a separate administrative identity for work in the AWS Console.

## 1. Enable MFA for the root user

1. Sign in to the [AWS Management Console](https://console.aws.amazon.com/) as the new account's **root user**.
2. Select the account name in the upper-right corner, then choose **Security credentials**.
3. Under **Multi-factor authentication (MFA)**, choose **Assign MFA device**.
4. Enter a device name, choose **Authenticator app**, and choose **Next**.
5. Use an authenticator app on your phone to scan the QR code shown in the Console.
6. Enter two consecutive codes from the app into **MFA code 1** and **MFA code 2**, then choose **Add MFA**.
7. Confirm that the device appears in the root user's MFA device list.

![Security credentials page](/images/5-Workshop/5.2-Prerequisites/5.2.2-IAM-Access-And-MFA/5.2.2-step-1.png)

## 2. Enable IAM Identity Center

This workshop uses IAM Identity Center to create an administrative identity and access the AWS Console with assigned permissions. Administrative access is required for setup.

1. Search for **IAM Identity Center** in the AWS Console and open it.
2. Confirm **Asia Pacific (Singapore)** is selected, then choose **Enable**.
3. Under **Instance configuration**, choose **Single-Region instance** to create IAM Identity Center in the Singapore region. If prompted to set up AWS Organizations, follow the on-screen instructions. This option enables permission sets for AWS account access by default.
4. After enabling it, open **Settings** and note the **AWS access portal URL** for a later step.

![IAM Identity Center enabled](/images/5-Workshop/5.2-Prerequisites/5.2.2-IAM-Access-And-MFA/5.2.2-step-2.png)

## 3. Create a user and grant administrative access

1. In IAM Identity Center, choose **Users → Add user**.
2. Enter a username, email address, and user information. Choose the email invitation option as directed, then create the user.
3. Open the invitation email, complete activation, and create a password as directed by AWS.
4. In IAM Identity Center, choose **Permission sets → Create permission set**. Select **Predefined permission set** and choose **AdministratorAccess**; review and create it.
5. Choose **AWS accounts**, select the workshop account, and choose **Assign users or groups**.
6. Select the new user and the **AdministratorAccess** permission set, review the assignment, and submit it. Wait for the assignment to succeed.

![User list](/images/5-Workshop/5.2-Prerequisites/5.2.2-IAM-Access-And-MFA/5.2.2-step-3-1.png)

![Administrator permission set](/images/5-Workshop/5.2-Prerequisites/5.2.2-IAM-Access-And-MFA/5.2.2-step-3-2.png)

## 4. Sign in with the administrative identity

1. Sign out of the root user and open the **AWS access portal URL** from step 2.
2. Sign in as the new user.
3. Select the workshop account and the **AdministratorAccess** role to open the **Management console**.
4. Confirm the Console opens and select **Asia Pacific (Singapore)**.

![AWS Console with the administrative identity](/images/5-Workshop/5.2-Prerequisites/5.2.2-IAM-Access-And-MFA/5.2.2-step-4.png)
