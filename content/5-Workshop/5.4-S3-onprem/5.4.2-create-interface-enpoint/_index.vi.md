---
title: "Bước 2 — Dựng VPC cô lập"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 4.4.2. </b> "
---

## 2.1 Tạo VPC

Mở **VPC → Your VPCs → Create VPC**, chọn **VPC only**. Tạo `s3vault-dev-vpc-main` với IPv4 CIDR `10.10.0.0/16` và tenancy **Default**. Sau khi tạo, bật **DNS resolution** và **DNS hostnames** trong VPC settings. Không tạo hoặc gắn Internet Gateway hay NAT Gateway.

![Tạo VPC s3vault-dev-vpc-main với CIDR 10.10.0.0/16](/FCAJ_Report/images/5-Workshop/06_VPC_Create_s3vault-dev-vpc-main.png.png)

![Chi tiết VPC sau khi tạo](/FCAJ_Report/images/5-Workshop/07_VPC_Created_Details_ResourceMap.png.png)

Trong ảnh mẫu, DNS hostnames đang Disabled. Hãy bật cả DNS resolution và DNS hostnames theo yêu cầu ở trên.

## 2.2 Tạo hai private subnet ở hai AZ

Trong VPC `s3vault-dev-vpc-main`, tạo hai subnet:

- `s3vault-dev-snet-priv-a` — `10.10.1.0/24`, AZ `ap-southeast-1a`.
- `s3vault-dev-snet-priv-b` — `10.10.2.0/24`, AZ `ap-southeast-1b`.

![Tạo subnet s3vault-dev-snet-priv-a](/FCAJ_Report/images/5-Workshop/08_Subnet_Create_s3vault-dev-snet-priv-a.png.png)

![Tạo subnet s3vault-dev-snet-priv-b](/FCAJ_Report/images/5-Workshop/09_Subnet_Create_s3vault-dev-snet-priv-b.png.png)

> **Đối chiếu ảnh:** ảnh subnet được cung cấp thể hiện AZ thuộc `ap-southeast-2` và có thể cùng AZ. Khi triển khai theo bài lab, chọn hai AZ riêng `ap-southeast-1a` và `ap-southeast-1b`.

## 2.3 Tắt tự động gán Public IPv4

Mở từng subnet và vào **Actions → Edit subnet settings**. Bỏ chọn **Enable auto-assign public IPv4 address** cho cả hai subnet.

![Thiết lập auto-assign Public IPv4 của subnet](/FCAJ_Report/images/5-Workshop/10_Subnet_Edit_AutoAssign_PublicIP_priv-a.png.png)

Trong ảnh mẫu, ô tự gán Public IPv4 còn được chọn. Hãy bỏ chọn ô này khi làm theo.

## 2.4 Tạo Route Table riêng và liên kết subnet

Tạo route table `s3vault-dev-rtb-priv` trong VPC chính. Liên kết cả hai private subnet với route table. Ở giai đoạn này, tab Routes chỉ có route `10.10.0.0/16 → local`.

![Tạo route table riêng cho subnet private](/FCAJ_Report/images/5-Workshop/11_RouteTable_Create_s3vault-dev-rtb-priv.png.png)

![Liên kết hai private subnet với route table](/FCAJ_Report/images/5-Workshop/12_RouteTable_Associate_Private_Subnets.png.png)

## 2.5 Tạo Security Group cho EICE và EC2

Tạo `s3vault-dev-sg-eice` trong VPC chính. Không cần inbound rule. Xóa outbound mặc định và chỉ cho phép TCP/22 tới `10.10.0.0/16`.

![Tạo Security Group cho EC2 Instance Connect Endpoint](/FCAJ_Report/images/5-Workshop/13_SG_Create_s3vault-dev-sg-eice.png.png)

Tạo `s3vault-dev-sg-ec2`. Inbound chỉ cho phép SSH TCP/22 từ Security Group `s3vault-dev-sg-eice`. Không mở SSH từ `0.0.0.0/0`. Có thể giữ HTTPS outbound TCP/443 theo cấu hình lab, lưu ý route table vẫn không có đường ra Internet.

![Tạo Security Group cho EC2 và giới hạn SSH theo nguồn EICE](/FCAJ_Report/images/5-Workshop/14_SG_Create_s3vault-dev-sg-ec2.png.png)

**Kiểm chứng:** VPC không gắn IGW/NAT; hai subnet tắt auto-assign Public IPv4; route table chỉ có route local; không có inbound rule từ `0.0.0.0/0`.



