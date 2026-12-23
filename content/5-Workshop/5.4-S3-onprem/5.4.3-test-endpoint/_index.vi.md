---
title: "Bước 4 — Tạo S3 Gateway Endpoint và kiểm tra luồng"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 4.4.4. </b> "
---

## 4.1 Tạo S3 Gateway Endpoint

Trong **VPC → Endpoints → Create endpoint**, đặt tên `s3vault-dev-vpce-s3-gw`. Chọn **AWS services**, lọc dịch vụ S3 và chọn `com.amazonaws.ap-southeast-1.s3` loại **Gateway**.

![Chọn dịch vụ S3 Gateway khi tạo endpoint](/FCAJ_Report/images/5-Workshop/22_Endpoint_Create_S3_Gateway_Service.png.png)

Chọn VPC `s3vault-dev-vpc-main` và route table `s3vault-dev-rtb-priv`. Giữ Full access cho lần kiểm tra kết nối ban đầu, sau đó tạo endpoint và chờ trạng thái Available.

![Liên kết S3 Gateway Endpoint với route table private](/FCAJ_Report/images/5-Workshop/23_Endpoint_Create_S3_Gateway_VPC_RouteTable.png.png)

## 4.2 Kiểm tra route được tạo tự động

Trong `s3vault-dev-rtb-priv` → **Routes**, xác nhận AWS đã thêm route đích là S3 prefix list `pl-...` với target là `vpce-...`. Gateway Endpoint không tạo ENI trong subnet. Ghi lại ID endpoint để dùng trong Bucket Policy ở bước 5.

## 4.3 Kiểm tra đọc và ghi S3 từ EC2

Trên terminal của `s3vault-dev-ec2-priv`, chạy:

```bash
echo "hello private s3" > test-upload.txt
aws s3 ls s3://s3vault-dev-bucket-main-sand-ap-southeast-1 --region ap-southeast-1
aws s3 cp test-upload.txt s3://s3vault-dev-bucket-main-sand-ap-southeast-1/ --region ap-southeast-1
curl -I --connect-timeout 5 https://aws.amazon.com
```

Kết quả mong đợi là lệnh list thấy `seed.txt`, upload hoàn tất, còn curl tới Internet timeout.

![EC2 đọc và tải object lên S3 qua Gateway Endpoint](/FCAJ_Report/images/5-Workshop/24_EC2_Test_S3_List_And_Upload_Success.png.png)

