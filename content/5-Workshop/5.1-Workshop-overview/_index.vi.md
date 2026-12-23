---
title: "Overview (Tổng quan)"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

## Mục đích

Dự án kỹ thuật trọng tâm của nhóm trong chương trình AWS First Cloud AI Journey (FCAJ) là xây dựng **Hệ thống Lưu trữ Nội bộ Cô lập khỏi Internet với S3 VPC Endpoint (`s3vault-dev`)**. Mục tiêu là cho phép máy chủ nội bộ truy cập Amazon S3 hoàn toàn qua mạng riêng của AWS, không phụ thuộc Internet công cộng hoặc NAT Gateway. Thiết kế hướng tới giảm bề mặt tấn công, hạn chế rủi ro lộ dữ liệu và tối ưu chi phí truyền tải.

## Quy ước tài nguyên và dịch vụ

Tài nguyên tuân thủ quy ước đặt tên `{project}-{env}-{type}-{component}`, với tiền tố `s3vault-dev-*`. Bộ tag áp dụng gồm `Project=s3vault`, `Env=dev`, `Component=storage-isolation` và `Owner=ten-cua-ban`.

| Dịch vụ | Vai trò trong hệ thống |
| --- | --- |
| **Amazon VPC** | Cô lập mạng nội bộ (`10.10.0.0/16`, không IGW/NAT) với 2 Private Subnet Multi-AZ, Route Table và Security Group. Điều hướng lưu lượng S3 qua Gateway Endpoint, kèm nhánh mở rộng Interface Endpoint và VPC Peering khi giả lập on-premises. |
| **Amazon EC2** | Vận hành máy chủ nội bộ trong Private Subnet không có Public IP, truy cập quản trị an toàn qua EC2 Instance Connect Endpoint. Đây là nơi thực thi kiểm thử đọc/ghi S3 và xác minh cô lập Internet. |
| **Amazon S3** | Lưu trữ đối tượng tập trung ngoài VPC (bucket chính và bucket đối chứng), bật Block All Public Access và Versioning để chống xóa nhầm hoặc ghi đè. Áp dụng Bucket Policy (`DenyNonVPCEAccess`) để chặn truy cập ngoài Endpoint. |
| **AWS IAM** | Cấp quyền theo nguyên tắc Least Privilege qua Role/Instance Profile thay cho khóa tĩnh trên EC2. Kết hợp với VPC Endpoint Policy và S3 Bucket Policy (Explicit Deny) tạo cơ chế bảo mật hai lớp. |

## Kiến trúc mạng cô lập

VPC riêng sử dụng CIDR `10.10.0.0/16`, chia thành hai private subnet ở hai Availability Zone `ap-southeast-1a` và `ap-southeast-1b`. Mạng không gắn Internet Gateway (IGW) hay NAT Gateway. EC2 không có địa chỉ IP Public. Quản trị máy chủ qua EC2 Instance Connect Endpoint `s3vault-dev-eice-ssh`.

S3 Gateway Endpoint `s3vault-dev-vpce-s3-gw` được gắn vào Route Table nội bộ để định tuyến lưu lượng tới S3 qua backbone AWS. Nhánh mở rộng tùy chọn khảo sát S3 Interface Endpoint và kết nối VPC Peering để mô phỏng tình huống mạng lai/on-premises.

## Kiểm soát truy cập nhiều lớp

EC2 nhận quyền qua IAM Role và Instance Profile theo nguyên tắc đặc quyền tối thiểu, không lưu Access Key/Secret Key tĩnh trên máy chủ. Hai lớp chính sách tiếp tục giới hạn đường truy cập:

- **VPC Endpoint Policy** chỉ cho phép bucket chính và chặn tường minh các bucket khác.
- **S3 Bucket Policy (`DenyNonVPCEAccess`)** từ chối truy cập dữ liệu không đi qua VPC Endpoint, bao gồm truy cập từ AWS Console bên ngoài endpoint.

Cả hai bucket bật `Block All Public Access`. Bucket chính bật `Bucket Versioning` để hỗ trợ phục hồi khi dữ liệu bị ghi đè hoặc xóa nhầm.

## Sơ đồ kiến trúc

![Sơ đồ kiến trúc AWS cho hệ thống S3 cô lập Internet, dự án s3vault-dev](/FCAJ_Report/images/2-Proposal/use_case.png)

*Sơ đồ thể hiện luồng quản trị qua EC2 Instance Connect Endpoint, luồng dữ liệu S3 qua Gateway Endpoint và các lớp policy bảo vệ.*

## Kiểm thử và kết quả mong đợi

Thiết kế được xác minh qua sáu kịch bản `TC-01` đến `TC-06`, bao gồm đọc/ghi hợp lệ, xác nhận không có đường ra Internet, từ chối truy cập ngoài Endpoint hoặc tới bucket không được phép, khôi phục dữ liệu theo `VersionId` và kiểm tra định tuyến Route Table.

Kết quả mong đợi là EC2 không truy cập Internet công cộng nhưng vẫn thao tác được với bucket được cho phép qua endpoint. Yêu cầu trái chính sách hoặc đi sai đường kết nối phải bị từ chối. Ghi lại kết quả các bài kiểm thử trước khi dọn dẹp tài nguyên.

