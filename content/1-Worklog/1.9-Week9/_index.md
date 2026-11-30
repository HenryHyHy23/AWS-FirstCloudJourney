---
title: "Week 9 Work Report"
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

- Continue working on the final project.
- Prepare for the Coursera exam and review container deployment on AWS.

### Tasks to be carried out this week:

| Day | Task                    | Start Date | Completion Date | Resources |
| --- | ----------------------- | ---------- | --------------- | --------- |
| 1 | **Amazon Lightsail Containers** <br> - Review how to deploy a public NGINX image, then build and push a custom image from CloudShell. Check the new deployment on the HTTPS endpoint. <br> - **Coursera:** Review course material for the exam. <br> - **Final project:** Create the ECR repository, write the backend Dockerfile, then build and push the first image. | 09/11/2026 | 09/11/2026 | [Module 5 - 1: Amazon Lightsail Containers](https://000046.awsfcaj.com/) |
| 2 | **Getting started with Amazon EKS** <br> - Distinguish the Kubernetes control plane from worker nodes. Review cluster setup with `eksctl`, deployment and service checks with `kubectl`, and the roles of readiness and liveness probes. <br> - **Coursera:** Review course material for the exam. <br> - **Final project:** Store the database URL and integration keys in Secrets Manager; create the ECS task execution role and task role with least privilege. | 10/11/2026 | 10/11/2026 | [Module 5 - 2: Getting Started with Amazon EKS](https://000126.awsfcaj.com/) |
| 3 | **CI/CD with AWS CodePipeline** <br> - Review source, build, test, and deploy stages. Follow artifacts between stages and use execution history and build logs to locate a failed action. <br> - **Coursera:** Review course material for the exam. | 11/11/2026 | 11/11/2026 | [Module 5 - 3: CI/CD with CodePipeline](https://000152.awsfcaj.com/) |
| 4 | **Containerizing the Mythical Mysfits monolith** <br> - Review how the Dockerfile packages the app and its dependencies. Build and verify the image locally before pushing it to Amazon ECR. <br> - **Coursera:** Review course material for the exam. <br> - **Final project:** Create the ECS cluster, task definition and Fargate service for the Spring Boot backend; check CloudWatch logs on first start. | 12/11/2026 | 12/11/2026 | [Module 5 - 4: Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/) |
| 5 | **Deploying microservices with ECS and Fargate** <br> - Review ECS task definitions, ECS services, and ALB target groups. Separate a feature into its own container and verify target health and routing after updating the services. <br> - **Coursera:** Review course material for the exam. <br> - **Final project:** Create the Application Load Balancer and target group with the /api/health check; register the Fargate service behind it. | 13/11/2026 | 13/11/2026 | [Module 5 - 4: Monolith to Microservices with Docker and AWS Fargate (continued)](https://000067.awsfcaj.com/) |
| 6 | **CI/CD on Amazon EKS with CodePipeline and GitHub** <br> - Review how GitHub changes trigger the pipeline and how CodeBuild connects to the EKS deployment. Distinguish AWS service roles from Kubernetes RBAC and check the rollout. <br> - **Coursera:** Review course material for the exam. | 14/11/2026 | 14/11/2026 | [Module 5 - 5: CI/CD on EKS with CodePipeline and GitHub](https://000062.awsfcaj.com/) |

### Week 9 Achievements:

- Reviewed container deployment on Lightsail, ECS/Fargate, and EKS and the CI/CD stages in CodePipeline.
- Finished reviewing container and CI/CD theory for the Coursera exam.
- The backend was packaged with Docker, pushed to ECR, and running on ECS Fargate behind the ALB, with the `/api/health` check passing.
- **Final project progress: about 40%**: completed ECR, Secrets Manager, task IAM roles, the ECS cluster/service, and the ALB.
