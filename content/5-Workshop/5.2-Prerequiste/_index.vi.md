---
title: "Prerequisite (Điều kiện tiên quyết)"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

## Tài khoản và kiến thức cần có

- Tài khoản AWS được cấp quyền tạo IAM policy/role, S3, VPC, subnet, route table, security group, EC2 và VPC endpoint.
- Chọn region **Asia Pacific (Singapore), `ap-southeast-1`** trước khi bắt đầu.
- Có kiến thức cơ bản về CIDR/subnet, định tuyến, security group, JSON policy và AWS CLI.
- Có trình duyệt truy cập AWS Console. Có thể dùng draw.io/Excalidraw để trình bày sơ đồ.

## Quy ước tên tài nguyên

Tiền tố thống nhất: `s3vault-dev-`. Gắn tag: `Project=s3vault`, `Env=dev`, `Component=storage-isolation`, `Owner=<tên>`.

| Tài nguyên | Tên / cấu hình |
| --- | --- |
| VPC | `s3vault-dev-vpc-main`, `10.10.0.0/16` |
| Private subnet A/B | `s3vault-dev-snet-priv-a` `10.10.1.0/24`; `s3vault-dev-snet-priv-b` `10.10.2.0/24` |
| Route table | `s3vault-dev-rtb-priv` |
| Security groups | `s3vault-dev-sg-ec2`, `s3vault-dev-sg-eice` |
| EICE | `s3vault-dev-eice-ssh` |
| EC2 | `s3vault-dev-ec2-priv`, Amazon Linux 2023, không Public IP |
| Gateway Endpoint | `s3vault-dev-vpce-s3-gw` |
| IAM policy/role | `s3vault-dev-pol-ec2-s3`, `s3vault-dev-role-ec2-s3` |
| Bucket chính | `s3vault-dev-bucket-main-sand-ap-southeast-1` |
| Bucket đối chứng | `s3vault-dev-bucket-other-sand-ap-southeast-1` |

Bucket name phải duy nhất toàn cầu. Nếu tên mẫu đã được dùng, thay hậu tố `sand` và cập nhật mọi ARN, policy, lệnh CLI tương ứng. Chọn hai AZ trong Singapore cho subnet A/B.

## Lưu ý an toàn và chi phí

- Không hard-code Access Key/Secret Key; EC2 dùng Instance Profile.
- Không mở SSH từ `0.0.0.0/0`; chỉ nhận TCP/22 từ security group EICE.
- Không thêm IGW, NAT hoặc default route ra Internet vào VPC cô lập.
- Interface Endpoint, EICE và tài nguyên mạng mở rộng có thể phát sinh phí. Xóa những tài nguyên không còn dùng sau khi kiểm thử.
- Bucket Policy có Explicit Deny có thể chặn truy cập từ Console. Chỉ áp dụng Deny cho các action dữ liệu đã xác định và giữ quyền quản trị policy phù hợp.
