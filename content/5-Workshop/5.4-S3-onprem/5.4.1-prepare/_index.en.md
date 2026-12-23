---
title: "Step 1 — Prepare IAM and S3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.4.1. </b> "
---

## 1.1 Select the Region and prepare resource names

In the AWS Console, select **Asia Pacific (Singapore), `ap-southeast-1`** and use it throughout the workshop. S3 bucket names are globally unique. If you change a bucket suffix, update its ARN in the IAM, Endpoint, and Bucket policies.

> **Image note:** some supplied screenshots were captured in Sydney (`ap-southeast-2`). Use them to recognize the console screens. This lab's Region and configuration values are for Singapore (`ap-southeast-1`).

## 1.2 Create the least-privilege IAM policy

Go to **IAM → Policies → Create policy → JSON** and create `s3vault-dev-pol-ec2-s3`. Grant only main-bucket access:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListTargetBucketOnly",
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:ListBucketVersions"],
      "Resource": "arn:aws:s3:::s3vault-dev-bucket-main-sand-ap-southeast-1"
    },
    {
      "Sid": "ReadWriteObjectsOnly",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:GetObjectVersion", "s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::s3vault-dev-bucket-main-sand-ap-southeast-1/*"
    }
  ]
}
```

![IAM role permissions selection screen](/FCAJ_Report/images/5-Workshop/00a_IAM_Create_Role_Select_Trusted_Entity_EC2.png.png)

## 1.3 Create the EC2 IAM Role

In **IAM → Roles → Create role**, select trusted entity **AWS service**, use case **EC2**, attach `s3vault-dev-pol-ec2-s3`, and name the role `s3vault-dev-role-ec2-s3`.

![Select AWS service and EC2 as the trusted entity](/FCAJ_Report/images/5-Workshop/00b_IAM_Create_Role_Add_Permissions.png.png)

![Created role s3vault-dev-role-ec2-s3](/FCAJ_Report/images/5-Workshop/01_IAM_Create_Role_s3vault-dev-role-ec2-s3.png.png)

**Verify:** the role's Permissions tab lists only `s3vault-dev-pol-ec2-s3`.

## 1.4 Create and protect the main bucket

In S3 Region `ap-southeast-1`, create `s3vault-dev-bucket-main-sand-ap-southeast-1`. Keep **Block all public access** enabled and enable **Bucket Versioning**.

![Main S3 bucket configuration](/FCAJ_Report/images/5-Workshop/02_S3_Create_Main_Bucket_Config.png.png)

![Enable Block All Public Access and Versioning for the main bucket](/FCAJ_Report/images/5-Workshop/03_S3_Main_Bucket_Security_Versioning.png.png)

Upload a sample file named `seed.txt`.

![Successful seed.txt upload](/FCAJ_Report/images/5-Workshop/04_S3_Upload_seed_txt_Success.png.png)

## 1.5 Create the comparison bucket

Create `s3vault-dev-bucket-other-sand-ap-southeast-1` in the same Region and keep **Block all public access** enabled. This bucket verifies that the Endpoint Policy rejects out-of-scope access.

![Comparison S3 bucket configuration](/FCAJ_Report/images/5-Workshop/05_S3_Create_Other_Bucket_Config.png.png)

## 1.6 Verify the storage resources

Both buckets should show as not public. The main bucket should show Versioning **Enabled** and contain `seed.txt`.

