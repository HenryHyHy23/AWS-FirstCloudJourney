---
title: "Dọn dẹp tài nguyên"
weight: 16
chapter: false
pre: " <b> 5.16. </b> "
---

## Thứ tự dọn dẹp

1. Xác định tài nguyên của tài khoản workshop `357646930356` và các dịch vụ cần tiếp tục sử dụng.

2. Tắt GitHub Actions deployment cho workshop. Trong ECS, giảm desired count về `0`, xóa service rồi xóa cluster; hủy đăng ký task definition khi không còn dùng.

3. Gỡ WAF khỏi CloudFront và ALB, xóa Web ACL của workshop; tắt ALB deletion protection rồi xóa ALB và target group.

4. Xóa DNS record dành riêng cho workshop trong hosted zone quản lý DNS; disable CloudFront distribution, chờ triển khai rồi xóa distribution và function không còn dùng.

5. Xóa object và bucket S3 dành riêng cho workshop; xóa image và repository ECR sau khi không còn dùng.

6. Xóa Lambda trigger/function, EventBridge rule và archive, SQS queues, CloudWatch alarms/log groups, RUM monitor và identity pool của workshop.

7. Xóa SES SMTP user/credentials, SES identity và secret workshop nếu không còn dùng; xóa chứng chỉ ACM sau khi gỡ khỏi tài nguyên.

8. Xóa VPC endpoints, security groups và VPC sau khi gỡ các phụ thuộc; cuối cùng xóa IAM role/OIDC provider chỉ được dùng cho workshop.

9. Kiểm tra **Billing and Cost Management → Bills / Cost Explorer** để xem chi phí tài nguyên còn phát sinh.

Các dịch vụ hoặc dữ liệu dùng chung, DNS và secret của môi trường khác cần được giữ lại.

{{% notice info %}}
**Kết quả mong đợi (minh họa)**

```text
PS> aws ecs list-clusters --region ap-southeast-1
{ "clusterArns": [] }
PS> aws elbv2 describe-load-balancers --region ap-southeast-1 --query "LoadBalancers[].LoadBalancerName"
[]
PS> aws cloudfront list-distributions --query "DistributionList.Items[].Id"
[]
PS> aws s3 ls | Select-String btb-
(no output)
```
{{% /notice %}}
