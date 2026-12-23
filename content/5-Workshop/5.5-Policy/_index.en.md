---
title: "Test scenarios"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

## Test objectives

This suite demonstrates two properties of `s3vault-dev`: valid reads and writes from EC2 through the S3 Gateway Endpoint, and isolation from the Internet, out-of-scope buckets, accidental deletion, and routing failures. Run `TC-01` through `TC-06` in order. Record the actual command and result with a screenshot or log for each case.

| Test ID | Objective | Action / command | Expected result |
| --- | --- | --- | --- |
| **TC-01** | Valid access through the Gateway Endpoint | From private EC2, upload an object and run `aws s3 ls s3://s3vault-dev-bucket-main-sand-ap-southeast-1 --region ap-southeast-1` | Upload and list succeed without a Public IP |
| **TC-02** | Verify Internet isolation | From `s3vault-dev-ec2-priv`, run `curl -I --connect-timeout 5 https://aws.amazon.com` | Connection times out |
| **TC-03** | Block S3 requests outside the Endpoint | From AWS Console, open/download `seed.txt`, or call S3 from a personal machine/CloudShell outside the VPC | `AccessDenied` from Bucket Policy `DenyNonVPCEAccess` |
| **TC-04** | Block an out-of-scope bucket | From private EC2, run `aws s3 ls s3://s3vault-dev-bucket-other-sand-ap-southeast-1 --region ap-southeast-1` | `AccessDenied` from the Endpoint Policy |
| **TC-05** | Recover an object using Versioning | Delete `test-upload.txt`, list versions, then download an older version using `--version-id` | Delete creates a Delete Marker; the older data version remains downloadable |
| **TC-06** | Verify Gateway Endpoint routing | Temporarily disassociate `s3vault-dev-rtb-priv` from the Gateway Endpoint, retry S3, then associate the Route Table again | S3 request times out while disassociated and works after reassociation |

## TC-01 — Valid access through the Gateway Endpoint

On `s3vault-dev-ec2-priv`, create and upload an object to the main bucket, then list the bucket:

```bash
echo "tc01 private endpoint" > tc01.txt
aws s3 cp tc01.txt s3://s3vault-dev-bucket-main-sand-ap-southeast-1/ --region ap-southeast-1
aws s3 ls s3://s3vault-dev-bucket-main-sand-ap-southeast-1 --region ap-southeast-1
```

Success confirms that the IAM Role, Route Table, Endpoint Policy, and Bucket Policy allow the valid path. The CLI does not necessarily print an HTTP status code, so keep the successful upload message and object listing as evidence.

![EC2 uploads and lists objects through the Gateway Endpoint](/FCAJ_Report/images/5-Workshop/24_EC2_Test_S3_List_And_Upload_Success.png.png)

## TC-02 — Verify Internet isolation

Run from the private EC2 instance:

```bash
curl -I --connect-timeout 5 https://aws.amazon.com
```

The request should time out because the VPC has no IGW, NAT Gateway, or public default route. Save the terminal output.

![Terminal check of the EC2 IAM Role and blocked Internet access](/FCAJ_Report/images/5-Workshop/21_EC2_Verify_IAM_Role_Metadata_And_Block_Internet.png.png)

## TC-03 — Block requests outside the VPC Endpoint

After applying Bucket Policy `DenyNonVPCEAccess`, try to open or download `seed.txt` from AWS Console outside the VPC. You can also test from a personal machine or CloudShell, as long as the request does not use the approved endpoint.

The expected result is `AccessDenied` because the request has no matching `aws:sourceVpce`. Do not use account-wide bucket listing as the sole evidence for TC-03, since the Endpoint Policy may separately deny `s3:ListAllMyBuckets`.

![AWS Console is denied object listing when the request bypasses the Endpoint](/FCAJ_Report/images/5-Workshop/33_S3_Console_Denied_NonVPCE_Access.png.png)

## TC-04 — Block the comparison bucket through the Endpoint

From private EC2, try to access the comparison bucket:

