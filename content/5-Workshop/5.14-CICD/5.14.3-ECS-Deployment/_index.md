---
title: "Deploy ECS"
weight: 3
chapter: false
pre: " <b> 5.14.3. </b> "
---

1. In the backend workflow, check `btb-cluster`, service `btb-backend-service`, and container `btb-backend`.

2. The workflow retrieves the current task definition, replaces the image with the commit SHA tag, registers a revision, and updates the service.

3. In **GitHub → Actions**, open the run and inspect **Update ECS service**.

4. Open **ECS → Clusters → btb-cluster → Services → btb-backend-service** and confirm deployment completes with the new image.

5. Check target group `btb-backend-tg` is **Healthy** and request `https://bite2business.cloud/api/health`.

![Configuration screenshot](/images/5-Workshop/5.14-CICD/5.14.3-ECS-Deployment/5.14.3.png)
