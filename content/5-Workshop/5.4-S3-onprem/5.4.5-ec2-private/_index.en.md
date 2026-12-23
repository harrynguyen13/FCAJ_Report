---
title: "Step 3 — Launch private EC2 and connect through EICE"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 4.4.3. </b> "
---

## 3.1 Create an EC2 Instance Connect Endpoint

Go to **VPC → Endpoints → Create endpoint**, select **EC2 Instance Connect Endpoint**, VPC `s3vault-dev-vpc-main`, subnet `s3vault-dev-snet-priv-a`, and Security Group `s3vault-dev-sg-eice`. Name it `s3vault-dev-eice-ssh`.

![Configure EICE s3vault-dev-eice-ssh](/FCAJ_Report/images/5-Workshop/15_Endpoint_Create_EICE_s3vault-dev-eice-ssh.png.png)

Wait until the endpoint status changes from Pending to **Available**.

![New EICE endpoint in Pending state](/FCAJ_Report/images/5-Workshop/16_Endpoint_Created_EICE_Pending.png.png)

## 3.2 Launch EC2 without a Public IP

Go to **EC2 → Launch instance**. Name it `s3vault-dev-ec2-priv`, choose Amazon Linux 2023, and select `t3.micro` or `t2.micro` if suitable.

![Select the EC2 AMI and instance type](/FCAJ_Report/images/5-Workshop/17_EC2_Launch_AMI_InstanceType.png.png)

Choose the main VPC and subnet A, disable **Auto-assign public IP**, and attach `s3vault-dev-sg-ec2`.

![Configure EC2 networking in a private subnet](/FCAJ_Report/images/5-Workshop/18_EC2_Launch_Network_Settings.png.png)

Under Advanced details, select IAM instance profile `s3vault-dev-role-ec2-s3`.

![Attach Instance Profile to EC2](/FCAJ_Report/images/5-Workshop/19_EC2_Launch_IAM_Instance_Profile.png.png)

**Verify:** the instance is Running and its Public IPv4 address is blank.

## 3.3 Connect to EC2 through EICE

Select the instance and open **Connect → EC2 Instance Connect → Connect using EC2 Instance Connect Endpoint**. Select `s3vault-dev-eice-ssh`.

![Connect to private EC2 through the EICE](/FCAJ_Report/images/5-Workshop/20_EC2_Connect_Via_EICE_Endpoint.png.png)

## 3.4 Verify the IAM Role and blocked Internet access

In the EC2 terminal, query the role through Instance Metadata Service and test Internet access:

```bash
TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
curl -sH "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/
curl -I --connect-timeout 5 https://aws.amazon.com
```

Metadata should return `s3vault-dev-role-ec2-s3`. The Internet request should time out. S3 access is not expected to work until Step 4.

![Terminal check of IAM Role and blocked Internet access](/FCAJ_Report/images/5-Workshop/21_EC2_Verify_IAM_Role_Metadata_And_Block_Internet.png.png)

