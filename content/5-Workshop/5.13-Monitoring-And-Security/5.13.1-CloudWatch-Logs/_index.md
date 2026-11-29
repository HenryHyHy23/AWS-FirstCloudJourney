---
title: "CloudWatch Logs"
weight: 1
chapter: false
pre: " <b> 5.13.1. </b> "
---

1. Select `ap-southeast-1` and open **CloudWatch → Logs → Log groups**.

2. Open `/ecs/btb-backend`. If absent, choose **Create log group**, enter the name, and create it.

3. Choose **Actions → Edit retention setting**, set **14 days**, and save.

4. Open **ECS → Task definitions → btb-backend** and check log driver `awslogs`, group `/ecs/btb-backend`, region `ap-southeast-1`, and stream prefix `ecs`.

5. Open the latest log stream to inspect startup messages and requests.

(Already completed in 5.13.1)

{{% notice info %}}
**Expected result (demo)**

```text
CloudWatch → Log groups → /ecs/btb-backend
Retention:      14 days
Log streams:    ecs/btb-backend/<task-id>

INFO  Started GenerateUiBeApplication in <x> seconds
INFO  Tomcat started on port 8080 (http) with context path '/'
```
{{% /notice %}}
