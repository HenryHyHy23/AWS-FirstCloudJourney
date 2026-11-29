---
title: "Amazon Bedrock"
weight: 12
chapter: false
pre: " <b> 5.12. </b> "
---

## Objective

Connect the backend to Amazon Bedrock Nova Pro and configure a Guardrail for the shopping assistant.

## Sections

1. [5.12.1 Model and inference profile](./5.12.1-model-access/)

2. [5.12.2 Create the Guardrail](./5.12.2-guardrails/)

3. [5.12.3 Configure IAM](./5.12.3-iam-and-optional-cross-account/)

4. [5.12.4 Configure the backend](./5.12.4-backend-configuration/)

5. [5.12.5 Validate AI](./5.12.5-ai-validation/)

Request flow: ECS receives the question → Guardrail checks the input → Nova Pro processes it → the backend returns the result to the frontend.
