---
title: "Validate the AI assistant"
weight: 5
chapter: false
pre: " <b> 5.12.5. </b> "
---

## 1. Test the model and UI

1. Open the frontend website and select the shopping assistant.

2. Enter a product question, for example `Find vegetables`. Check the assistant response and displayed products.

3. Open **Developer Tools → Network** and inspect the assistant request and response.

## 2. Test the Guardrail and logs

1. Under **Bedrock → Guardrails → btb-ai-guardrail → Test**, test normal input and an input that violates the policy (already completed in 5.12.2).

2. Under **CloudWatch → Log groups → /ecs/btb-backend**, open the new task log stream to inspect model invocation.

3. If a permissions or model error occurs, check the task role, profile ID, region, and Guardrail ID/version against sections 5.12.1–5.12.4.

![Check logs](/images/5-Workshop/5.12-Bedrock/5.12.5-AI-Validation/5.12.5.png)
