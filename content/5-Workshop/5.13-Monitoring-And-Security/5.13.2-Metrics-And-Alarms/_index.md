---
title: "Metrics and alarms"
weight: 2
chapter: false
pre: " <b> 5.13.2. </b> "
---

## 1. View metrics

1. Open **CloudWatch → Metrics → All metrics** in Singapore.

2. Select **ECS → ClusterName, ServiceName → btb-cluster / btb-backend-service** to view `CPUUtilization` and `MemoryUtilization`.

![ECS service CPU and memory](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.2-Metrics-And-Alarms/5.13.2-step-1.png)

3. Select **ApplicationELB → Per AppELB Metrics → btb-backend-alb** to view `RequestCount`, `TargetResponseTime`, `HTTPCode_ELB_5XX_Count` (not shown when no ALB errors have been recorded), and `HTTPCode_Target_5XX_Count`.

![ALB metrics](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.2-Metrics-And-Alarms/5.13.2-step-2.png)

## 2. Create alarms

1. Open **CloudWatch → Alarms → All alarms → Create alarm** and select the ECS service CPU metric.

2. Select **Average**, period `5 minutes`, condition **Greater than 85**, and `2` evaluation periods.

3. Under **Notification**, create or select an SNS topic and add an email recipient; confirm the subscription in email. Name the alarm `btb-backend-high-cpu` and create it.

4. Repeat for memory: `btb-backend-high-memory`, threshold `85`, period `5 minutes`, evaluation `2`.

5. Create `btb-backend-alb-5xx` and `btb-backend-target-5xx` using the two 5XX metrics, **Sum**, period `5 minutes`, threshold `5`, condition greater than or equal, and `1` evaluation period. Select the same SNS topic.

6. Check alarm states and confirm delivery with an SNS test notification.

![Alarm list](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.2-Metrics-And-Alarms/5.13.2-step-3.png)
