---
title: "Workshop"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 4. </b> "
---

## Internet-Isolated Internal Storage with an S3 VPC Endpoint

This workshop builds and tests **s3vault-dev**, allowing EC2 instances in private subnets to access Amazon S3 through an S3 Gateway VPC Endpoint. The VPC has no Internet Gateway or NAT Gateway. An IAM Role, VPC Endpoint Policy, and S3 Bucket Policy restrict access using least privilege.

## Workshop contents

1. [Overview](5.1-Workshop-overview/)
2. [Prerequisite](5.2-Prerequiste/)
3. [System architecture](5.3-S3-vpc/)
4. [Detailed hands-on steps](5.4-S3-onprem/)
   - [Step 1 — Prepare IAM and S3](5.4-S3-onprem/5.4.1-prepare/)
   - [Step 2 — Build the isolated VPC](5.4-S3-onprem/5.4.2-create-interface-enpoint/)
   - [Step 3 — Launch private EC2 and connect through EICE](5.4-S3-onprem/5.4.5-ec2-private/)
   - [Step 4 — Create the S3 Gateway Endpoint and verify traffic](5.4-S3-onprem/5.4.3-test-endpoint/)
   - [Step 5 — Apply Endpoint and Bucket Policies](5.4-S3-onprem/5.4.4-dns-simulation/)
   - [Step 6 — Simulate on-premises access with an Interface Endpoint (optional)](5.4-S3-onprem/5.4.6-interface-onprem/)
5. [Testing](5.5-Policy/)
6. [Clean up resources](5.6-Cleanup/)
