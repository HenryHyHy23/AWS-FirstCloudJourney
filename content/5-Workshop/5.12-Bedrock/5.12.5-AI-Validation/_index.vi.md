---
title: "Kiểm tra trợ lý AI"
weight: 5
chapter: false
pre: " <b> 5.12.5. </b> "
---

## 1. Kiểm tra model và giao diện

1. Mở website frontend và chọn **Trợ lý mua hàng**.

2. Nhập một câu hỏi sản phẩm, ví dụ `Tìm sản phẩm rau củ`. Kiểm tra trợ lý phản hồi và danh sách hiển thị.

3. Mở **Developer Tools → Network**, kiểm tra request của trợ lý và response.

## 2. Kiểm tra Guardrail và logs

1. Trong **Bedrock → Guardrails → btb-ai-guardrail → Test**, thử input bình thường và input vi phạm chính sách.(đã làm ở 5.12.2)

2. Trong **CloudWatch → Log groups → /ecs/btb-backend**, mở log stream của task mới để kiểm tra trạng thái gọi model.

3. Nếu có lỗi quyền hoặc model, đối chiếu task role, profile ID, region và Guardrail ID/version với các bước 5.12.1–5.12.4.

![Kiểm tra logs](/images/5-Workshop/5.12-Bedrock/5.12.5-AI-Validation/5.12.5.png)
