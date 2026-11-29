---
title: "Resource cleanup"
weight: 16
chapter: false
pre: " <b> 5.16. </b> "
---

## Cleanup order

1. Identify resources in workshop account `357646930356` and services that must remain active.

2. Disable workshop GitHub Actions deployments. In ECS, set desired count to `0`, delete the service and cluster, and deregister task definitions when unused.

3. Disassociate WAF from CloudFront and the ALB, delete workshop Web ACLs, disable ALB deletion protection, then delete the ALB and target group.

4. Remove workshop-only DNS records from the authoritative hosted zone; disable the CloudFront distribution, wait for deployment, then delete the distribution and unused function.

5. Delete workshop S3 objects and buckets; delete ECR images and repository when unused.

6. Remove the Lambda trigger/function, EventBridge rule and archive, SQS queues, CloudWatch alarms/log groups, and workshop RUM monitor and identity pool.

7. Remove the SES SMTP user/credentials, SES identity, and workshop secret when unused; remove ACM certificates after disassociation.

8. Delete VPC endpoints, security groups, and VPC after removing dependencies; finally remove IAM roles/OIDC provider used only by the workshop.

9. Check **Billing and Cost Management → Bills / Cost Explorer** for remaining charges.

Keep shared services, data, DNS records, and secrets belonging to other environments.

{{% notice info %}}
**Expected result (demo)**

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
