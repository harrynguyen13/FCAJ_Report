---
title: "Dọn dẹp tài nguyên"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 4.6. </b> "
---

## Thời điểm dọn dẹp

Thực hiện dọn dẹp sau khi hoàn tất lượt chạy nháp đầu tiên và sau khi đã quay/chụp đủ minh chứng ở lượt thực hiện chính thức. Làm theo thứ tự phụ thuộc bên dưới để tránh lỗi `DependencyViolation` và hạn chế chi phí phát sinh.

## 1. Xóa VPC Endpoint và VPC Peering

Trong **VPC → Endpoints**, xóa các endpoint theo thứ tự:

1. `s3vault-dev-vpce-s3-if` nếu đã triển khai nhánh mở rộng on-premises.
2. `s3vault-dev-vpce-s3-gw`.
3. `s3vault-dev-eice-ssh`.

Chờ các ENI liên quan được giải phóng hoàn toàn. Interface Endpoint có thể phát sinh phí theo giờ, nên xóa ngay sau khi hoàn thành kiểm thử mở rộng.

Tiếp theo, vào **VPC → Peering connections** và xóa `s3vault-dev-pcx-onprem` nếu đã tạo.

## 2. Terminate các máy chủ EC2

Vào **EC2 → Instances**, chọn `s3vault-dev-ec2-priv` và `s3vault-dev-ec2-onprem` nếu có. Chọn **Instance state → Terminate instance** và chờ trạng thái chuyển hẳn sang **Terminated** trước khi xóa VPC.

## 3. Làm rỗng và xóa S3 Bucket

Lần lượt xử lý hai bucket:

- `s3vault-dev-bucket-main-sand-ap-southeast-1`
- `s3vault-dev-bucket-other-sand-ap-southeast-1`

Nếu cần, vào **Permissions → Bucket policy** và xóa policy `DenyNonVPCEAccess` trước khi thao tác. Quay lại tab **Objects**, nhấn **Empty**. Với bucket chính đã bật Versioning, bảo đảm xóa toàn bộ phiên bản cũ và Delete Marker, gồm marker được tạo trong `TC-05`. Có thể bật **Show versions** để kiểm tra các phiên bản còn lại.

Khi bucket đã rỗng hoàn toàn, nhấn **Delete bucket** và nhập đúng tên bucket để xác nhận.

## 4. Xóa VPC và thành phần mạng

Vào **VPC → Your VPCs**, chọn `s3vault-dev-vpc-main` và `s3vault-dev-vpc-onprem` nếu có, rồi chọn **Actions → Delete VPC**. AWS sẽ gỡ các subnet, route table và security group thuộc VPC khi đủ điều kiện.

Nếu gặp `DependencyViolation`, vào **EC2 → Network Interfaces**, lọc theo VPC ID và kiểm tra ENI còn sót của `s3vault-dev-eice-ssh` hoặc `s3vault-dev-vpce-s3-if`. Chờ endpoint và ENI được giải phóng rồi thử xóa VPC lại.

## 5. Xóa tài nguyên IAM

Sau khi EC2 đã terminate, vào **IAM → Roles** và xóa `s3vault-dev-role-ec2-s3`. Sau đó vào **IAM → Policies** và xóa policy do nhóm tạo `s3vault-dev-pol-ec2-s3` nếu policy không còn được role hay tài nguyên nào sử dụng.

## Kiểm chứng hoàn tất

Tại Region `ap-southeast-1`, rà soát **VPC → Endpoints**, **EC2 → Instances / Elastic IPs** và **S3 → Buckets** để xác nhận không còn tài nguyên `s3vault-dev-*` cần dọn.
