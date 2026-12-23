---
title: "Bước 6 — Mô phỏng on-premises với Interface Endpoint (tùy chọn)"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 4.4.6. </b> "
---

Phần này là nhánh mở rộng. Chỉ thực hiện nếu cần mô phỏng kết nối từ VPC on-premises. VPC Peering là mô hình giả lập kết nối mạng, không phải kết nối từ trung tâm dữ liệu thực.

> **Đối chiếu ảnh:** các ảnh Peering/Route Table trong bộ được chụp tại `ap-southeast-2`. Khi làm theo quy trình này, chọn Region `ap-southeast-1` như đã nêu ở Bước 1.

## 6.1 Tạo VPC on-premises và Peering

Tạo VPC `s3vault-dev-vpc-onprem` với CIDR `10.20.0.0/16`, không trùng `10.10.0.0/16`. Tạo subnet `10.20.1.0/24`, sau đó tạo peering `s3vault-dev-pcx-onprem` giữa VPC on-premises và VPC chính. Chấp nhận yêu cầu peering để trạng thái thành **Active**.

![Tạo VPC Peering s3vault-dev-pcx-onprem](/FCAJ_Report/images/5-Workshop/27_VPC_Peering_Create_s3vault-dev-pcx-onprem.png.png)

![Xác nhận VPC Peering ở trạng thái Active](/FCAJ_Report/images/5-Workshop/28_VPC_Peering_Established_Active.png.png)

## 6.2 Thêm route hai chiều

Trong route table private của VPC chính, thêm route tới `10.20.0.0/16` qua peering. Trong route table của VPC on-premises, thêm route tới `10.10.0.0/16` qua cùng peering.

![Route table VPC chính có route S3 Endpoint và VPC Peering](/FCAJ_Report/images/5-Workshop/29_RouteTable_Main_Priv_Verify_Peering_And_VPCE.png.png)

![Thêm route về VPC chính vào route table on-premises](/FCAJ_Report/images/5-Workshop/30_RouteTable_OnPrem_Edit_Add_Peering_Route.png.png)

![Xác nhận các route Peering đã Active](/FCAJ_Report/images/5-Workshop/31_RouteTable_OnPrem_Updated_Routes_Active.png.png)

## 6.3 Tạo S3 Interface Endpoint

Trong VPC chính, tạo Interface Endpoint `s3vault-dev-vpce-s3-if` cho dịch vụ `com.amazonaws.ap-southeast-1.s3`, đặt trong subnet phù hợp và gắn Security Group cho phép HTTPS TCP/443 từ CIDR nguồn cần thiết. Khi dùng song song với Gateway Endpoint, tắt **Enable DNS name** nếu cấu hình Region yêu cầu để tránh xung đột DNS. Ghi lại DNS name riêng của Interface Endpoint.

Ảnh trong bộ hiện có không minh họa màn hình tạo S3 Interface Endpoint. Sau khi tạo, kiểm tra endpoint ở trạng thái Available và ghi lại ID `vpce-...`.

## 6.4 Cho phép hai endpoint trong Bucket Policy

Cập nhật điều kiện `aws:sourceVpce` của Bucket Policy để cho phép cả Gateway và Interface Endpoint, bằng cách dùng danh sách hai ID:

```json
"aws:sourceVpce": ["VPCE_GW_ID", "VPCE_IF_ID"]
```

Giữ nguyên Explicit Deny đối với mọi request không xuất phát từ hai endpoint đã duyệt.

## 6.5 Kiểm tra từ EC2 giả lập on-premises

Tạo hoặc dùng `s3vault-dev-ec2-onprem` trong subnet `10.20.1.0/24`, gắn IAM Role có quyền phù hợp và Security Group cho phép HTTPS tới Interface Endpoint. Từ máy này, gọi S3 bằng DNS name của Interface Endpoint, ví dụ:

```bash
aws s3 ls s3://s3vault-dev-bucket-main-sand-ap-southeast-1 \
  --region ap-southeast-1 \
  --endpoint-url https://bucket.<dns-interface-endpoint>
```

![Ảnh terminal kiểm tra máy EC2 on-premises và trạng thái kết nối](/FCAJ_Report/images/5-Workshop/32_EC2_OnPrem_Verify_Block_Internet_And_IAM_Role.png.png)

Ảnh terminal được cung cấp có lệnh metadata timeout. Hãy xác minh lại IAM Role và kết quả S3 thực tế trên máy lab trước khi ghi nhận nhánh này thành công.

## 6.6 Hoàn tất nhánh mở rộng

Chỉ giữ Interface Endpoint và VPC Peering trong thời gian cần thiết cho workshop. Sau khi chụp bằng chứng, xóa các tài nguyên mở rộng theo [hướng dẫn dọn dẹp](../../5.6-Cleanup/).


