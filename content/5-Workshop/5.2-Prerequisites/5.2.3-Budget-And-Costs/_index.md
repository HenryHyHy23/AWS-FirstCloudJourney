---
title: "Budget and Costs"
weight: 3
chapter: false
pre: " <b> 5.2.3. </b> "
---

## Objective

Create a monthly budget in AWS Budgets and configure email alerts to monitor spending in the workshop account.

## 1. Open AWS Budgets

1. Sign in to the AWS Console using an identity with access to Billing and AWS Budgets.
2. Search for and open **Billing and Cost Management**.
3. In the left menu, choose **Budgets**, then **Create budget**.

## 2. Configure the budget

1. Choose **Customize (advanced)**, select **Cost budget**, and choose **Next**.
2. Under **Budget name**, enter `b2b-monthly`.
3. Choose a **Monthly** period and a recurring budget; enter the budget amount; the reference setup uses `80` USD per month.
4. Review the cost scope and remaining options, then choose **Next**.

![Cost budget configuration](/images/5-Workshop/5.2-Prerequisites/5.2.3-Budget-And-Costs/5.2.3-step-1.png)

## 3. Add alerts

1. Choose **Add an alert threshold**.
2. Enter an alert threshold as a percentage of the budget.
3. Enter the notification email address.
4. Choose **Next**, review the settings, and choose **Create budget**. Verify the notification email address if AWS requests it.

![Budget alert configuration](/images/5-Workshop/5.2-Prerequisites/5.2.3-Budget-And-Costs/5.2.3-step-2.png)

## 4. Check the result

Return to **Budgets** and confirm that `b2b-monthly` is listed. Open the budget to review the amount and alert status.

![Budget created](/images/5-Workshop/5.2-Prerequisites/5.2.3-Budget-And-Costs/5.2.3-step-3.png)
