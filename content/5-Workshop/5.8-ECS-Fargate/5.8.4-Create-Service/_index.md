---
title: "Create the ECS service"
weight: 4
chapter: false
pre: " <b> 5.8.4. </b> "
---

## Create the service

1. Open **Amazon ECS → Clusters → btb-cluster → Services → Create**.
2. Under **Compute options / Capacity provider strategy**, use **FARGATE**, platform version **LATEST**.
3. Under **Deployment configuration**, select application type **Service**, task definition family `btb-backend`, and the new revision.
4. Enter service name `btb-backend-service`, desired tasks `1`, and deployment type **Rolling update**.
5. In deployment options, set minimum healthy percent `100`, maximum percent `200`, enable **deployment circuit breaker** and **rollback**.
6. Do not choose **Create** yet: configure networking and load balancing according to 5.8.5 on the same screen, then review and create the service.

![ECS service configuration](/images/5-Workshop/5.8-ECS-Fargate/5.8.4-Create-Service/5.8.4.png)
