# 🚀 Serverless Image Resizer  

## 📌 Overview
This project demonstrates a serverless image processing system on AWS that automatically resizes images whenever they are uploaded to an Amazon S3 bucket. The automation is handled using AWS Lambda functions triggered by S3 upload events.

---

## 🎯 Purpose
To automatically resize uploaded images using a fully serverless architecture without managing servers.

---

## 🧰 AWS Services Used
- AWS Lambda
- Amazon S3
- IAM Roles
- Python
- Pillow Library (Python Imaging Library)   

---

# ⚙️ Architecture Workflow

```text
User Uploads Image
        │
        ▼
Amazon S3 Bucket
        │
        ▼
S3 Event Trigger
        │
        ▼
AWS Lambda Function
        │
        ▼
Image Resized Automatically
        │
        ▼
Stored in Output S3 Bucket
```

---

# 📌 Project Overview
This project uses AWS Lambda and Amazon S3 to build an event-driven image resizing system. Whenever a user uploads an image to the source S3 bucket, the Lambda function is triggered automatically, resizes the image, and stores the processed image in another S3 bucket.

---

# 🚀 Features
- Automatic Image Resizing
- Fully Serverless Architecture
- Event-driven Processing
- Scalable Image Handling
- No Server Management Required

---

# 🔄 How It Works

1. User uploads image to S3 bucket  
2. S3 event triggers AWS Lambda  
3. Lambda downloads image temporarily  
4. Image is resized using Python Pillow library  
5. Resized image is uploaded to destination S3 bucket  

---

# 🛠️ Step-by-Step Setup

## 1️⃣ Create S3 Buckets
Create:
- Source Bucket
- Output Bucket

---

## 2️⃣ Create Lambda Function
- Runtime: Python
- Add execution role with S3 permissions

---

## 3️⃣ Install Required Library

```bash
pip install pillow
```

---

## 4️⃣ Add Lambda Code

Example:

```python
import boto3
from PIL import Image
import os

s3 = boto3.client('s3')

def lambda_handler(event, context):
    print("Image uploaded successfully")
```

---

## 5️⃣ Configure S3 Trigger
- Open Source S3 Bucket
- Create Event Notification
- Select Lambda Trigger

---

## 6️⃣ Upload Image
Upload any image to source bucket and Lambda will resize it automatically.                
