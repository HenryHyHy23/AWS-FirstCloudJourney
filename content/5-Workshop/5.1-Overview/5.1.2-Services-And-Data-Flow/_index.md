---
title: "Services and Data Flow"
weight: 2
chapter: false
pre: " <b> 5.1.2. </b> "
---

## Services used

| Service | Role in the system |
| --- | --- |
| **Mắt Bão and Amazon Route 53** | Register the domain, configure nameservers, and manage DNS records. |
| **Amazon CloudFront and Amazon S3** | Deliver the frontend from a private S3 bucket through Origin Access Control (OAC) and route API requests. |
| **AWS Certificate Manager (ACM)** | Provide HTTPS certificates for CloudFront and the Application Load Balancer. |
| **Amazon VPC and Application Load Balancer (ALB)** | Configure networking, control connections, and forward requests to the backend. |
| **Amazon ECR and ECS Fargate** | Store the container image and run the Spring Boot backend. |
| **AWS IAM, Secrets Manager, and KMS** | Grant application permissions and manage sensitive configuration encrypted with KMS. |
| **Amazon Bedrock and Guardrails** | Support AI features and check input according to the configuration. |
| **Amazon EventBridge, SQS, Lambda, and SES** | Route events, process notifications, and send email. |
| **Amazon CloudWatch, SNS, and AWS WAF** | Monitor logs, metrics, and frontend performance, send alarm emails through SNS, and protect the entry points. |
| **Amazon Cognito** | Provide an Identity Pool so CloudWatch RUM can send browser data. |
| **Amazon Athena and AWS Glue Data Catalog** | Query ALB access logs in S3; Data Catalog stores table metadata for the queries. |
| **Supabase** | Store PostgreSQL data and provide user authentication. |
| **Cloudinary, Vietmap, and SePay** | Provide image, mapping, and payment services. |
| **GitHub Actions** | Automate frontend and backend builds and deployment. |

## Main data flows

### 1. Website and API access

1. A user opens the domain; DNS resolves it to CloudFront.
2. CloudFront retrieves frontend content from S3 through OAC and returns it to the browser. A CloudFront Function handles frontend page routes.
3. Requests to `/api/*` pass from the browser through CloudFront to the ALB and then to the backend on ECS Fargate.
4. The backend processes the request, accesses Supabase or external services as needed, and returns the result to the frontend.

### 2. User authentication

1. The user submits registration or sign-in information from the frontend to the backend.
2. The backend works with Supabase Auth for authentication; business data is stored in Supabase PostgreSQL.
3. Direct emails, such as OTP codes, registration results, and password resets, are sent by the backend through Amazon SES SMTP.

### 3. Search and AI

1. The frontend sends the user request to the backend.
2. The backend retrieves required application data and calls Amazon Bedrock; Guardrails checks input according to the configuration.
3. The backend processes the AI result and returns it to the frontend. The backend checks prices, stock, and business operations.

### 4. Payments and notifications

1. The customer places and pays for an order using the configured method; SePay sends a webhook to the backend for reconciliation.
2. For applicable business events, the backend records the event in an outbox and forwards it to EventBridge.
3. EventBridge routes the event to SQS; Lambda reads the queue, processes notifications, and sends email through SES according to the configured flow. The dead-letter queue holds messages that could not be processed according to the queue policy.

### 5. Monitoring and deployment

- The backend and Lambda write logs to CloudWatch; CloudWatch metrics, alarms, and RUM help monitor the system and frontend.
- The ALB writes access logs to S3; Athena queries the data using a table in Glue Data Catalog.
- GitHub Actions builds the backend, pushes the image to ECR, and updates ECS; the frontend is built, uploaded to S3, and followed by a CloudFront cache update.
