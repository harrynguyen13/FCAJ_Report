---
title: "Bước 5 — Áp dụng Endpoint Policy và Bucket Policy"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 4.4.5. </b> "
---

## 5.1 Giới hạn truy cập bằng VPC Endpoint Policy

Mở **VPC → Endpoints → `s3vault-dev-vpce-s3-gw` → Policy → Edit policy**. Policy dưới đây cho phép các thao tác cần thiết với bucket chính và Explicit Deny bucket ngoài phạm vi:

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

![Endpoint Policy cho phép bucket chính và chặn bucket khác](/FCAJ_Report/images/5-Workshop/25_Endpoint_Edit_Policy_AllowMain_DenyOther.png.png)

Khi kiểm tra, chỉ rõ tên bucket bằng `aws s3 ls s3://<bucket>`. Lệnh `aws s3 ls` không kèm bucket gọi `s3:ListAllMyBuckets` và có thể bị Endpoint Policy chặn đúng như thiết kế.

## 5.2 Yêu cầu truy cập bucket qua endpoint đã duyệt

Mở bucket chính → **Permissions → Bucket policy → Edit**. Thay `VPCE_GW_ID` bằng ID thực tế của Gateway Endpoint `vpce-...`:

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

Chỉ giới hạn các action dữ liệu trong statement Deny để tránh tự khóa quyền quản trị bucket policy.

![Bucket Policy DenyNonVPCEAccess dùng điều kiện aws:sourceVpce](/FCAJ_Report/images/5-Workshop/26_S3_Bucket_Policy_DenyNonVPCEAccess.png.png)

## 5.3 Xác minh các lớp policy

Từ EC2 private, lệnh list bucket chính và thao tác object được cho phép vẫn thành công. Thử truy cập bucket `other` qua endpoint để xác nhận bị từ chối. Từ AWS Console bên ngoài endpoint, thử mở hoặc tải object để xác nhận data request bị `AccessDenied`.

![AWS Console từ ngoài endpoint bị từ chối liệt kê object](/FCAJ_Report/images/5-Workshop/33_S3_Console_Denied_NonVPCE_Access.png.png)

Hoàn tất các tình huống còn lại tại [mục kiểm thử](../../5.5-Policy/).

