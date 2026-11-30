---
title: "Proposal"
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Bite to Business

### 1. Problem / Solution Overview

Our team is building **Bite to Business** as part of the AWS First Cloud Journey internship program: a food e-commerce website for business customers (restaurants, hotels, catering) and individuals. It supports the flow of browsing products → creating a quote → customer confirmation → QR payment through SePay → delivery.

Its key feature is **Generative UI**: the interface adapts to each customer's intent and habits. The backend calls **Amazon Bedrock (Amazon Nova Pro)**, uses **Bedrock Guardrails** to check content, and generates **A2UI** interfaces from the team's component catalog. The application uses React, Spring Boot, and Supabase PostgreSQL, runs on **AWS** in Singapore (`ap-southeast-1`), and is deployed automatically with GitHub Actions.

**Solution approach:**

- **Personalized interface:** The AI picks layouts from the component catalog, such as a table for bulk purchases or a reorder list for returning customers. A habit profile is built from customer interactions.
- **Two-layer validation:** The backend validates A2UI messages before sending them; the frontend only renders components in the catalog.
- **Backend-controlled transactions:** Prices, promotions, VAT, inventory, and permissions are always checked by the backend. After confirmation, stock is held for up to 6 hours, and payment is updated only after a valid SePay webhook.
- **Fallback when AI fails:** Return to the base UI and keep drafts so customers can continue.

### 2. Objectives & Scope

#### Objectives

- **Faster purchasing:** Customers say what they need, and the interface arranges the right information instead of making them search and filter.
- **Correct data:** Prices, inventory, and order status come from the backend; the AI never invents numbers.
- **One connected workflow:** Quotes, payment, warehouse, and delivery run on one system for 5 roles, with web and email notifications.
- **Safe, automated operations:** WAF, Secrets Manager, CI/CD without long-lived access keys, auto scaling, monitoring, and email alerts when something goes wrong.
- **Controlled cost:** About 103 USD per month for infrastructure at MVP scale (1 task), with AI call limits and budget alerts.
- **Measurable impact:** Compare the fixed and personalized interfaces by task completion time, interaction count, and error rate.

#### Scope

**In scope:** a bilingual (Vietnamese/English) website for 5 roles, running on AWS Singapore.

| Role | Main functions |
| --- | --- |
| **Customer** | Register (approved by Admin), create quotes, use coupons, split packages across delivery addresses, confirm and pay by QR, track orders, reorder, request new products, return packages within 24 hours, request refunds, review products, use the AI assistant |
| **E-commerce Executive** | Manage products, categories, brands, prices, and VAT; create promotions and coupons; monitor quotes; moderate reviews; handle refunds; view the business dashboard |
| **Logistics Staff** | Receive stock, adjust inventory, manage warehouse products and distributors, respond to customers' new product requests |
| **Delivery Staff** | Set availability, claim packages to deliver, view delivery routes on the map, confirm delivery |
| **Admin** | Approve customer registrations, create staff accounts, resolve SePay transactions that need reconciliation, handle package returns, monitor the system |

**Out of scope:** a mobile app, card or e-wallet payments other than SePay, multi-region deployment, and letting the AI place orders or pay on the customer's behalf.

### 3. Problems to Solve

B2B buyers have different tasks: finding ingredients, comparing quantity-based prices, reordering familiar products, or splitting items across delivery addresses.

- **A fixed interface** forces buyers to search, filter, and switch pages repeatedly.
- **AI-generated interfaces** must show correct data, respect permissions, and keep context when the customer changes the request.
- **Slow or failed AI responses** must not interrupt purchasing.
- **Scattered operations:** when quotes, payments, warehouse, and delivery live in different places, it is hard to reconcile payments and track each package to the right address.

### 4. Preliminary Solution Architecture

![AWS architecture diagram for Bite to Business](/images/2-Proposal/B2B-AWS-Architecture.webp)

**Request flow:** User → CloudFront (+ WAF) → S3 (web) or `/api/*` → ALB (+ WAF) → ECS Fargate. Only the SePay webhook goes directly to the ALB.

#### AWS Services Used

