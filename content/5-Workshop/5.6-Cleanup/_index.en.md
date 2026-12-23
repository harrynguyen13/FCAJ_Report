---
title: "Resource cleanup"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 4.6. </b> "
---

## When to clean up

Clean up after the initial practice run and after capturing all evidence during the final run. Follow the dependency order below to avoid `DependencyViolation` errors and unnecessary charges.

## 1. Delete VPC Endpoints and VPC Peering

In **VPC → Endpoints**, delete endpoints in this order:

1. `s3vault-dev-vpce-s3-if` if the optional on-premises extension was deployed.
2. `s3vault-dev-vpce-s3-gw`.
3. `s3vault-dev-eice-ssh`.

Wait for associated ENIs to be fully released. Interface Endpoints can incur hourly charges, so delete them as soon as the extension tests are complete.

Then go to **VPC → Peering connections** and delete `s3vault-dev-pcx-onprem` if it was created.

## 2. Terminate EC2 instances

Go to **EC2 → Instances**, select `s3vault-dev-ec2-priv` and `s3vault-dev-ec2-onprem` if present, then choose **Instance state → Terminate instance**. Wait until the state is fully **Terminated** before deleting the VPC.

## 3. Empty and delete the S3 buckets

Process both buckets:

- `s3vault-dev-bucket-main-sand-ap-southeast-1`
- `s3vault-dev-bucket-other-sand-ap-southeast-1`

If needed, open **Permissions → Bucket policy** and delete `DenyNonVPCEAccess` before proceeding. Return to **Objects** and select **Empty**. For the versioned main bucket, make sure all prior versions and Delete Markers are removed, including the marker created in `TC-05`. You can enable **Show versions** to check for remaining versions.

When a bucket is completely empty, select **Delete bucket** and enter its exact name to confirm.

## 4. Delete the VPCs and network components

Go to **VPC → Your VPCs**, select `s3vault-dev-vpc-main` and `s3vault-dev-vpc-onprem` if present, then choose **Actions → Delete VPC**. AWS removes associated subnets, route tables, and security groups when dependencies allow.

If you receive `DependencyViolation`, go to **EC2 → Network Interfaces**, filter by VPC ID, and check for remaining ENIs from `s3vault-dev-eice-ssh` or `s3vault-dev-vpce-s3-if`. Wait for the endpoint and ENIs to be released, then retry deleting the VPC.

## 5. Delete IAM resources

After EC2 instances are terminated, go to **IAM → Roles** and delete `s3vault-dev-role-ec2-s3`. Then go to **IAM → Policies** and delete the customer-managed policy `s3vault-dev-pol-ec2-s3` if it is no longer attached to a role or used by another resource.

## Verify cleanup is complete

In Region `ap-southeast-1`, review **VPC → Endpoints**, **EC2 → Instances / Elastic IPs**, and **S3 → Buckets** to confirm no `s3vault-dev-*` resources remain to be cleaned up.
