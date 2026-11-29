---
title: "Vietmap"
weight: 3
chapter: false
pre: " <b> 5.3.3. </b> "
---

## Objective

Prepare Vietmap to display maps and support address lookup, coordinates, and route directions in Bite to Business.

## 1. Register an account

1. Open the [Vietmap Maps API registration page](https://maps.vietmap.vn/console-v2/register) and provide the requested information.
2. Verify the registration email and sign in to the [Vietmap Console](https://maps.vietmap.vn/console-v2/).
3. Check the account information email for the **Services key** and **Tilemap key**.

## 2. Manage API keys

1. In the Vietmap Console, open **Consumers** and select the project's **Detail** page.
2. Check the APIs and usage limits available to the project.
3. Configure allowed domains for the **Tilemap key**, including the workshop domain when available. Check localhost settings if running the frontend locally.
4. Store the **Services key** securely for the backend.

![Manage Vietmap API keys](/images/5-Workshop/5.3-External-Services/5.3.3-Vietmap/5.3.3.png)

## 3. Configure the application

- **Backend:** `VIETMAP_SERVICES_KEY` is used for address lookup, coordinates, and routing. Configure it in AWS Secrets Manager and attach it to the ECS task in later sections.
- **Frontend:** `VITE_VIETMAP_TILEMAP_KEY` is used to display the map. Configure it when building the frontend and in GitHub Actions if deploying through CI/CD.

The Tilemap key is included in the frontend build and can be viewed in the browser; restrict allowed domains in the Vietmap Console. The Services key is used only by the backend.

## 4. Validate after deployment

After configuring and deploying the application, open the map address selection feature, check address suggestions, and view a delivery route. Open **Daily Report** in the Vietmap Console to monitor usage.
