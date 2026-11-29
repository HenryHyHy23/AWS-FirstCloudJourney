---
title: "Amazon VPC"
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## Objective

Create the workshop network infrastructure so the Application Load Balancer and backend on ECS Fargate can connect according to the Bite to Business architecture.

## Network architecture

The reference environment uses a VPC in **Asia Pacific (Singapore) — `ap-southeast-1`**, with CIDR `10.0.0.0/16`. It has two public and two private subnets across two Availability Zones. The ALB and ECS service use the public subnets; ECS tasks are assigned public IPs. Routes, security groups, and access are configured in the individual steps.

The reference system also has an **S3 Gateway VPC Endpoint**.

## Sections

1. [5.4.1 VPC and CIDR](./5.4.1-vpc-and-cidr/)
2. [5.4.2 Public and private subnets](./5.4.2-public-private-subnets/)
3. [5.4.3 Internet Gateway and routes](./5.4.3-internet-gateway-and-routes/)
4. [5.4.4 Security groups](./5.4.4-security-groups/)
5. [5.4.5 S3 Gateway VPC Endpoint](./5.4.5-s3-gateway-endpoint/)

After this section, the VPC and network components will be used to create the ALB and ECS service.
