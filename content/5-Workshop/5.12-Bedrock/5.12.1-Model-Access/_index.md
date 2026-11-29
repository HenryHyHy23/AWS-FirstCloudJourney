---
title: "Model and inference profile"
weight: 1
chapter: false
pre: " <b> 5.12.1. </b> "
---

## 1. Check the model

1. Select workshop account `357646930356` and region **Asia Pacific (Singapore) — `ap-southeast-1`**.

2. Open **Amazon Bedrock → Model catalog**, find **Amazon Nova Pro**, and open the model page.

3. Review the model usage options and select **Open in playground** if available.

## 2. Check the inference profile

1. Open **Bedrock → Inference profiles** and find `apac.amazon.nova-pro-v1:0`.

2. Record profile ID `apac.amazon.nova-pro-v1:0` and ARN `arn:aws:bedrock:ap-southeast-1:357646930356:inference-profile/apac.amazon.nova-pro-v1:0`.

3. Check that the profile is **Active**. Invocation permissions are configured in 5.12.3.

![Inference profile](/images/5-Workshop/5.12-Bedrock/5.12.1-Model-Access/5.12.1.png)