- **Amazon Route 53:** Manages the domain.
- **AWS Certificate Manager:** Issues HTTPS certificates.
- **Amazon CloudFront:** Single entry point for the web and API; delivers the frontend.
- **AWS WAF:** Filters bad requests and rate-limits login, OTP, AI, and the API.
- **Amazon S3:** Stores the frontend build and ALB logs.
- **Elastic Load Balancing (ALB):** Routes API requests to the backend.
- **Amazon ECS (Fargate) + Application Auto Scaling:** Runs the Spring Boot backend and scales between 1 and 3 tasks.
- **Amazon ECR:** Stores the backend Docker image.
- **Amazon VPC:** Network across 2 AZs and an S3 Gateway Endpoint.
- **AWS Secrets Manager:** Stores the database password and integration keys.
- **AWS KMS:** Encrypts the secrets stored in Secrets Manager.
- **AWS IAM:** Least-privilege access for tasks, Lambda, and GitHub Actions (OIDC).
- **Amazon Bedrock:** Nova Pro model and Guardrails for Generative UI.
- **Amazon EventBridge, Amazon SQS, AWS Lambda:** Process business events and asynchronous notifications.
- **Amazon SES:** Sends emails to customers and staff.
- **Amazon CloudWatch:** Logs, alarms, RUM, and metrics for the Admin dashboard.
- **Amazon Cognito:** Identity Pool so CloudWatch RUM can send data.
- **Amazon SNS:** Sends system alerts by email.
- **Amazon Athena:** Queries ALB logs.
- **AWS Budgets:** Tracks monthly cost.

Outside AWS: Supabase (PostgreSQL + Auth), SePay (payments), Cloudinary (images), Vietmap (maps), GitHub Actions (CI/CD).

#### Component Design

- **Access and protection layer:** Route 53, CloudFront, WAF, and ACM receive every request and block bad traffic.
- **Frontend layer:** React served from S3 through CloudFront, including the base UI, the AI assistant, and the A2UI runtime.
- **Application layer:** Spring Boot on ECS Fargate behind the ALB, handling business logic, authorization, and AI orchestration.
- **AI layer:** Bedrock (Nova Pro) and Guardrails, with business tools and the A2UI validator.
- **Data layer:** Supabase PostgreSQL and Supabase Auth.
- **Event and notification layer:** Outbox → EventBridge/SQS → Lambda → SES and web notifications.
- **Monitoring layer:** CloudWatch, SNS, Athena, Budgets, and the Admin monitoring dashboard.

#### AI Pipeline

1. **Authentication and quota:** Only signed-in Customers can use AI, up to 50 requests per hour.
2. **Guardrails:** Bedrock Guardrails checks the customer's message; blocked content gets a refusal and the model is not called.
3. **Intent detection:** Nova Pro identifies what the customer wants (search, compare, reorder…) and extracts the needed details.
4. **Real data:** The backend calls the product search, page data, or reorder tool, together with the customer's habit profile. Prices and stock are bound into the UI by the backend; the model only sees names and result counts.
5. **UI generation:** Nova Pro builds an A2UI layout from the component catalog.
6. **Validation:** The backend checks components, properties, and allowed actions, and does not let the model write money amounts. If validation fails, it retries once, then falls back to a default layout.
7. **Rendering:** The result is streamed (SSE) to the frontend and rendered with registered components. Out-of-scope questions get a text answer.

#### Technology Stack

| Category | Technologies |
| --- | --- |
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS, TanStack Query, Zustand, i18next (Vietnamese/English) |
| **Backend** | Java 21, Spring Boot 4.1, Spring Security, JPA, Flyway |
| **Data and authentication** | Supabase PostgreSQL, Supabase Auth (JWT) |
| **AI and Generative UI** | Amazon Bedrock (Nova Pro), Bedrock Guardrails, A2UI |
| **AWS infrastructure** | Route 53, CloudFront, ACM, WAF, S3, ALB, ECS Fargate, ECR, Secrets Manager |
| **Events and email** | EventBridge, SQS, Lambda, SES |
| **Monitoring** | CloudWatch (Logs, Alarms, RUM), SNS, Athena, AWS Budgets |
| **CI/CD** | Docker, GitHub Actions + OIDC |
| **External integrations** | SePay, Cloudinary, Vietmap |

### 5. Implementation Plan & Timeline

#### Phases

1. **Requirements and database** – Completed
2. **UI design and repository** – Completed
3. **API, interface, and role-based access** – Completed
4. **AWS infrastructure and CI/CD** – Completed
5. **SePay, Vietmap, Cloudinary, Bedrock, and Generative UI integration** – Completed
6. **Testing, cost optimization, and Generative UI evaluation** – Completed

#### Timeline

