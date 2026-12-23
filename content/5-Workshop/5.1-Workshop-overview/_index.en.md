---
title: "Overview"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

## Purpose

The team's core AWS First Cloud AI Journey (FCAJ) project is an **Internet-isolated internal storage system using an S3 VPC Endpoint (`s3vault-dev`)**. It enables internal servers to access Amazon S3 entirely over AWS private networking, without relying on the public Internet or a NAT Gateway. The design aims to reduce the attack surface, limit data exposure risks, and optimize data transfer costs.

## Resource naming and services

Resources follow `{project}-{env}-{type}-{component}`, with the `s3vault-dev-*` prefix. Required tags are `Project=s3vault`, `Env=dev`, `Component=storage-isolation`, and `Owner=your-name`.

| Service | Role in the system |
| --- | --- |
| **Amazon VPC** | Isolates the internal network (`10.10.0.0/16`, with no IGW or NAT) across two Multi-AZ private subnets, a Route Table, and Security Group. Routes S3 traffic through a Gateway Endpoint, with an optional Interface Endpoint and VPC Peering extension for an on-premises simulation. |
| **Amazon EC2** | Runs an internal server in a private subnet without a Public IP. Secure administration uses an EC2 Instance Connect Endpoint. The instance runs S3 read/write tests and verifies Internet isolation. |
| **Amazon S3** | Provides centralized object storage outside the VPC, with a main bucket and a comparison bucket. Block All Public Access and Versioning protect against accidental deletion or overwrite. The `DenyNonVPCEAccess` Bucket Policy blocks access outside the Endpoint. |
| **AWS IAM** | Grants least-privilege access through a Role and Instance Profile instead of static keys on EC2. Together with the VPC Endpoint Policy and an S3 Bucket Policy using Explicit Deny, it provides two layers of access control. |

## Isolated network architecture

The dedicated VPC uses CIDR `10.10.0.0/16` and has two private subnets across Availability Zones `ap-southeast-1a` and `ap-southeast-1b`. It has no Internet Gateway (IGW) or NAT Gateway. The EC2 instance has no Public IP. Administration uses the EC2 Instance Connect Endpoint `s3vault-dev-eice-ssh`.

The S3 Gateway Endpoint `s3vault-dev-vpce-s3-gw` is associated with the internal Route Table to route S3 traffic over the AWS backbone. An optional extension explores an S3 Interface Endpoint and VPC Peering to simulate a hybrid/on-premises network scenario.

## Layered access control

EC2 receives permissions through an IAM Role and Instance Profile following least privilege. No static Access Key/Secret Key is stored on the server. Two policy layers further restrict access:

- **VPC Endpoint Policy** allows only the main bucket and explicitly blocks other buckets.
- **S3 Bucket Policy (`DenyNonVPCEAccess`)** denies data access that does not pass through the VPC Endpoint, including access from the AWS Console outside the endpoint.

Both buckets have `Block All Public Access` enabled. The main bucket has `Bucket Versioning` enabled to support recovery from accidental deletion or overwrite.

## Architecture diagram

![AWS architecture diagram for the Internet-isolated S3 system, project s3vault-dev](/FCAJ_Report/images/2-Proposal/use_case.png)

*The diagram shows administration through the EC2 Instance Connect Endpoint, S3 data flow through the Gateway Endpoint, and the policy protection layers.*

## Testing and expected results

The design is verified through six scenarios, `TC-01` to `TC-06`, covering valid reads and writes, confirmation that public Internet access is unavailable, rejection of access outside the Endpoint or to an unapproved bucket, recovery by `VersionId`, and Route Table validation.

The expected result is that EC2 cannot access the public Internet but can use the permitted bucket through the Endpoint. Requests that violate policy or use an unauthorized path must be denied. Record test results before cleaning up resources.