```bash
aws s3 ls s3://s3vault-dev-bucket-other-sand-ap-southeast-1 --region ap-southeast-1
```

The expected result is `AccessDenied`. The Endpoint Policy restricts requests through the Gateway Endpoint to the main bucket. The supplied image shows the policy configuration. Save the actual command output as evidence that the test ran.

![Endpoint Policy allows the main bucket and explicitly denies other buckets](/FCAJ_Report/images/5-Workshop/25_Endpoint_Edit_Policy_AllowMain_DenyOther.png.png)

## TC-05 — Recover an object by VersionId

Choose the test object `test-upload.txt` already uploaded to the versioned bucket. Run a normal delete without `--version-id`, then list its versions:

```bash
aws s3 rm s3://s3vault-dev-bucket-main-sand-ap-southeast-1/test-upload.txt --region ap-southeast-1
aws s3api list-object-versions \
  --bucket s3vault-dev-bucket-main-sand-ap-southeast-1 \
  --prefix test-upload.txt \
  --region ap-southeast-1
```

Find the older data version's `VersionId` under `Versions` and download that version:

```bash
aws s3api get-object \
  --bucket s3vault-dev-bucket-main-sand-ap-southeast-1 \
  --key test-upload.txt \
  --version-id <OLD_VERSION_ID> \
  --region ap-southeast-1 \
  recovered-test-upload.txt
```

A normal delete in a versioning-enabled bucket creates a Delete Marker. It does not permanently remove previous versions. Do not pass `--version-id` to the delete command in this test, as deleting a specific version permanently removes that version.

![Versioning is enabled on the main bucket](/FCAJ_Report/images/5-Workshop/03_S3_Main_Bucket_Security_Versioning.png.png)

The supplied image set has no `list-object-versions` or VersionId recovery result screenshot. Capture the actual terminal output to complete TC-05 evidence.

## TC-06 — Verify Gateway Endpoint routing

The prefix-list route created by a Gateway Endpoint is AWS-managed and cannot be deleted directly from the Route Table. To simulate an outage, open `s3vault-dev-vpce-s3-gw` and temporarily disassociate `s3vault-dev-rtb-priv`. AWS removes the endpoint route from that Route Table. From EC2, retry the S3 list with short timeouts:

```bash
aws s3 ls s3://s3vault-dev-bucket-main-sand-ap-southeast-1 \
  --region ap-southeast-1 \
  --cli-connect-timeout 5 \
  --cli-read-timeout 5
```

The request should fail because EC2 no longer has an S3 route and has no Internet path. Then associate `s3vault-dev-rtb-priv` with the endpoint again. AWS automatically recreates the prefix-list route. Run the list command once more to confirm S3 access is restored.

> **Note:** this interrupts S3 access for subnets using the Route Table. Perform this only in the lab and restore the association as soon as you have recorded the result.

![Route Table showing the S3 prefix-list route to the Gateway Endpoint](/FCAJ_Report/images/5-Workshop/29_RouteTable_Main_Priv_Verify_Peering_And_VPCE.png.png)

AWS documents that the endpoint route is added automatically and cannot be modified or deleted by itself. You can change which Route Tables are associated with the endpoint in the [AWS Gateway Endpoints documentation](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html).

## Record results and troubleshoot

For every test, record the test ID, time, command/request, actual result, and screenshot or log path. Keep access keys, session tokens, and sensitive data out of the report.

- **S3 timeout in TC-01:** check Region, subnet association, endpoint status, and prefix-list route.
- **AccessDenied in TC-01:** check the IAM Role, bucket name/ARN, Endpoint Policy, and `aws:sourceVpce` in the Bucket Policy.
- **TC-04 is not denied:** confirm the Endpoint Policy was saved and the request used the comparison bucket.
- **No older version in TC-05:** confirm Versioning was Enabled before uploading the test object.
- **S3 still works in TC-06:** check whether EC2 has another route or network path to S3.

After saving the evidence, continue to [resource cleanup](../5.6-Cleanup/).
