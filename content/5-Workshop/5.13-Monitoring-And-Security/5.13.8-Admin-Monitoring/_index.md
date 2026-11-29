---
title: "Admin monitoring"
weight: 8
chapter: false
pre: " <b> 5.13.8. </b> "
---

1. In IAM role `btb-backend-bedrock-role`, complete `btb-cloudwatch-read-metrics` and `btb-admin-monitoring-read-logs` using 5.5.5 and the workshop resource ARNs.

2. Open ECS task definition `btb-backend` and create a revision. Set `MONITORING_ECS_CLUSTER=btb-cluster`, `MONITORING_ECS_SERVICE=btb-backend-service`, `MONITORING_RUM_APP=btb-frontend-performance`, and `MONITORING_LOG_GROUP=/ecs/btb-backend`.

3. Set `MONITORING_ALB_DIMENSION=app/btb-backend-alb/5ff902c612d085b3` and `MONITORING_ATHENA_OUTPUT=s3://btb-alb-logs-357646930356-ap-southeast-1-an/athena-results/admin-monitoring/`.

4. Deploy the revision, sign in as admin, and compare system monitoring request counts, errors, latency, and frontend events with CloudWatch and Athena.

![Configuration screenshot](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.8-Admin-Monitoring/5.13.8.png)
