---
title: "Prerequisite"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

## Account and knowledge

- An AWS account authorized to create IAM policies/roles, S3, VPCs, subnets, route tables, security groups, EC2, and VPC endpoints.
- Select **Asia Pacific (Singapore), `ap-southeast-1`** before creating resources.
- Basic knowledge of CIDR/subnets, routing, security groups, JSON policies, and AWS CLI.
- A browser for AWS Console. A diagram tool such as draw.io or Excalidraw can be used for the architecture drawing.

## Resource naming

Use the prefix `s3vault-dev-` and apply tags: `Project=s3vault`, `Env=dev`, `Component=storage-isolation`, `Owner=<name>`.

| Resource | Name / configuration |
| --- | --- |
| VPC | `s3vault-dev-vpc-main`, `10.10.0.0/16` |
| Private subnet A/B | `s3vault-dev-snet-priv-a` `10.10.1.0/24`; `s3vault-dev-snet-priv-b` `10.10.2.0/24` |
| Route table | `s3vault-dev-rtb-priv` |
| Security groups | `s3vault-dev-sg-ec2`, `s3vault-dev-sg-eice` |
| EICE | `s3vault-dev-eice-ssh` |
| EC2 | `s3vault-dev-ec2-priv`, Amazon Linux 2023, no Public IP |
| Gateway Endpoint | `s3vault-dev-vpce-s3-gw` |
| IAM policy/role | `s3vault-dev-pol-ec2-s3`, `s3vault-dev-role-ec2-s3` |
| Main bucket | `s3vault-dev-bucket-main-sand-ap-southeast-1` |
| Test bucket | `s3vault-dev-bucket-other-sand-ap-southeast-1` |

Bucket names must be globally unique. If an example name is taken, change the `sand` suffix and update every relevant ARN and AWS CLI command. Use two Singapore AZs for the private subnets.

## Security and cost notes

- Do not hard-code access keys; attach an instance profile to EC2.
- Do not allow SSH from `0.0.0.0/0`; allow TCP/22 only from the EICE security group.
- Do not add an IGW, NAT, or public default route to the isolated VPC.
- Interface Endpoints, EICE, and optional networking resources may incur charges. Remove unused resources after testing.
- An Explicit Deny in the Bucket Policy can block console access. Limit Deny to the intended data actions and preserve an appropriate policy administration path.
