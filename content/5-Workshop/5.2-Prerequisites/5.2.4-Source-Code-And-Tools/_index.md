---
title: "Source Code and Tools"
weight: 4
chapter: false
pre: " <b> 5.2.4. </b> "
---

## Objective

Prepare the source code and local tools needed to build the frontend, package the backend, and deploy them in later sections.

## 1. Prepare the source code

Create project repositories:

- Frontend: `https://github.com/AWS-FP/FE-MD-Foods.git`
- Backend: `https://github.com/AWS-FP/BE-MD-Foods.git`

{{% notice info %}}
**Source folder layout (demo)**

```text
Generate UI/
├── Generate-UI-FE/        # frontend: Vite + React
│   ├── .github/workflows/deploy-production.yml
│   ├── package.json
│   └── src/
└── Generate-UI-BE/        # backend: Spring Boot (Java 21)
    ├── .github/workflows/deploy-production.yml
    ├── Dockerfile
    ├── pom.xml
    └── src/
```
{{% /notice %}}

## 2. Install the tools

Install **Git**, **Node.js and npm**, **Java 21**, **Docker Desktop**, and **AWS CLI version 2**. The frontend currently uses Vite, which requires Node.js `20.19+` within the 20 branch or `22.12+`; choose a version compatible with the source at the time of the workshop. The backend Dockerfile uses Java 21 and Maven in its build image.

After installation, open a new PowerShell window and check:

```powershell
git --version
node --version
npm --version
java -version
docker --version
aws --version
```

{{% notice info %}}
**Expected result (demo)**

```text
PS> git --version
git version 2.x.x.windows.1
PS> node --version
v24.x.x
PS> npm --version
11.x.x
PS> java -version
openjdk version "21.0.x" LTS
PS> docker --version
Docker version 28.x.x
PS> aws --version
aws-cli/2.x.x Python/3.x Windows/11 exe/AMD64
```
{{% /notice %}}

## 3. Prepare configuration

Supabase, Cloudinary, Vietmap, SePay, and AWS connections will be configured in their respective sections.
