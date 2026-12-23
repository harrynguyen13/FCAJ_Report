---
title: "Step 2 — Build the isolated VPC"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 4.4.2. </b> "
---

## 2.1 Create the VPC

Go to **VPC → Your VPCs → Create VPC**, choose **VPC only**, and create `s3vault-dev-vpc-main` with CIDR `10.10.0.0/16` and tenancy **Default**. Enable **DNS resolution** and **DNS hostnames**. Do not create or attach an Internet Gateway or NAT Gateway.

![Create s3vault-dev-vpc-main with CIDR 10.10.0.0/16](/FCAJ_Report/images/5-Workshop/06_VPC_Create_s3vault-dev-vpc-main.png.png)

![VPC details after creation](/FCAJ_Report/images/5-Workshop/07_VPC_Created_Details_ResourceMap.png.png)

In the supplied image, DNS hostnames are Disabled. Enable both DNS resolution and DNS hostnames as required above.

## 2.2 Create two private subnets across AZs

Create these subnets in the main VPC:

- `s3vault-dev-snet-priv-a` — `10.10.1.0/24`, AZ `ap-southeast-1a`.
- `s3vault-dev-snet-priv-b` — `10.10.2.0/24`, AZ `ap-southeast-1b`.

![Create subnet s3vault-dev-snet-priv-a](/FCAJ_Report/images/5-Workshop/08_Subnet_Create_s3vault-dev-snet-priv-a.png.png)

![Create subnet s3vault-dev-snet-priv-b](/FCAJ_Report/images/5-Workshop/09_Subnet_Create_s3vault-dev-snet-priv-b.png.png)

> **Image note:** supplied subnet screenshots show `ap-southeast-2` AZs and may use the same AZ. Select distinct AZs `ap-southeast-1a` and `ap-southeast-1b` for this lab.

## 2.3 Disable automatic Public IPv4 assignment

For both subnets, open **Actions → Edit subnet settings** and clear **Enable auto-assign public IPv4 address**.

![Subnet auto-assign Public IPv4 setting](/FCAJ_Report/images/5-Workshop/10_Subnet_Edit_AutoAssign_PublicIP_priv-a.png.png)

The checkbox is selected in the supplied screenshot. Clear it when following this lab.

## 2.4 Create a dedicated Route Table and associate subnets

Create `s3vault-dev-rtb-priv` in the main VPC and associate both private subnets. At this point, Routes should contain only `10.10.0.0/16 → local`.

![Create a dedicated Route Table for private subnets](/FCAJ_Report/images/5-Workshop/11_RouteTable_Create_s3vault-dev-rtb-priv.png.png)

![Associate both private subnets with the Route Table](/FCAJ_Report/images/5-Workshop/12_RouteTable_Associate_Private_Subnets.png.png)

## 2.5 Create Security Groups for EICE and EC2

Create `s3vault-dev-sg-eice`. No inbound rule is needed. Remove the default outbound rule and allow only TCP/22 to `10.10.0.0/16`.

![Create the Security Group for EICE](/FCAJ_Report/images/5-Workshop/13_SG_Create_s3vault-dev-sg-eice.png.png)

Create `s3vault-dev-sg-ec2`. Allow inbound SSH TCP/22 only from `s3vault-dev-sg-eice`. Do not allow SSH from `0.0.0.0/0`. HTTPS outbound TCP/443 can remain as configured, while the Route Table has no Internet route.

![Create the EC2 Security Group and restrict SSH to EICE](/FCAJ_Report/images/5-Workshop/14_SG_Create_s3vault-dev-sg-ec2.png.png)

**Verify:** no IGW/NAT, no automatic Public IPv4 assignment, only the local route, and no inbound rule from `0.0.0.0/0`.



