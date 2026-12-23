---
title: "Mô tả kiến trúc hệ thống"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

## Sơ đồ luồng chính

```text
s3vault-dev-ec2-priv (10.10.1.x, Private Subnet, không Public IP)
  -> s3vault-dev-rtb-priv (Route Table nội bộ, có route prefix list pl-xxxxxxxx)
  -> s3vault-dev-vpce-s3-gw (S3 Gateway Endpoint, không tạo ENI trong subnet)
  -> s3vault-dev-bucket-main-sand-ap-southeast-1 (Amazon S3, ngoài VPC, Region ap-southeast-1)
```

S3 Gateway Endpoint không cấp phát network interface (ENI) hay địa chỉ IP riêng trong subnet. Khi endpoint được liên kết với `s3vault-dev-rtb-priv`, AWS tự động bổ sung route trỏ tới prefix list của dịch vụ S3 (`pl-xxxxxxxx`). Yêu cầu đọc/ghi từ máy chủ nội bộ đi trên backbone AWS mà không cần Internet Gateway (IGW), NAT Gateway hay tuyến mặc định `0.0.0.0/0` ra Internet. Amazon S3 là dịch vụ cấp Region nằm ngoài VPC, nên quyền truy cập được kiểm soát bằng IAM và Resource Policy.

## Thành phần

| Thành phần | Vai trò trong kiến trúc |
| --- | --- |
| **VPC `10.10.0.0/16`** | Ranh giới mạng cô lập `s3vault-dev-vpc-main`, bật DNS resolution/hostnames và không gắn IGW hoặc NAT Gateway. |
| **Hai private subnet** | `s3vault-dev-snet-priv-a` (`10.10.1.0/24`, `ap-southeast-1a`) và `s3vault-dev-snet-priv-b` (`10.10.2.0/24`, `ap-southeast-1b`) tạo mô hình Multi-AZ, cô lập lỗi và tách máy chủ khỏi mạng công cộng. |
| **Route table riêng** | `s3vault-dev-rtb-priv` giữ route `local` cho `10.10.0.0/16` và route prefix list S3 sau khi gắn Gateway Endpoint, không có tuyến công cộng. |
| **EC2 + IAM Role** | `s3vault-dev-ec2-priv` chạy Amazon Linux 2023 (`t3.micro`/`t2.micro`) trong private subnet, tắt Public IP và nhận thông tin xác thực tạm thời qua Instance Profile thay cho access key tĩnh. |
| **EICE** | `s3vault-dev-eice-ssh` cung cấp kênh SSH riêng tư tới EC2 không Public IP, không cần mở SSH ra Internet hoặc dùng bastion công khai. |
| **Gateway Endpoint** | `s3vault-dev-vpce-s3-gw` đưa HTTPS từ subnet tới S3 qua mạng AWS và là điểm áp dụng Endpoint Policy. |
| **S3 bucket** | Hai bucket `main` và `other` đối chứng nằm ngoài VPC. Cả hai bật Block All Public Access. Bucket chính bật Versioning để khôi phục theo `VersionId` khi xóa nhầm hoặc ghi đè. |

## Các lớp bảo vệ

- **Network isolation:** VPC không có IGW/NAT và Route Table không có default route `0.0.0.0/0`. Các lệnh gọi Internet như `curl -I https://aws.amazon.com` sẽ timeout.
- **Security group:** `s3vault-dev-sg-ec2` chỉ cho phép SSH (TCP/22) từ `s3vault-dev-sg-eice`. Không mở SSH từ `0.0.0.0/0`. Security Group của EICE chỉ cho outbound nội bộ cần thiết.
- **IAM identity policy:** `s3vault-dev-pol-ec2-s3` áp dụng Least Privilege, chỉ cho phép liệt kê bucket chính và thao tác object/version cần thiết trên ARN bucket đó.
- **Endpoint Policy:** gắn vào `s3vault-dev-vpce-s3-gw` để giới hạn tài nguyên được phép truy cập qua endpoint và chặn bucket ngoài phạm vi, như bucket đối chứng trong `TC-04`.
- **Bucket Policy:** điều kiện `aws:sourceVpce` trong `DenyNonVPCEAccess` từ chối data request không đi qua endpoint được phép. Explicit Deny ưu tiên cao hơn Allow. Giới hạn policy vào nhóm action dữ liệu để tránh khóa quyền quản trị.

## Nhánh Interface Endpoint (tùy chọn)

Để mô phỏng truy cập từ on-premises hoặc mạng lai, S3 Interface Endpoint `s3vault-dev-vpce-s3-if` tạo ENI mang private IP trong subnet và cung cấp regional/endpoint DNS name. Nhánh này đi qua ENI thay vì prefix list trong Route Table, nên cần có network path như VPC Peering, Site-to-Site VPN hoặc Direct Connect, route hai chiều giữa các CIDR, Security Group cho HTTPS (TCP/443) và DNS forwarding/Resolver phù hợp. Một Interface Endpoint riêng lẻ không tự tạo kết nối từ on-premises vào VPC.

## Sơ đồ kiến trúc

![Sơ đồ kiến trúc AWS cho hệ thống S3 cô lập Internet, dự án s3vault-dev](/FCAJ_Report/images/2-Proposal/use_case.png)

*Sơ đồ thể hiện luồng quản trị, đường truy cập S3 qua Gateway Endpoint và các lớp kiểm soát bảo mật.*
