---
title: "Cloudinary"
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
---

## Objective

Prepare Cloudinary so the Bite to Business backend can upload and manage images, including product images, avatars, and review images.

## 1. Create an account or sign in

1. Visit [Cloudinary](https://cloudinary.com/) and create an account or sign in to an existing one.
2. Open the Cloudinary Console and select a product environment.
3. On the dashboard, note the environment's **Cloud name**.

## 2. Prepare API credentials

1. From the dashboard, choose **Go to API Keys**, or open **Settings → API Keys**.
2. Record the **Cloud name**, **API Key**, and **API Secret** for the correct environment. If no suitable key pair exists, create one using the Console instructions.
3. Store the values securely for backend configuration in the AWS Secrets Manager section.

## 3. Check the Media Library

1. Open **Media Library** in the Cloudinary Console.
2. Upload a sample workshop image and confirm it appears in the library.
3. Once the backend is connected during ECS deployment, upload an image through the application and check the result here.

![Media Library](/images/5-Workshop/5.3-External-Services/5.3.2-Cloudinary/5.3.2.png)

## 4. Configure the backend

The backend uses `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET`. Configure the practice environment values in the IAM and Secrets Manager section, then attach them to the ECS task.
