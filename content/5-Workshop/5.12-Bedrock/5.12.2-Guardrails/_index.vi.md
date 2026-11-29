---
title: "Tạo Bedrock Guardrail"
weight: 2
chapter: false
pre: " <b> 5.12.2. </b> "
---

## 1. Tạo Guardrail

1. Trong Bedrock Singapore, mở **Guardrails → Create guardrail**.

2. Nhập tên `btb-ai-guardrail` và mô tả. Đặt thông báo khi bị chặn là `Xin lỗi, mình chỉ hỗ trợ các câu hỏi về sản phẩm và đặt hàng trên Bite to Business.` và tick **Apply the same blocked message for responses**.

3. Trong **Content filters**, chỉ tick **Text** (thanh tìm kiếm không gửi ảnh), chọn mức **High** cho prompt và response của các nhóm **Hate**, **Insults**, **Sexual**, **Violence** và **Misconduct**; hành động **Block**.

4. Bật **Configure prompt attacks filter**: **Text**, hành động **Block**, mức **High**.

![Cấu hình content filters và prompt attacks](/images/5-Workshop/5.12-Bedrock/5.12.2-Guardrails/5.12.2-step-2.png)

5. Trong **Content filters tier**, chọn **Standard**. Tick **I agree to enable cross-region inference for this guardrail** và chọn guardrail profile **APAC Guardrail v1:0**. Tầng Classic chỉ hỗ trợ tiếng Anh, Pháp và Tây Ban Nha; cần tầng Standard để kiểm tra được câu tiếng Việt.

6. Bỏ qua các mục **Denied topics**, **Word filters**, **Sensitive information filters** và **Contextual grounding**; kiểm tra và tạo Guardrail.

## 2. Tạo phiên bản

1. Mở Guardrail vừa tạo → **Versions → Create version**.

2. Chọn **Create version** và chờ trạng thái sẵn sàng. Ghi lại **Guardrail ID** và số **Version**.

3. Dùng chức năng **Test** để thử một yêu cầu thông thường và một yêu cầu vi phạm.

{{% notice note %}}
**Kiểm thử Guardrail trong bảng Test**

Request hợp lệ — Guardrail không can thiệp (**No action taken**):

![Request hợp lệ không bị chặn](/images/5-Workshop/5.12-Bedrock/5.12.2-Guardrails/5.12.2-step-1-1.png)

Request vi phạm — Guardrail chặn (**Intervened**) và trả về thông báo đã cấu hình:

![Request vi phạm bị Guardrail chặn](/images/5-Workshop/5.12-Bedrock/5.12.2-Guardrails/5.12.2-step-1-2.png)
{{% /notice %}}
