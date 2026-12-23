---
title: "Bước 3 — Triển khai EC2 private và kết nối qua EICE"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 4.4.3. </b> "
---

## 3.1 Tạo EC2 Instance Connect Endpoint

Mở **VPC → Endpoints → Create endpoint**, chọn loại **EC2 Instance Connect Endpoint**, VPC `s3vault-dev-vpc-main`, subnet `s3vault-dev-snet-priv-a` và Security Group `s3vault-dev-sg-eice`. Đặt tên `s3vault-dev-eice-ssh`.

![Cấu hình EICE s3vault-dev-eice-ssh](/FCAJ_Report/images/5-Workshop/15_Endpoint_Create_EICE_s3vault-dev-eice-ssh.png.png)

Chờ trạng thái endpoint chuyển từ Pending sang **Available**.

![Endpoint EICE vừa tạo, đang Pending](/FCAJ_Report/images/5-Workshop/16_Endpoint_Created_EICE_Pending.png.png)

## 3.2 Khởi chạy EC2 không có Public IP

Mở **EC2 → Launch instance**. Đặt tên `s3vault-dev-ec2-priv`, chọn Amazon Linux 2023 và loại `t3.micro` hoặc `t2.micro` nếu phù hợp tài khoản.

![Chọn AMI và instance type cho EC2](/FCAJ_Report/images/5-Workshop/17_EC2_Launch_AMI_InstanceType.png.png)

Trong Network settings, chọn VPC chính, subnet `s3vault-dev-snet-priv-a`, tắt **Auto-assign public IP** và gắn `s3vault-dev-sg-ec2`.

![Cấu hình mạng EC2 trong private subnet](/FCAJ_Report/images/5-Workshop/18_EC2_Launch_Network_Settings.png.png)

Trong Advanced details, chọn IAM instance profile `s3vault-dev-role-ec2-s3`.

![Gắn Instance Profile s3vault-dev-role-ec2-s3 vào EC2](/FCAJ_Report/images/5-Workshop/19_EC2_Launch_IAM_Instance_Profile.png.png)

**Kiểm chứng:** instance ở trạng thái Running và Public IPv4 address để trống.

## 3.3 Kết nối tới EC2 qua EICE

Chọn instance → **Connect → EC2 Instance Connect** → **Connect using EC2 Instance Connect Endpoint**. Chọn endpoint `s3vault-dev-eice-ssh` và kết nối.

![Kết nối EC2 private qua EC2 Instance Connect Endpoint](/FCAJ_Report/images/5-Workshop/20_EC2_Connect_Via_EICE_Endpoint.png.png)

## 3.4 Xác minh IAM Role và chặn Internet

Trong terminal của EC2, lấy thông tin role qua Instance Metadata Service và thử truy cập Internet:

```bash
TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
curl -sH "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/
curl -I --connect-timeout 5 https://aws.amazon.com
```

Dòng metadata cần trả về `s3vault-dev-role-ec2-s3`. Lệnh curl tới Internet cần timeout. Trước khi hoàn thành bước 4, truy cập S3 cũng chưa đi được vì chưa có Gateway Endpoint.

![Terminal kiểm tra IAM Role và kết nối Internet bị chặn](/FCAJ_Report/images/5-Workshop/21_EC2_Verify_IAM_Role_Metadata_And_Block_Internet.png.png)

