---
title: "Step 5 — Apply Endpoint and Bucket Policies"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 4.4.5. </b> "
---

## 5.1 Restrict access with the VPC Endpoint Policy

Open **VPC → Endpoints → s3vault-dev-vpce-s3-gw → Policy → Edit policy**. Allow required operations on the main bucket and explicitly deny buckets outside its scope:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowMainBucketViaEndpoint",
      "Effect": "Allow",
      "Principal": "*",
      "Action": ["s3:ListBucket", "s3:ListBucketVersions", "s3:GetObject", "s3:GetObjectVersion", "s3:PutObject", "s3:DeleteObject"],
      "Resource": [
        "arn:aws:s3:::s3vault-dev-bucket-main-sand-ap-southeast-1",
        "arn:aws:s3:::s3vault-dev-bucket-main-sand-ap-southeast-1/*"
      ]
    },
    {
      "Sid": "DenyOtherBucketsExplicitly",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "NotResource": [
        "arn:aws:s3:::s3vault-dev-bucket-main-sand-ap-southeast-1",
        "arn:aws:s3:::s3vault-dev-bucket-main-sand-ap-southeast-1/*"
      ]
    }
  ]
}
```

![Endpoint Policy allows the main bucket and denies other buckets](/FCAJ_Report/images/5-Workshop/25_Endpoint_Edit_Policy_AllowMain_DenyOther.png.png)

For testing, specify a bucket with `aws s3 ls s3://<bucket>`. A bare `aws s3 ls` calls `s3:ListAllMyBuckets` and may be denied as intended.

## 5.2 Require the approved endpoint in the Bucket Policy

Open the main bucket → **Permissions → Bucket policy → Edit**. Replace `VPCE_GW_ID` with the actual Gateway Endpoint ID:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyNonVPCEAccess",
    "Effect": "Deny",
    "Principal": "*",
    "Action": ["s3:ListBucket", "s3:ListBucketVersions", "s3:GetObject", "s3:GetObjectVersion", "s3:PutObject", "s3:DeleteObject"],
    "Resource": [
      "arn:aws:s3:::s3vault-dev-bucket-main-sand-ap-southeast-1",
      "arn:aws:s3:::s3vault-dev-bucket-main-sand-ap-southeast-1/*"
    ],
    "Condition": {"StringNotEquals": {"aws:sourceVpce": "VPCE_GW_ID"}}
  }]
}
```

Keep the Deny statement scoped to data actions to avoid locking out policy administration.

![Bucket Policy DenyNonVPCEAccess using aws:sourceVpce](/FCAJ_Report/images/5-Workshop/26_S3_Bucket_Policy_DenyNonVPCEAccess.png.png)

## 5.3 Verify the policy layers

From private EC2, main-bucket listing and allowed object operations should still work. Test the `other` bucket and confirm denial. From AWS Console outside the endpoint, try to open or download an object and confirm `AccessDenied`.

![AWS Console is denied object listing from outside the endpoint](/FCAJ_Report/images/5-Workshop/33_S3_Console_Denied_NonVPCE_Access.png.png)

Complete remaining scenarios in the [testing section](../../5.5-Policy/).

