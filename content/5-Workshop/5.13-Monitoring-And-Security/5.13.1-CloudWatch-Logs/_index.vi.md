---
title: "CloudWatch Logs"
weight: 1
chapter: false
pre: " <b> 5.13.1. </b> "
---

1. Chọn region `ap-southeast-1`, mở **CloudWatch → Logs → Log groups**.

2. Mở `/ecs/btb-backend`. Nếu chưa có, chọn **Create log group**, nhập tên và tạo.

3. Chọn **Actions → Edit retention setting**, đặt **14 days** và lưu.

4. Mở **ECS → Task definitions → btb-backend**, kiểm tra log driver `awslogs`, group `/ecs/btb-backend`, region `ap-southeast-1`, stream prefix `ecs`.

5. Tại log group, mở log stream mới nhất để kiểm tra thông báo khởi động và request.

(Đã làm ở 5.13.1)

{{% notice info %}}
**Kết quả mong đợi (minh họa)**

```text
CloudWatch → Log groups → /ecs/btb-backend
Retention:      14 days
Log streams:    ecs/btb-backend/<task-id>

INFO  Started GenerateUiBeApplication in <x> seconds
INFO  Tomcat started on port 8080 (http) with context path '/'
```
{{% /notice %}}
