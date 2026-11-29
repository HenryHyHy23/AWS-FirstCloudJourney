---
title: "Create VPC and CIDR"
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

## 1. Create the VPC

1. Sign in to the AWS Console and select **Asia Pacific (Singapore)** — `ap-southeast-1`.
2. Open **VPC → Your VPCs → Create VPC**.
3. Under **Resources to create**, choose **VPC only** and enter:

   | Setting | Value |
   | --- | --- |
   | Name tag | `btb-vpc-vpc` |
   | IPv4 CIDR | **IPv4 CIDR manual input**, `10.0.0.0/16` |
   | IPv6 CIDR | **No IPv6 CIDR block** |
   | Tenancy | **Default** |

4. Choose **Create VPC**.

![Create the VPC](/images/5-Workshop/5.4-VPC/5.4.1-VPC-And-CIDR/5.4.1-step-1.png)

## 2. Configure DNS

1. In **Your VPCs**, select `btb-vpc-vpc` → **Actions → Edit VPC settings**.
2. Enable **DNS resolution** and **DNS hostnames**, then choose **Save**.
3. Confirm the VPC is **Available**, its CIDR is `10.0.0.0/16`, and both DNS settings are enabled.

![VPC DNS settings](/images/5-Workshop/5.4-VPC/5.4.1-VPC-And-CIDR/5.4.1-step-2.png)

The next section creates subnets in this VPC.
