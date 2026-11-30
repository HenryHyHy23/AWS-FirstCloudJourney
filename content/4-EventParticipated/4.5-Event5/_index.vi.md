---
title: "Event 5"
date: 2026-11-14
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Bài thu hoạch: Buổi MEET UP

### Thông tin sự kiện

| Mục          | Thông tin                                         |
| ------------ | ------------------------------------------------- |
| Ngày tổ chức | 14/11/2026                                        |
| Thời gian    | 09:00–12:00 (UTC+7)                               |
| Địa điểm     | Tầng 26, Bitexco Financial Tower, TP. Hồ Chí Minh |
| Vai trò      | Người tham dự                                     |

### Mục tiêu

Hiểu những gì cần có để đưa một prototype AI lên production, và cách Amazon Bedrock AgentCore giúp chạy agent an toàn, mở rộng được.

### Diễn giả tiêu biểu

- **Trần Phương Huyền** – AI Engineer Fresher, FPT Software.
- **Nguyễn Lâm Anh** – AI Engineer, FCAJ.
- **Huỳnh An Khương** – AI Engineer, FPT Software.
- **Nguyễn Quốc Bảo** – Cloud Engineer, AWS First Cloud AI Journey.
- **Khang Dương** – FCAJ member.

### Nội dung chính

#### Session 1: From Prototype to Production – AI doanh nghiệp an toàn, tin cậy, mở rộng được trên cloud (Khang Dương)

- Cả bài dùng hình ảnh nhà hàng: prototype là bếp ở nhà, AI doanh nghiệp là chuỗi nhà hàng, cloud là bếp trung tâm.
- AI học thuật tối ưu độ chính xác trên dataset sạch, cố định; AI doanh nghiệp phải tạo giá trị kinh doanh trên dữ liệu thật, luôn thay đổi, cho hàng triệu người dùng 24/7.
- Hệ thống AI thật cần nhiều hơn một model: data pipeline, monitoring và bốn trụ cột – bảo mật (KMS, IAM, Guardrails), mở rộng linh hoạt (Lambda, Auto Scaling, Load Balancer), độ tin cậy (health check, retry, failover, alarm) và chi phí (trả theo mức dùng, chọn đúng cấu hình, caching).
- Dùng AI hợp lý: model lớn điều phối, model nhỏ và rẻ xử lý việc đơn giản, cache các câu hỏi lặp lại.

#### Session 2: Thách thức doanh nghiệp và Amazon Bedrock AgentCore (Nguyễn Lâm Anh)

- Prototype khó lên production vì mỗi team lại tự dựng cùng một bộ hạ tầng cho agent; case study Duolingo cho thấy giá trị của nền tảng agent dùng chung.
- Strands Agents SDK dùng để xây agent trong ứng dụng (model + tool, ví dụ tool tra cứu đơn hàng); AgentCore Runtime chạy agent với compute được quản lý, session tách biệt và tự mở rộng.
- AgentCore lo phần runtime, còn team vẫn chịu trách nhiệm business rules, dữ liệu, tool và kiểm thử.
- Bản đồ AgentCore: Runtime, Identity, Gateway, Memory và Observability.

#### Session 3: From Prototype to Production – Case study thực tế (Trần Phương Huyền)

- Ba thách thức khi đưa agent lên production: bảo mật & mở rộng, tích hợp & ngữ cảnh, quan sát & đánh giá.
- Cox Automotive chuẩn hóa nền tảng bằng AgentCore (Runtime, Identity, Guardrails, Memory, Observability): 17 giải pháp agent lên production từ 57 ý tưởng, ước tính sửa chữa đội xe giảm từ 8–48 giờ xuống khoảng 30 phút.
- Mobileye dùng thiết kế hybrid – ticket nằm on-premises, agent hỗ trợ chạy trên cloud và lấy dữ liệu trực tiếp qua MCP – tự động hóa 66% ticket với tỷ lệ thành công 98%.
- Agent không báo lỗi như code thông thường nên phải trace và chấm điểm mọi lần chạy (kiểm tra bằng code, LLM-as-a-judge, red teaming); đặt mục tiêu trước khi xây dựng.

#### Session 4: The Core of Agent – Các thành phần của AgentCore (Nguyễn Quốc Bảo & Huỳnh An Khương)

- **Identity:** inbound auth kiểm tra người dùng gọi agent, outbound auth kiểm tra agent truy cập tài nguyên thay cho người dùng; Workload Access Token mang cả danh tính agent và người dùng.
- **Gateway:** biến API và tool thành MCP tool, có tìm kiếm tool, phân quyền chi tiết và kết nối riêng tư, nên agent không phải tích hợp riêng từng tool.
- **Memory:** short-term memory lưu tương tác thô; long-term memory trích xuất sở thích, tóm tắt và các tình huống vào vector store, chia theo namespace và được mã hóa.
- **Observability:** trace tương thích OpenTelemetry cho token, tool call và LLM call, tích hợp CloudWatch.
- Áp dụng vào ứng dụng thực tế: các mô hình multi-agent với Strands (routing, sequential, parallel, evaluator–optimizer), vòng lặp ReAct, RAG, human-in-the-loop để duyệt và Langfuse để trace.

### Bài học rút ra

- Demo chạy được mới chỉ là bước đầu; bảo mật, khả năng mở rộng, độ ổn định và chi phí cần tính ngay từ đầu.
- Agent chỉ có ích khi kết nối được với hệ thống và dữ liệu thật, kèm phân quyền rõ ràng cho những gì nó được đụng tới.
- Phải log và đánh giá mọi lần agent chạy, đặt mục tiêu trước khi làm, vì agent sai mà không báo lỗi.

### Cảm nhận

Mình cảm thấy vui và ý nghĩa vì anh chị đã dành thời gian và công sức để chia sẻ những kiến thức bổ ích, quan trọng cho sau này. Khi có cơ hội làm việc ở các tập đoàn, doanh nghiệp và sờ tay vào các dự án lớn, mình sẽ không còn bỡ ngỡ nhiều vì đã được học và nghe qua từ trước. Mình ấn tượng trước lượng kiến thức khổng lồ và mới lạ nhưng cũng không kém phần thú vị, giải đáp nhiều thắc mắc của mình khi mới lần đầu bập bẹ tiếp xúc với Cloud và AWS.

---

![Check-in tại sự kiện](/images/4-EventParticipated/4.5-Event5/check-in.webp)

_Check-in tại sự kiện_
