---
title: "Step 6 — Simulate on-premises access with an Interface Endpoint (optional)"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 4.4.6. </b> "
---

This is an optional extension. VPC Peering simulates a network path and does not connect to a physical data center.

> **Image note:** the supplied peering and Route Table screenshots were captured in `ap-southeast-2`. Use `ap-southeast-1` for this lab as specified in Step 1.

## 6.1 Create the on-premises VPC and peering

Create `s3vault-dev-vpc-onprem` with non-overlapping CIDR `10.20.0.0/16`, then create subnet `10.20.1.0/24`. Create peering `s3vault-dev-pcx-onprem` between it and the main VPC, accept the request, and wait for **Active**.

![Create VPC Peering s3vault-dev-pcx-onprem](/FCAJ_Report/images/5-Workshop/27_VPC_Peering_Create_s3vault-dev-pcx-onprem.png.png)

![Verify VPC Peering is Active](/FCAJ_Report/images/5-Workshop/28_VPC_Peering_Established_Active.png.png)

## 6.2 Add routes in both directions

In the main private Route Table, route `10.20.0.0/16` through the peering connection. In the on-premises Route Table, route `10.10.0.0/16` through the same connection.

![Main VPC routes for the S3 Endpoint and peering](/FCAJ_Report/images/5-Workshop/29_RouteTable_Main_Priv_Verify_Peering_And_VPCE.png.png)

![Add the return route in the on-premises Route Table](/FCAJ_Report/images/5-Workshop/30_RouteTable_OnPrem_Edit_Add_Peering_Route.png.png)

![Verify peering routes are Active](/FCAJ_Report/images/5-Workshop/31_RouteTable_OnPrem_Updated_Routes_Active.png.png)

## 6.3 Create the S3 Interface Endpoint

In the main VPC, create Interface Endpoint `s3vault-dev-vpce-s3-if` for `com.amazonaws.ap-southeast-1.s3`. Place it in the appropriate subnet and attach a Security Group allowing HTTPS TCP/443 from the required source CIDR. When using it with a Gateway Endpoint, disable **Enable DNS name** if required to avoid DNS conflicts. Record the endpoint's DNS name.

The supplied screenshots do not show the S3 Interface Endpoint creation screen. Verify its status is Available and record the `vpce-...` ID.

## 6.4 Allow both endpoints in the Bucket Policy

Update the `aws:sourceVpce` condition to accept both IDs:

```json
"aws:sourceVpce": ["VPCE_GW_ID", "VPCE_IF_ID"]
```

Keep Explicit Deny for requests outside the two approved endpoints.

## 6.5 Test from the simulated on-premises EC2

Create or use `s3vault-dev-ec2-onprem` in subnet `10.20.1.0/24`, attach a suitable IAM Role, and allow HTTPS to the Interface Endpoint. Use its DNS name:

```bash
aws s3 ls s3://s3vault-dev-bucket-main-sand-ap-southeast-1 \
  --region ap-southeast-1 \
  --endpoint-url https://bucket.<dns-interface-endpoint>
```

![On-premises EC2 terminal and connectivity check](/FCAJ_Report/images/5-Workshop/32_EC2_OnPrem_Verify_Block_Internet_And_IAM_Role.png.png)

The supplied terminal image shows a metadata timeout. Verify the IAM Role and actual S3 response before recording the extension as successful.

## 6.6 Finish the optional extension

After capturing evidence, remove optional resources using the [cleanup instructions](../../5.6-Cleanup/).


