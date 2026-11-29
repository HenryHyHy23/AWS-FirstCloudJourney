---
title: "CloudFront and DNS"
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

## Objective

Deliver the frontend from S3 through CloudFront, forward API requests to the ALB, and configure HTTPS and DNS.

## Sections

1. [5.10.1 ACM certificate for CloudFront](./5.10.1-acm-certificate-for-cloudfront/)
2. [5.10.2 Origins and OAC](./5.10.2-origins-and-oac/)
3. [5.10.3 Cache and origin request policies](./5.10.3-cache-and-origin-policies/)
4. [5.10.4 API behavior](./5.10.4-api-behavior/)
5. [5.10.5 SPA rewrite function](./5.10.5-spa-rewrite-function/)
6. [5.10.6 Route 53 records](./5.10.6-route53-records/)
7. [5.10.7 Validate the distribution](./5.10.7-distribution-validation/)

Request flow: users → CloudFront → S3 for the frontend; `/api/*` requests → CloudFront → ALB → ECS. Use the domain and bucket configured in the preceding sections.
