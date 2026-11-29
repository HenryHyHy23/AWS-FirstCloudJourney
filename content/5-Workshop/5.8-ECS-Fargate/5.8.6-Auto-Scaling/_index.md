---
title: "ECS Service Auto Scaling"
weight: 6
chapter: false
pre: " <b> 5.8.6. </b> "
---

## Configure scaling

1. Open **ECS → Clusters → btb-cluster → Services → btb-backend-service** and choose **Update service**.
2. Under **Service auto scaling**, enable desired count scaling. Set minimum tasks to `1` and maximum tasks to `3`.
3. Create a **Target tracking scaling policy** named `btb-cpu-60`; select metric **ECSServiceAverageCPUUtilization** and target value `60` (%).
4. Set **Scale-out cooldown** to `180` seconds and **Scale-in cooldown** to `300` seconds; keep scale-in enabled.
5. Review and save the update. Check the policy and the two CloudWatch alarms managed by target tracking.

![ECS auto scaling configuration](/images/5-Workshop/5.8-ECS-Fargate/5.8.6-Auto-Scaling/5.8.6.png)
