---
title: "Bước 1 — Chuẩn bị IAM và S3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.4.1. </b> "
---

## 1.1 Chọn Region và chuẩn bị tên tài nguyên

Trên AWS Console, chọn **Asia Pacific (Singapore), `ap-southeast-1`** và giữ Region này xuyên suốt workshop. Tên bucket S3 phải duy nhất toàn cầu. Nếu cần đổi hậu tố tên bucket, cập nhật ARN tương ứng trong IAM Policy, Endpoint Policy và Bucket Policy.

> **Đối chiếu ảnh:** một số ảnh được cung cấp chụp trong Region Sydney (`ap-southeast-2`). Hãy dùng ảnh để tham khảo giao diện, còn Region và giá trị cấu hình của bài lab này là Singapore (`ap-southeast-1`).

## 1.2 Tạo IAM Policy tối thiểu

Mở **IAM → Policies → Create policy → JSON**, tạo policy `s3vault-dev-pol-ec2-s3` với quyền chỉ trên bucket chính:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListTargetBucketOnly",
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:ListBucketVersions"],
      "Resource": "arn:aws:s3:::s3vault-dev-bucket-main-sand-ap-southeast-1"
    },
    {
      "Sid": "ReadWriteObjectsOnly",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:GetObjectVersion", "s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::s3vault-dev-bucket-main-sand-ap-southeast-1/*"
    }
  ]
}
```

![Màn hình chọn policy hiện có khi thêm quyền cho role IAM](/FCAJ_Report/images/5-Workshop/00a_IAM_Create_Role_Select_Trusted_Entity_EC2.png.png)

## 1.3 Tạo IAM Role cho EC2

Trong **IAM → Roles → Create role**, chọn trusted entity **AWS service**, use case **EC2**, rồi gắn `s3vault-dev-pol-ec2-s3`. Đặt tên role `s3vault-dev-role-ec2-s3`.

![Màn hình chọn AWS service và use case EC2 làm trusted entity](/FCAJ_Report/images/5-Workshop/00b_IAM_Create_Role_Add_Permissions.png.png)

![Role s3vault-dev-role-ec2-s3 sau khi cấu hình policy](/FCAJ_Report/images/5-Workshop/01_IAM_Create_Role_s3vault-dev-role-ec2-s3.png.png)

**Kiểm chứng:** tab Permissions của role chỉ có policy `s3vault-dev-pol-ec2-s3`.

## 1.4 Tạo bucket chính và bật bảo vệ dữ liệu

Trong S3 tại `ap-southeast-1`, tạo bucket `s3vault-dev-bucket-main-sand-ap-southeast-1`. Giữ **Block all public access** bật và bật **Bucket Versioning**.

![Cấu hình tạo bucket S3 chính](/FCAJ_Report/images/5-Workshop/02_S3_Create_Main_Bucket_Config.png.png)

![Bật Block All Public Access và Versioning cho bucket chính](/FCAJ_Report/images/5-Workshop/03_S3_Main_Bucket_Security_Versioning.png.png)

Tải tệp mẫu `seed.txt` lên bucket chính.

![Tải seed.txt lên bucket chính thành công](/FCAJ_Report/images/5-Workshop/04_S3_Upload_seed_txt_Success.png.png)

## 1.5 Tạo bucket đối chứng

Tạo bucket `s3vault-dev-bucket-other-sand-ap-southeast-1` trong cùng Region và bật **Block all public access**. Bucket này dùng để xác nhận Endpoint Policy từ chối bucket ngoài phạm vi.

![Cấu hình tạo bucket S3 đối chứng](/FCAJ_Report/images/5-Workshop/05_S3_Create_Other_Bucket_Config.png.png)

## 1.6 Xác nhận tài nguyên

Cả hai bucket cần hiển thị trạng thái không public. Bucket chính cần có Versioning **Enabled** và object `seed.txt`.

