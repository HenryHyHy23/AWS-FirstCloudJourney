---
title: "S3 Gateway VPC Endpoint"
weight: 5
chapter: false
pre: " <b> 5.4.5. </b> "
---

## 1. Create the endpoint

1. In the VPC Console in **Asia Pacific (Singapore)**, choose **Endpoints → Create endpoint**.
2. Enter a name to identify the endpoint, for example `btb-vpc-vpce-s3`. Select the AWS services category and search for `com.amazonaws.ap-southeast-1.s3` with type **Gateway**.
3. Select VPC `btb-vpc-vpc`.
4. Under **Route tables**, select the two private tables `btb-vpc-rtb-private1-ap-southeast-1a` and `btb-vpc-rtb-private2-ap-southeast-1b`, matching the reference configuration.
5. Choose an endpoint policy appropriate for the environment's S3 access; if using **Full access**, actual access still depends on IAM and bucket policies. Review the configuration and choose **Create endpoint**.

![Create the S3 Gateway Endpoint](/images/5-Workshop/5.4-VPC/5.4.5-S3-Gateway-Endpoint/5.4.5.png)

## 2. Check routes

1. Wait for the endpoint to become **Available**.
2. Open each private route table and select the **Routes** tab.
3. Confirm AWS added a route to the S3 prefix list with the new endpoint as target. Keep the `10.0.0.0/16 → local` route.

The gateway endpoint provides S3 access to resources using the selected route tables. It does not provide general Internet access; the ECS service currently uses public subnets and public IPs.
