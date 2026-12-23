---
title: "System architecture"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

## Main traffic flow

```text
s3vault-dev-ec2-priv (10.10.1.x, private subnet, no Public IP)
  -> s3vault-dev-rtb-priv (internal Route Table, S3 prefix-list route pl-xxxxxxxx)
  -> s3vault-dev-vpce-s3-gw (S3 Gateway Endpoint, no subnet ENI)
  -> s3vault-dev-bucket-main-sand-ap-southeast-1 (Amazon S3, outside the VPC, ap-southeast-1)
```

An S3 Gateway Endpoint does not allocate a network interface (ENI) or private IP address in a subnet. When associated with `s3vault-dev-rtb-priv`, AWS automatically adds a route to the S3 service prefix list (`pl-xxxxxxxx`). Read and write requests from the internal host travel over the AWS backbone without an Internet Gateway (IGW), NAT Gateway, or default `0.0.0.0/0` route to the Internet. Amazon S3 is a regional service outside the VPC, so IAM and resource policies control access.

## Components

| Component | Architectural role |
| --- | --- |
| **VPC `10.10.0.0/16`** | The isolated network boundary `s3vault-dev-vpc-main`, with DNS resolution/hostnames enabled and no IGW or NAT Gateway. |
| **Two private subnets** | `s3vault-dev-snet-priv-a` (`10.10.1.0/24`, `ap-southeast-1a`) and `s3vault-dev-snet-priv-b` (`10.10.2.0/24`, `ap-southeast-1b`) provide a Multi-AZ layout and keep hosts away from public networks. |
| **Dedicated Route Table** | `s3vault-dev-rtb-priv` keeps the `local` route for `10.10.0.0/16` and the S3 prefix-list route after Gateway Endpoint association, with no public route. |
| **EC2 + IAM Role** | `s3vault-dev-ec2-priv` runs Amazon Linux 2023 (`t3.micro`/`t2.micro`) in a private subnet with Public IP assignment disabled. It receives temporary credentials through an Instance Profile instead of static access keys. |
| **EICE** | `s3vault-dev-eice-ssh` provides private SSH administration to EC2 without a Public IP, avoiding public SSH access or a public bastion host. |
| **Gateway Endpoint** | `s3vault-dev-vpce-s3-gw` carries HTTPS traffic from the subnet to S3 over the AWS network and is the attachment point for the Endpoint Policy. |
| **S3 buckets** | The `main` and comparison `other` buckets are outside the VPC. Both enable Block All Public Access. The main bucket enables Versioning for recovery by `VersionId` after accidental deletion or overwrite. |

## Security layers

- **Network isolation:** the VPC has no IGW/NAT and the Route Table has no default `0.0.0.0/0` route. Internet requests such as `curl -I https://aws.amazon.com` time out.
- **Security groups:** `s3vault-dev-sg-ec2` allows SSH (TCP/22) only from `s3vault-dev-sg-eice`. SSH from `0.0.0.0/0` is not allowed. The EICE security group permits only the required internal outbound traffic.
- **IAM identity policy:** `s3vault-dev-pol-ec2-s3` follows least privilege, allowing only main-bucket listing and required object/version actions on that bucket's ARN.
- **Endpoint Policy:** attached to `s3vault-dev-vpce-s3-gw`, it limits resources reachable through the endpoint and blocks out-of-scope buckets, such as the comparison bucket in `TC-04`.
- **Bucket Policy:** the `aws:sourceVpce` condition in `DenyNonVPCEAccess` denies data requests that do not use the approved endpoint. Explicit Deny takes precedence over Allow. Scope the policy to data actions to avoid locking out administration.

## Optional Interface Endpoint path

To simulate access from on-premises or a hybrid network, the S3 Interface Endpoint `s3vault-dev-vpce-s3-if` creates ENIs with private IP addresses in subnets and provides regional/endpoint DNS names. This path uses ENIs instead of a Route Table prefix list, so it requires a network path such as VPC Peering, Site-to-Site VPN, or Direct Connect, routes in both directions between CIDRs, a Security Group allowing HTTPS (TCP/443), and compatible DNS forwarding/Resolver configuration. An Interface Endpoint alone does not create connectivity from on-premises into the VPC.

## Architecture diagram

![AWS architecture diagram for the Internet-isolated S3 system, project s3vault-dev](/FCAJ_Report/images/2-Proposal/use_case.png)

*The diagram shows the administration path, S3 access through the Gateway Endpoint, and the security controls.*
