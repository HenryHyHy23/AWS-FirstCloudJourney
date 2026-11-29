---
title: "Create public and private subnets"
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

## 1. Plan the subnets

Create four subnets matching the reference configuration. Availability Zone labels can map differently across accounts; select the two zones shown as `ap-southeast-1a` and `ap-southeast-1b` in the new account.

| Subnet name                               | Availability Zone | IPv4 CIDR       |
| ----------------------------------------- | ----------------- | --------------- |
| `btb-vpc-subnet-public1-ap-southeast-1a`  | `ap-southeast-1a` | `10.0.0.0/20`   |
| `btb-vpc-subnet-public2-ap-southeast-1b`  | `ap-southeast-1b` | `10.0.16.0/20`  |
| `btb-vpc-subnet-private1-ap-southeast-1a` | `ap-southeast-1a` | `10.0.128.0/20` |
| `btb-vpc-subnet-private2-ap-southeast-1b` | `ap-southeast-1b` | `10.0.144.0/20` |

## 2. Create the subnets

1. In the VPC Console, select **Subnets → Create subnet**.
2. Under **VPC ID**, choose `btb-vpc-vpc`.
3. Enter each subnet name, Availability Zone, and IPv4 CIDR from the table; use **Add new subnet** or create them individually.
4. Choose **Create subnet** and verify all four subnets are **Available**.

![Subnet list](/images/5-Workshop/5.4-VPC/5.4.2-Public-Private-Subnets/5.4.2.png)
