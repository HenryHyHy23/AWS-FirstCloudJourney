---
title: "Create a Bedrock Guardrail"
weight: 2
chapter: false
pre: " <b> 5.12.2. </b> "
---

## 1. Create the Guardrail

1. In Bedrock Singapore, open **Guardrails → Create guardrail**.

2. Enter the name `btb-ai-guardrail` and a description. Set the blocked message to `Xin lỗi, mình chỉ hỗ trợ các câu hỏi về sản phẩm và đặt hàng trên Bite to Business.` and tick **Apply the same blocked message for responses**.

3. Under **Content filters**, select **Text** only (the search bar does not send images), then choose **High** for prompts and responses on **Hate**, **Insults**, **Sexual**, **Violence**, and **Misconduct**, with action **Block**.

4. Turn on **Configure prompt attacks filter**: **Text**, action **Block**, threshold **High**.

![Content filters and prompt attacks](/images/5-Workshop/5.12-Bedrock/5.12.2-Guardrails/5.12.2-step-2.png)

5. Under **Content filters tier**, select **Standard**. Tick **I agree to enable cross-region inference for this guardrail** and choose guardrail profile **APAC Guardrail v1:0**. The Classic tier only supports English, French, and Spanish; Standard is required for Vietnamese input.

6. Skip **Denied topics**, **Word filters**, **Sensitive information filters**, and **Contextual grounding**; review and create the Guardrail.

## 2. Create a version

1. Open the Guardrail → **Versions → Create version**.

2. Choose **Create version** and wait until ready. Record the **Guardrail ID** and **Version**.

3. Use **Test** to try a normal request and a policy-violating request.

{{% notice note %}}
**Testing the Guardrail in the Test panel**

A valid request — the Guardrail takes no action (**No action taken**):

![Valid request not blocked](/images/5-Workshop/5.12-Bedrock/5.12.2-Guardrails/5.12.2-step-1-1.png)

A policy-violating request — the Guardrail blocks it (**Intervened**) and returns the configured message:

![Violating request blocked by the Guardrail](/images/5-Workshop/5.12-Bedrock/5.12.2-Guardrails/5.12.2-step-1-2.png)
{{% /notice %}}
