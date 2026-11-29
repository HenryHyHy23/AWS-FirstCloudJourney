---
title: "CloudWatch RUM and identity pool"
weight: 3
chapter: false
pre: " <b> 5.13.3. </b> "
---

## 1. Create an app monitor

1. Open **CloudWatch → Application monitoring → RUM → Create application monitor**.

2. Enter `btb-frontend-performance` and application domain `bite2business.cloud`.

3. Select **Performance**, **JavaScript errors**, and **HTTP** telemetry, sampling `100%`; create a Cognito identity pool for unauthenticated users in the wizard.

4. Create the monitor and record its **Application monitor ID**, **Identity pool ID**, and region `ap-southeast-1`.

## 2. Integrate the frontend

1. Open the frontend source code and create `rum.ts`.

2. Replace the app monitor ID and `identityPoolId`; update `urlsToInclude` for `https://bite2business.cloud/api/`.

3. Build and deploy the frontend using 5.14, open the website, and make requests.

4. Return to **CloudWatch → RUM → btb-frontend-performance** to check page views, JavaScript errors, and HTTP events.

![Configuration screenshot](/images/5-Workshop/5.13-Monitoring-And-Securtity/5.13.3-RUM-And-Identity-Pool/5.13.3.png)