| Period | Activities | Deliverables |
| --- | --- | --- |
| **Sep 18–23** | Finalize the idea, write requirements, create repositories | Frontend/backend repositories, requirements document |
| **Sep 25–Oct 7** | Design the database and interface | Schema and first Flyway migration, Figma design |
| **Oct 9–21** | Build business APIs, sign-in, and delivery; try Bedrock and A2UI | Core APIs for each role, Supabase Auth authentication |
| **Oct 23–28** | Quotes, orders, SePay payment | Working quote → QR payment flow |
| **Oct 30–Nov 4** | Localization, Docker packaging | Vietnamese/English UI, backend Docker image |
| **Nov 6–11** | AWS deployment and CI/CD; notifications through SQS, Lambda, SES | Website running on AWS, GitHub Actions pipeline, CloudWatch RUM |
| **Nov 13–18** | Finish Generative UI, SePay reconciliation, monitoring dashboard, put the API behind CloudFront | AI assistant and AI-built pages, UI habit profile |
| **Nov 20–30** | Testing, Generative UI evaluation, documentation, and workshop | Comparison results, deployment guide, demo |

### 6. Budget & Cost Estimation

**AWS Pricing Calculator:** [https://calculator.aws/#/estimate?id=39d69f5f5eca70b42c6d1d4c5ace9364e1d73e26](https://calculator.aws/#/estimate?id=39d69f5f5eca70b42c6d1d4c5ace9364e1d73e26) — **102.97 USD/month**, **1,235.64 USD/12 months**, no upfront cost.

Estimate for the Singapore Region (`ap-southeast-1`), November 2026, assuming 730 hours per month, excluding taxes and services outside AWS.

| Service | Assumption | 1 task (USD/month) | 3 tasks (USD/month) |
| --- | --- | ---: | ---: |
| ECS Fargate | 0.5 vCPU / 2 GB per task, running 24/7 | 26.52 | 79.57 |
| Application Load Balancer | 1 ALB, about 1 LCU | 24.24 | 24.24 |
| Public IPv4 | 2 addresses for the ALB and 1 per task | 10.95 | 18.25 |
| AWS WAF | 2 web ACLs, 10 rules, 1 million requests | 20.60 | 20.60 |
| Amazon Bedrock (Nova Pro) | about 1,800 calls, 3,000 input + 800 output tokens | 12.05 | 12.05 |
| Amazon CloudWatch | Logs, alarms, RUM, GetMetricData | 3.54 | 3.54 |
| Amazon CloudFront | 10 GB, 1 million HTTPS requests | 1.87 | 1.87 |
| Amazon EventBridge | Custom events and archive | 1.00 | 1.00 |
| Amazon Route 53 | 1 hosted zone | 0.90 | 0.90 |
| AWS Secrets Manager | 1 secret | 0.45 | 0.45 |
| Amazon SQS | 1 million requests | 0.40 | 0.40 |
| Amazon SES | 2,000 emails | 0.20 | 0.20 |
| Amazon S3 | 2 GB | 0.14 | 0.14 |
| Amazon ECR | 1 GB of images | 0.10 | 0.10 |
| Amazon Athena | ALB log queries | 0.01 | 0.01 |
| AWS Lambda, Amazon SNS | Within free usage | 0.00 | 0.00 |
| **Total / month** | | **~ 102.97** | **~ 163.32** |

- **AI cost:** about 0.0067 USD per Nova Pro call, or about 6.7 USD per 1,000 calls. Guardrails are billed separately.
- **Cost optimization:** no NAT Gateway (saving about 43 USD/month), 0.5 vCPU / 2 GB tasks, 14-day log retention, a cap of 3 tasks and 50 AI requests per hour; tracked with AWS Budgets and email alerts.

### 7. Risks & Mitigation

| Risk | Level | Description | Mitigation |
| --- | --- | --- | --- |
| **Data security** | High | Customer data leaks, spoofed payment webhooks, prompt injection into the AI | All traffic goes through CloudFront and WAF; the ALB only accepts requests from CloudFront; secrets live in Secrets Manager; the SePay webhook signature is verified; the AI only receives permission-scoped data and is checked by Guardrails. |
| **Cost overruns** | Medium | AI abuse or attacks increase tasks and model calls | A maximum of 3 tasks, 50 AI requests per hour per customer, WAF rate limits, AWS Budgets, and alarms through SNS. |
| **AI disruption** | Medium | Slow model, stream cut after 60 seconds of silence, malformed AI output | A 150-second stream timeout, A2UI validation with one retry, and fallback to the base UI. |
| **External dependencies** | Medium | Outages at Supabase, SePay, Vietmap, or Cloudinary | Timeouts, retries, scheduled payment reconciliation, and clear error messages for users. |
