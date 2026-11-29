---
title: "Configure the backend"
weight: 4
chapter: false
pre: " <b> 5.12.4. </b> "
---

## Configure ECS

1. Open **ECS → Task definitions → btb-backend → Create new revision**.

2. In the `btb-backend` container, add variables of Type **value**:

| Key | Value |
| --- | --- |
| `BEDROCK_REGION` | `ap-southeast-1` |
| `BEDROCK_MODEL_ID` | `apac.amazon.nova-pro-v1:0` |
| `BEDROCK_GUARDRAIL_ID` | Guardrail ID from 5.12.2 |
| `BEDROCK_GUARDRAIL_VERSION` | Guardrail version number, for example `1` |

3. Confirm **Task role** is `btb-backend-bedrock-role` and create the revision.

4. Open **ECS → Clusters → btb-cluster → Services → btb-backend-service → Update service**, select the revision, and update.

5. Confirm the new task is **Running**. The backend applies the Guardrail to the user input before invoking the model.

![Configure Bedrock variables](/images/5-Workshop/5.12-Bedrock/5.12.4-Backend-Configuration/5.12.4.png)
