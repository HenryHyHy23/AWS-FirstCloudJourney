---
title: "Event 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch: Buổi MEET UP

### Thông tin sự kiện

| Mục          | Thông tin                                         |
| ------------ | ------------------------------------------------- |
| Ngày tổ chức | 24/10/2026                                        |
| Thời gian    | 09:00–12:00 (UTC+7)                               |
| Địa điểm     | Tầng 26, Bitexco Financial Tower, TP. Hồ Chí Minh |
| Vai trò      | Người tham dự                                     |

### Mục tiêu

Tìm hiểu AI agent, chia sẻ tài nguyên và kiểm tra bảo mật trên AWS.

### Diễn giả tiêu biểu

- **Kiệt Trần** – AI Engineer, Revve AI.
- **Long Huỳnh** – DevSecOps, Styl Solution.
- **Thịnh Nguyễn** – Styl Solution.
- **Xuân An** – Leader AWS Student Builder Group HCMUTE.
- **Khoa Kiều** – Tech Lead ACB.
- **Nghi Danh** – AWS Community Builder.

### Nội dung chính

#### Session 1: Hear, Think, Speak – Voice AI tiếng Việt

- Demo AI gọi phỏng vấn Cloud Engineer bằng tiếng Việt khoảng 3 phút, sau đó có transcript, tóm tắt và điểm đánh giá.
- Quy trình: chào hỏi → kinh nghiệm → hai câu hỏi kỹ thuật → câu hỏi của ứng viên → kết thúc.
- Luồng xử lý STT → LLM → TTS cần xử lý tốt tiếng Việt, ngắt lời, độ trễ và kiểm tra nội dung trước khi phát giọng nói.

#### Session 2: AWS Resource Access Manager

- Chia sẻ subnet, Transit Gateway và Resolver rules giữa các account để dùng chung hạ tầng.
- Owner quản lý tài nguyên; RAM permissions, IAM và SCP kiểm soát quyền sử dụng.
- Hữu ích với doanh nghiệp có nhiều team/account và cần quản lý mạng tập trung.

#### Session 3: AWS Continuum / Security Agent

- Review thiết kế, Terraform/code và PR/MR trên GitHub/GitLab; comment tại dòng lỗi và đề xuất bản vá.
- Pentest SIT/UAT bằng tài khoản thử, kiểm tra chuỗi lỗ hổng và trả về attack graph, bằng chứng. Sửa xong cần kiểm thử lại.
- Cần chú ý luồng đăng nhập, ngữ cảnh nghiệp vụ và task-hours khi chạy kiểm tra.

#### Session 4: Amazon Bedrock AgentCore

- Runtime hỗ trợ chạy agent trong MicroVM cách ly theo session; quản lý version và endpoint DEV/PROD.
- Memory lưu lịch sử tương tác (STM) và trích xuất thông tin dài hạn (LTM) ở nền để dùng qua nhiều phiên.
- Các strategy gồm Summary (tóm tắt), User Preferences (sở thích), Semantic (kiến thức) và Episodic (cách xử lý nhiệm vụ).

#### Session 5: Kiro Crew

- Agent hỗ trợ review code, kiểm tra hệ thống 24/7. Demo thu thập dữ liệu việc làm và tạo biểu đồ dạng Artifacts ngay trong chat.
- Auto Compact rút gọn context; Break down context giúp xem lượng token từng phần. Memory cũ cần được dọn để kiểm soát mức dùng.
- Giới hạn quyền để agent không tự ý xóa hạ tầng hoặc làm lộ secret/credential.

### Bài học rút ra

- **Voice AI cần nhiều hơn một model tốt:** luồng STT → LLM → TTS phải xử lý tốt tiếng Việt, ngắt lời và độ trễ, đồng thời kiểm tra nội dung trước khi phát ra giọng nói.
- **Dùng chung hạ tầng có kiểm soát:** AWS RAM giúp nhiều account dùng chung subnet, Transit Gateway mà không phải tạo lại, nhưng quyền vẫn phải được quản lý chặt bằng RAM permissions, IAM và SCP.
- **Bảo mật nên đi cùng quá trình phát triển:** review code, PR và pentest sớm ở môi trường SIT/UAT; sửa lỗi xong phải kiểm thử lại chứ không xem như đã xong.
- **Quản lý context và memory:** tách bộ nhớ ngắn hạn và dài hạn, rút gọn context và dọn memory cũ để agent giữ đúng thông tin, tránh tốn token.
- **Giới hạn quyền của agent:** chỉ cấp đúng quyền cần thiết, kiểm tra đầu ra và không để agent tự ý xóa hạ tầng hay làm lộ secret, credential.

### Cảm nhận

Mình cảm thấy buổi MEET UP lần này rất thú vị vì nội dung đi từ AI, mạng cho tới bảo mật, giúp mình thấy được nhiều mảng khác nhau trên AWS. Mình ấn tượng nhất với demo AI phỏng vấn bằng tiếng Việt, vì không nghĩ AI có thể nói chuyện tự nhiên và chấm điểm ứng viên như vậy. Phần mình thích nhất là Q&A của Kiro Crew vì anh chị nói thẳng vào những vấn đề thực tế như token, memory và quyền của agent, đúng những thắc mắc mình gặp khi làm tính năng AI cho dự án của nhóm. Sau buổi này mình hiểu rõ hơn rằng làm agent không chỉ là cho nó chạy được mà còn phải kiểm soát chi phí và an toàn. Mình cảm ơn các anh chị diễn giả đã dành thời gian chia sẻ những kiến thức bổ ích này.

---

![Đã Check in tại sự kiện](/images/4-EventParticipated/4.3-Event3/check-in.png)

_Đã Check in tại sự kiện_
