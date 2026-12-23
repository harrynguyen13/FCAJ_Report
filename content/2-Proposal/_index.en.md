---
title: "Project Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

### Project Overview

**s3vault-dev** designs and validates an internal object-storage environment on Amazon S3 that is isolated from the public Internet. The core scope uses Amazon VPC, Amazon EC2, Amazon S3, and AWS IAM. An EC2 Instance Connect Endpoint (EICE) provides SSH administration of the private server without a Public IP, Bastion Host, Internet Gateway (IGW), or NAT Gateway.

The private server accesses the S3 bucket through an S3 Gateway VPC Endpoint in **ap-southeast-1 (Singapore)**. The Endpoint Policy and Bucket Policy provide two layers of access control. S3 Versioning supports recovery after accidental object deletion. The system is validated with six test cases, TC-01 through TC-06.

- **Project / environment:** s3vault / dev
- **Resource prefix:** s3vault-dev-*
- **Main bucket:** s3vault-dev-bucket-main-sand-ap-southeast-1
- **Proposer:** Đinh Tùng Dương
- **Optional extensions:** VPC Peering to simulate an on-premises connection and an S3 Interface Endpoint. These components are created only when needed for demonstration and removed after testing.

### Objectives

| ID | Objective | Completion criteria |
| --- | --- | --- |
| MT-01 | Isolate the VPC from the public Internet | VPC 10.10.0.0/16 has two Private Subnets in separate AZs, with no IGW, NAT Gateway, or 0.0.0.0/0 route. Internet access from EC2 times out. |
| MT-02 | Administer EC2 without a Public IP | EC2 has only a private address and is accessed over SSH through EICE, with IAM and Security Groups limiting access to TCP 22. |
| MT-03 | Keep static access keys off EC2 | EC2 uses an IAM Role and Instance Profile with least-privilege permissions for S3. |
| MT-04 | Apply two layers of S3 access control | The Endpoint Policy allows the main bucket and explicitly denies other buckets. The Bucket Policy denies requests that do not use the correct VPC Endpoint. |
| MT-05 | Protect data and verify routing | Versioning is enabled, an earlier object version can be restored, and removing the S3 route interrupts access as expected. |
| MT-06 | Complete testing and cleanup | TC-01 through TC-06 pass, evidence is saved, and resources are deleted in dependency order. |

### Problems to Solve

An EC2 instance in a private network can still create risk if its network paths and access policies are not tightly constrained.

1. **Data exfiltration:** IAM alone may not prevent access to a bucket from outside the VPC or prevent a compromised EC2 instance from sending data to an unintended bucket.
2. **Administration expands the attack surface:** A Public IP or Bastion Host typically requires Internet connectivity and an exposed management port, increasing scanning and brute-force risks.
3. **Traffic routed through NAT:** Sending S3 traffic through a NAT Gateway adds cost and network dependencies even when EC2 and S3 are in the same Region.
4. **Accidental data loss:** Without Versioning, deletion or overwriting an object can remove the version needed for recovery.

The proposal keeps S3 traffic on AWS through a VPC Endpoint, uses EICE to administer private EC2, applies two policy layers to limit destinations, and enables Versioning for recovery.

### Solution Architecture

![s3vault-dev architecture: isolated S3 storage through a VPC Endpoint](/FCAJ_Report/images/2-Proposal/use_case.png)

**Permitted traffic:** An administrator authenticates through IAM and uses EICE to SSH to the private EC2 instance. EC2 uses its IAM Role to read from and write to the main bucket. S3 traffic follows the Route Table, S3 Prefix List, and Gateway Endpoint without traversing the public Internet.

**Core controls**

