---
title: "Amazon VPC"
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## Mục tiêu

Tạo hạ tầng mạng cho môi trường workshop để Application Load Balancer và backend trên ECS Fargate có thể kết nối theo kiến trúc Bite to Business.

## Kiến trúc mạng

Môi trường tham chiếu sử dụng VPC tại **Asia Pacific (Singapore) — `ap-southeast-1`**, với CIDR `10.0.0.0/16`. VPC có hai public subnet và hai private subnet trên hai Availability Zone. ALB và ECS service sử dụng các public subnet; ECS task được gán public IP. Route, security group và quyền truy cập được cấu hình trong từng bước.

Hệ thống tham chiếu cũng có **S3 Gateway VPC Endpoint**.

## Nội dung thực hiện

1. [5.4.1 VPC và CIDR](./5.4.1-vpc-and-cidr/)
2. [5.4.2 Public và private subnet](./5.4.2-public-private-subnets/)
3. [5.4.3 Internet Gateway và route](./5.4.3-internet-gateway-and-routes/)
4. [5.4.4 Security groups](./5.4.4-security-groups/)
5. [5.4.5 S3 Gateway VPC Endpoint](./5.4.5-s3-gateway-endpoint/)

Sau phần này, VPC và các thành phần mạng sẽ được dùng tiếp khi tạo ALB và ECS service.
