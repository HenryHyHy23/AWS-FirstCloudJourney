---
title: "Build the backend image"
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
---

The backend is packaged as a Docker image using the repository's `Dockerfile`. The Dockerfile uses Maven and Java 21 to build the application, then creates the backend runtime image.

## Manual build example

This example requires Docker Desktop to be running. Open PowerShell in the backend directory containing `Dockerfile` and run:

```powershell
git status --short
$btbImageTag = git rev-parse HEAD
docker build -t "generate-ui-be:$btbImageTag" .
docker image ls generate-ui-be
```

When tagging with a commit SHA, check `git status` to see whether the image includes uncommitted changes. The project's deployment workflow builds the image automatically with GitHub Actions in section 5.14.

## Build the image for ECS

Open PowerShell in the backend (BE) source directory containing the `Dockerfile`. Build the initial ECS image:

```powershell
docker build --platform linux/amd64 -t generate-ui-be:workshop .
```

{{% notice info %}}
**Expected result (demo)**

```text
PS> docker build --platform linux/amd64 -t generate-ui-be:workshop .
[+] Building 182.4s (14/14) FINISHED
 => naming to docker.io/library/generate-ui-be:workshop

PS> docker image ls generate-ui-be
REPOSITORY       TAG        IMAGE ID       CREATED          SIZE
generate-ui-be   workshop   3f2a1b9c8d7e   10 seconds ago   410MB
```
{{% /notice %}}
