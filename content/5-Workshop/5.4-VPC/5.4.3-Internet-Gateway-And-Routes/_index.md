---
title: "Internet Gateway and route tables"
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
---

## 1. Create an Internet Gateway

1. In the VPC Console, choose **Internet gateways → Create internet gateway**.
2. Name it `btb-vpc-igw` and choose **Create internet gateway**.
3. Select the gateway → **Actions → Attach to VPC**; choose `btb-vpc-vpc` and confirm.

![Create and attach the Internet Gateway](/images/5-Workshop/5.4-VPC/5.4.3-Internet-Gateways-And-Routes/5.4.3-step-1.png)

## 2. Configure the public route table

1. Choose **Route tables → Create route table**; name it `btb-vpc-rtb-public`, select `btb-vpc-vpc`, and create it.
2. Select the route table → **Routes → Edit routes → Add route**. Enter destination `0.0.0.0/0`, choose the new Internet Gateway as target, and save. Keep the `10.0.0.0/16 → local` route.
3. Under **Subnet associations → Edit subnet associations**, select both public subnets and save.

![Public route table](/images/5-Workshop/5.4-VPC/5.4.3-Internet-Gateways-And-Routes/5.4.3-step-2.png)

## 3. Configure the private route tables

1. Create two route tables in the same VPC: `btb-vpc-rtb-private1-ap-southeast-1a` and `btb-vpc-rtb-private2-ap-southeast-1b`.
2. Associate private subnet 1 with private route table 1, and private subnet 2 with private route table 2 using **Subnet associations**.
3. Confirm each table keeps its local route. Do not add `0.0.0.0/0` to the Internet Gateway for the private tables; the S3 endpoint will add a separate route in section 5.4.5.

![Associate private subnets](/images/5-Workshop/5.4-VPC/5.4.3-Internet-Gateways-And-Routes/5.4.3-step-3.png)

The reference configuration has no active NAT Gateway. A public route and public IP must still be combined with appropriate security groups for connectivity.
