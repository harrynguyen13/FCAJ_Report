---
title: "Step 4 — Create the S3 Gateway Endpoint and verify traffic"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 4.4.4. </b> "
---

## 4.1 Create the S3 Gateway Endpoint

Go to **VPC → Endpoints → Create endpoint**, name it `s3vault-dev-vpce-s3-gw`, select **AWS services**, and choose `com.amazonaws.ap-southeast-1.s3` with type **Gateway**.

![Select the S3 Gateway service](/FCAJ_Report/images/5-Workshop/22_Endpoint_Create_S3_Gateway_Service.png.png)

Choose VPC `s3vault-dev-vpc-main` and Route Table `s3vault-dev-rtb-priv`. Keep Full access for the initial connectivity check, create the endpoint, and wait for Available.

![Associate the Gateway Endpoint with the private Route Table](/FCAJ_Report/images/5-Workshop/23_Endpoint_Create_S3_Gateway_VPC_RouteTable.png.png)

## 4.2 Verify the automatically added route

In the Route Table's **Routes** tab, verify a destination S3 prefix list `pl-...` with target `vpce-...`. A Gateway Endpoint creates no subnet ENIs. Save its ID for Step 5.

## 4.3 Test S3 reads and writes from EC2

Run on `s3vault-dev-ec2-priv`:

```bash
echo "hello private s3" > test-upload.txt
aws s3 ls s3://s3vault-dev-bucket-main-sand-ap-southeast-1 --region ap-southeast-1
aws s3 cp test-upload.txt s3://s3vault-dev-bucket-main-sand-ap-southeast-1/ --region ap-southeast-1
curl -I --connect-timeout 5 https://aws.amazon.com
```

The list should show `seed.txt`, upload should succeed, and Internet curl should time out.

![EC2 reads and uploads an object through the Gateway Endpoint](/FCAJ_Report/images/5-Workshop/24_EC2_Test_S3_List_And_Upload_Success.png.png)

Some supplied terminal screenshots show `--region ap-southeast-2`. Use `ap-southeast-1` for this lab.

