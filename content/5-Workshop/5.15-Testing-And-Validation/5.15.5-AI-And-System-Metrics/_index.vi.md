---
title: "Kiểm thử AI và metrics"
weight: 5
chapter: false
pre: " <b> 5.15.5. </b> "
---

1. Mở trợ lý mua hàng, thử yêu cầu tìm sản phẩm và kiểm tra kết quả từ catalog.

2. Dùng Bedrock Guardrail test với input thông thường và input vi phạm; kiểm tra ECS logs.

3. Mở admin → giám sát hệ thống, đối chiếu request count, 5XX và latency với CloudWatch/Athena.

4. Mở CloudWatch RUM, kiểm tra page views và frontend events; kiểm tra SNS subscription và trạng thái alarms.

5. Ghi kết quả, thời điểm và ảnh màn hình của từng phép kiểm thử.

![Ảnh cấu hình](/images/5-Workshop/5.15-Testing-And-Validation/5.15.5-AI-And-System-Metrics/5.15.5.png)
