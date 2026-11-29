---
title: "Route 53 records"
weight: 6
chapter: false
pre: " <b> 5.10.6. </b> "
---

## Configure DNS

1. Open **Route 53 → Hosted zones** and select the domain's public hosted zone.
2. Create an **A – Alias** record for the frontend domain pointing to the CloudFront distribution. Add a `www` **A – Alias** pointing to the same distribution.
3. Create an **A – Alias** record for the API domain, for example `api.bite2business.cloud`, pointing to `btb-backend-alb`.
4. In CloudFront, confirm both frontend domains appear under **Alternate domain names** with the corresponding certificate selected.

![Frontend and API DNS records](/images/5-Workshop/5.10-CloudFront-DNS/5.10.6-Route53-Records/5.10.6.png)
