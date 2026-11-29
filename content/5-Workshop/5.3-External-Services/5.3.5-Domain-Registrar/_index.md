---
title: "Mắt Bão Domain"
weight: 5
chapter: false
pre: " <b> 5.3.5. </b> "
---

## Objective

Prepare a domain at Mắt Bão for DNS, HTTPS, and email configuration in the AWS workshop environment.

## 1. Check the domain at Mắt Bão

1. Sign in to the [Mắt Bão account portal](https://id.matbao.net/).
2. Open the domain list and choose the domain for the project.

![Domain list at Mắt Bão](/images/5-Workshop/5.3-External-Services/5.3.5-Domain-Registrar/5.3.5-step-1.png)

## 2. Choose a workshop domain

- **Separate domain:** use a new domain and point its nameservers to a Route 53 hosted zone in the practice AWS account.
- **Subdomain of an existing domain:** for example, `workshop.example.com`. Create a hosted zone for the subdomain in the practice AWS account, then add an NS record for it where the parent domain's DNS is managed.

## 3. Prepare nameservers

1. Record the domain or subdomain selected for the workshop.
2. In section 5.10, create a **public hosted zone** in Route 53. AWS provides nameservers in the hosted zone's NS record.
3. For a separate domain, update its nameservers in the Mắt Bão portal. For a subdomain, add an NS delegation record in the parent domain's DNS as configured in section 5.10.
4. After updating, check that DNS resolves correctly before configuring certificates and application connections.

![Domain nameservers](/images/5-Workshop/5.3-External-Services/5.3.5-Domain-Registrar/5.3.5-step-2.png)
