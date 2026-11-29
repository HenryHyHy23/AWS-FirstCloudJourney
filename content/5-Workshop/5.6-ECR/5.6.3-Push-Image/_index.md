---
title: "Push the image to ECR"
weight: 3
chapter: false
pre: " <b> 5.6.3. </b> "
---

After building, the image is pushed to the `generate-ui-be` ECR repository. In the project, GitHub Actions performs this automatically.

## Manual push example

This example requires the local image from 5.6.2, Docker running, and AWS CLI signed in with the `btb-workshop` profile. Open PowerShell in the backend directory; replace `<ACCOUNT_ID>` with the workshop account ID or copy the repository URI from 5.6.1.

```powershell
aws sts get-caller-identity --profile btb-workshop
$btbRepositoryUri = '<ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/generate-ui-be'
$btbRegistry = $btbRepositoryUri.Split('/')[0]
$btbImageTag = git rev-parse HEAD
aws ecr get-login-password --region ap-southeast-1 --profile btb-workshop | docker login --username AWS --password-stdin $btbRegistry
docker tag "generate-ui-be:$btbImageTag" "${btbRepositoryUri}:$btbImageTag"
docker push "${btbRepositoryUri}:$btbImageTag"
```

Check the account ID returned by the first command before pushing. The image can then be viewed under **Amazon ECR → Repositories → generate-ui-be**. Section **5.14 CI/CD** configures the automated build and push flow.

## Push the workshop image

```powershell
docker tag generate-ui-be:workshop 357646930356.dkr.ecr.ap-southeast-1.amazonaws.com/generate-ui-be:workshop
docker push 357646930356.dkr.ecr.ap-southeast-1.amazonaws.com/generate-ui-be:workshop
```

Select image tag `workshop` in the task definition in section 5.8.2.

{{% notice info %}}
**Expected result (demo)**

```text
PS> docker push 357646930356.dkr.ecr.ap-southeast-1.amazonaws.com/generate-ui-be:workshop
The push refers to repository [357646930356.dkr.ecr.ap-southeast-1.amazonaws.com/generate-ui-be]
5f70bf18a086: Pushed
9c1b6dd6c1e6: Pushed
...
workshop: digest: sha256:4b8e…c21a size: 2203

ECR → generate-ui-be → Images
Image tag   Pushed at                    Size (MB)
workshop    November 29, 2026, 00:52     ~150
```
{{% /notice %}}
