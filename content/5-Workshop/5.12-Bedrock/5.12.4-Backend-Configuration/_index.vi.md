---
title: "Cấu hình backend"
weight: 4
chapter: false
pre: " <b> 5.12.4. </b> "
---

## Cấu hình ECS

1. Mở **ECS → Task definitions → btb-backend → Create new revision**.

2. Trong container `btb-backend`, thêm các biến Type **value**:

| Key | Value |
| --- | --- |
| `BEDROCK_REGION` | `ap-southeast-1` |
| `BEDROCK_MODEL_ID` | `apac.amazon.nova-pro-v1:0` |
| `BEDROCK_GUARDRAIL_ID` | ID Guardrail ở 5.12.2 |
| `BEDROCK_GUARDRAIL_VERSION` | Số version Guardrail, ví dụ `1` |

3. Kiểm tra **Task role** là `btb-backend-bedrock-role`, tạo revision.

4. Mở **ECS → Clusters → btb-cluster → Services → btb-backend-service → Update service**, chọn revision vừa tạo và cập nhật.

5. Kiểm tra task mới ở trạng thái **Running**. Backend dùng Guardrail kiểm tra câu người dùng trước khi gọi model.

![Cấu hình biến Bedrock](/images/5-Workshop/5.12-Bedrock/5.12.4-Backend-Configuration/5.12.4.png)
