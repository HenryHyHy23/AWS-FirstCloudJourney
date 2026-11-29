---
title: "IAM and Secrets Manager"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

## Objective

Create IAM roles for ECS and prepare configuration and secrets for the backend to connect to the workshop database and services.

## Sections

1. [5.5.1 ECS execution role](./5.5.1-ecs-execution-role/): permissions to start containers and read secrets.
2. [5.5.2 ECS task role](./5.5.2-ecs-task-role/): permissions for the application to call AWS APIs.
3. [5.5.3 Secrets Manager](./5.5.3-secrets-manager/): create the backend secret.
4. [5.5.4 Application configuration](./5.5.4-application-configuration/): prepare environment variables and the Supabase connection.
5. [5.5.5 Service permissions](./5.5.5-service-permissions/): prepare Bedrock, event, and monitoring permissions.
