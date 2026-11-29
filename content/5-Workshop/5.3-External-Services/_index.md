---
title: "External Services"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

## Objective

Prepare the external services used by Bite to Business before configuring connections for the backend and frontend.

## Required services

| Service        | Role                                | Configuration                                              |
| -------------- | ----------------------------------- | ---------------------------------------------------------- |
| **Supabase**   | PostgreSQL and user authentication  | Project, database connection, Auth, and migrations.        |
| **Cloudinary** | Manage product and content images   | Account and API connection details.                        |
| **Vietmap**    | Maps, address lookup, and routing   | API keys and application configuration.                    |
| **SePay**      | Bank transfer payments and webhooks | Account, payment configuration, and webhook.               |
| **Mắt Bão**    | Manage the project domain           | Domain or subdomain and nameservers connected to Route 53. |

## Sections

1. [5.3.1 Supabase](./5.3.1-supabase/)
2. [5.3.2 Cloudinary](./5.3.2-cloudinary/)
3. [5.3.3 Vietmap](./5.3.3-vietmap/)
4. [5.3.4 SePay](./5.3.4-sepay/)
5. [5.3.5 Domain registrar](./5.3.5-domain-registrar/)