- **VPC and networking:** VPC s3vault-dev-vpc-main uses CIDR 10.10.0.0/16 and contains two Private Subnets across two AZs. The Route Table has a local route and an S3 Prefix List route. No IGW or NAT Gateway is created.
- **EC2 administration:** EC2 s3vault-dev-ec2-priv has no Public IP. EICE s3vault-dev-eice-ssh provides private SSH access. The EC2 Security Group accepts TCP 22 only from the EICE Security Group.
- **Identity and permissions:** The Instance Profile grants only the permissions required. No static Access Key or Secret Key is configured on EC2.
- **S3 storage:** The main bucket has Block Public Access enabled and uses Versioning. A comparison bucket is used in TC-04 to verify that the Endpoint Policy blocks access outside the allowed scope.
- **Endpoint Policy:** Allows the required operations on the main bucket and explicitly denies other buckets.
- **Bucket Policy:** The aws:sourceVpce condition denies access to the main bucket when a request does not use the correct Gateway Endpoint.

**Blocked paths to verify**

- EC2 cannot access the Internet because the VPC has no IGW, NAT Gateway, or default route.
- Requests to the main bucket from outside the VPC Endpoint are denied by the Bucket Policy.
- Requests from EC2 to the comparison bucket are blocked by the Endpoint Policy.
- Removing the S3 Prefix List route interrupts S3 connectivity until the route is restored.

**Acceptance tests**

| ID | Test | Expected result |
| --- | --- | --- |
| TC-01 | EC2 reads and writes the main bucket through the Gateway Endpoint | Succeeds without a Public IP |
| TC-02 | EC2 attempts to connect to the Internet | Connection times out |
| TC-03 | The main bucket is accessed outside the Endpoint | AccessDenied |
| TC-04 | EC2 accesses the comparison bucket | AccessDenied due to Explicit Deny |
| TC-05 | An object is deleted while Versioning is enabled | A Delete Marker is created and an earlier version can be restored |
| TC-06 | The S3 Prefix List route is removed and restored | Access fails when removed and resumes when restored |

### Implementation Timeline

The source proposal defines a two-round lab sequence but does not assign calendar dates to each step. The timeline below therefore gives the order and expected outputs without inventing dates.

| Phase | Work | Output |
| --- | --- | --- |
| Round 1, step 1 | Create the IAM Policy, IAM Role, and two buckets. Enable Versioning on the main bucket. | Least-privilege identity and storage foundation |
| Round 1, step 2 | Create the VPC, two Private Subnets, Route Table, and Security Groups. | Isolated VPC with no IGW/NAT |
| Round 1, step 3 | Create EICE and private EC2, then test SSH access. | EC2 administration through EICE with no Public IP |
| Round 1, step 4 | Create the S3 Gateway Endpoint and attach it to the Route Table. | Internal EC2-to-S3 route |
| Round 1, step 5 | Apply both policies, run initial checks, and resolve issues. | Two policy layers in place |
| Optional extension | Simulate on-premises with VPC Peering and create an Interface Endpoint when needed for demonstration. | Additional evidence; remove extension resources after capture |
| Round 2, step 7 | Rebuild cleanly, run TC-01 through TC-06, save evidence, and clean up. | Complete test record and no remaining s3vault-dev-* resources |

Planned cleanup order is to delete Endpoints and Peering, terminate EC2, remove S3 policies and all data including versions and Delete Markers, delete the VPC, and then delete the IAM Role and Policy.

### Potential Risks

| Risk | Impact | Prevention or response |
| --- | --- | --- |
| Bucket Policy locks out administrators | Policy cannot be updated through the Console | Deny only the required data actions and avoid blocking all S3 permissions needed for policy administration |
| SSH through EICE fails | EC2 cannot be administered | Check both Security Group directions, VPC, IAM permissions, and subnet |
| AccessDenied on an allowed request | TC-01 fails due to a bucket name, Endpoint ID, or Role mismatch | Verify the bucket suffix, aws:sourceVpce, IAM Role, and bucket name in CLI commands |
| S3 access remains down after TC-06 | Prefix List route was not restored | Restore the route in the Route Table and rerun the S3 check |
| Bucket cannot be deleted | Object versions or Delete Markers remain | Remove all versions and Delete Markers before deleting the bucket |
| VPC cannot be deleted | An ENI or Endpoint dependency remains | Delete Endpoints and check Network Interfaces before deleting the VPC |
| Access Key exposure or bucket-name collision | Security exposure or bucket creation failure | Use IAM Roles only, keep keys out of EC2/GitHub, and use a unique bucket suffix |

