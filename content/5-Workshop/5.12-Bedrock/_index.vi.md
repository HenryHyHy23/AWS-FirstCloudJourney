---
title: "Amazon Bedrock"
weight: 12
chapter: false
pre: " <b> 5.12. </b> "
---

## Mục tiêu

Kết nối backend với Amazon Bedrock Nova Pro và cấu hình Guardrail cho trợ lý mua hàng.

## Nội dung

1. [5.12.1 Model và inference profile](./5.12.1-model-access/)

2. [5.12.2 Tạo Guardrail](./5.12.2-guardrails/)

3. [5.12.3 Cấu hình IAM](./5.12.3-iam-and-optional-cross-account/)

4. [5.12.4 Cấu hình backend](./5.12.4-backend-configuration/)

5. [5.12.5 Kiểm tra AI](./5.12.5-ai-validation/)

Luồng xử lý: ECS nhận câu hỏi → Guardrail kiểm tra đầu vào → Nova Pro xử lý → backend trả kết quả cho frontend.
