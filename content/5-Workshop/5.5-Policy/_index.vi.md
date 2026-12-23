---
title: "Kịch bản kiểm thử"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

## Mục tiêu kiểm thử

Bộ kiểm thử chứng minh hai đặc tính của `s3vault-dev`: luồng đọc/ghi hợp lệ từ EC2 qua S3 Gateway Endpoint và khả năng cô lập trước Internet, bucket ngoài phạm vi, xóa nhầm và lỗi định tuyến. Chạy lần lượt `TC-01` đến `TC-06`, lưu lệnh và kết quả thực tế cùng ảnh chụp hoặc log.

| Mã TC | Mục tiêu kiểm thử | Thao tác / lệnh thực hiện | Kết quả mong đợi |
| --- | --- | --- | --- |
| **TC-01** | Truy cập hợp lệ qua Gateway Endpoint | Từ EC2 private, tải object lên rồi chạy `aws s3 ls s3://s3vault-dev-bucket-main-sand-ap-southeast-1 --region ap-southeast-1` | Lệnh upload và list thành công, dù EC2 không có Public IP |
| **TC-02** | Xác minh cô lập Internet | Từ `s3vault-dev-ec2-priv`, chạy `curl -I --connect-timeout 5 https://aws.amazon.com` | Kết nối timeout |
| **TC-03** | Chặn truy cập S3 ngoài Endpoint | Từ AWS Console, mở/tải `seed.txt`; hoặc gọi S3 từ máy cá nhân/CloudShell ngoài VPC | `AccessDenied` do Bucket Policy `DenyNonVPCEAccess` |
| **TC-04** | Chặn bucket ngoài phạm vi | Từ EC2 private, chạy `aws s3 ls s3://s3vault-dev-bucket-other-sand-ap-southeast-1 --region ap-southeast-1` | `AccessDenied` theo Endpoint Policy |
| **TC-05** | Phục hồi object nhờ Versioning | Xóa `test-upload.txt`, liệt kê versions, tải một version cũ bằng `--version-id` | Lệnh xóa tạo Delete Marker; version dữ liệu cũ vẫn tải được |
| **TC-06** | Kiểm chứng route Gateway Endpoint | Tạm bỏ liên kết `s3vault-dev-rtb-priv` khỏi Gateway Endpoint, thử lại lệnh S3, rồi liên kết Route Table lại | Khi bỏ liên kết, S3 request timeout; sau khi liên kết lại, request thành công |

## TC-01 — Truy cập hợp lệ qua Gateway Endpoint

Trên `s3vault-dev-ec2-priv`, tạo và tải một object lên bucket chính, sau đó liệt kê bucket:

```bash
echo "tc01 private endpoint" > tc01.txt
aws s3 cp tc01.txt s3://s3vault-dev-bucket-main-sand-ap-southeast-1/ --region ap-southeast-1
aws s3 ls s3://s3vault-dev-bucket-main-sand-ap-southeast-1 --region ap-southeast-1
```

Kết quả thành công xác nhận IAM Role, route table, Endpoint Policy và Bucket Policy cho phép luồng hợp lệ. CLI không nhất thiết hiển thị mã HTTP, vì vậy hãy lưu thông báo upload và danh sách object làm bằng chứng.

![EC2 tải object lên và liệt kê bucket qua Gateway Endpoint](/FCAJ_Report/images/5-Workshop/24_EC2_Test_S3_List_And_Upload_Success.png.png)

## TC-02 — Xác minh cô lập Internet

Chạy từ EC2 private:

```bash
curl -I --connect-timeout 5 https://aws.amazon.com
```

Yêu cầu phải timeout do VPC không có IGW, NAT Gateway hoặc default route công cộng. Ghi lại kết quả terminal.

![Terminal cho thấy Internet bị chặn trong khi role của EC2 được kiểm tra](/FCAJ_Report/images/5-Workshop/21_EC2_Verify_IAM_Role_Metadata_And_Block_Internet.png.png)

## TC-03 — Chặn request ngoài VPC Endpoint

Khi đã áp dụng Bucket Policy `DenyNonVPCEAccess`, thử mở hoặc tải `seed.txt` từ AWS Console bên ngoài VPC. Có thể kiểm tra thêm từ máy cá nhân hoặc CloudShell, miễn request không đi qua endpoint được cho phép.

Kết quả mong đợi là `AccessDenied`, vì request không có `aws:sourceVpce` phù hợp. Không dùng một lệnh liệt kê account-wide làm bằng chứng cho TC-03, vì Endpoint Policy có thể chặn riêng `s3:ListAllMyBuckets`.

![AWS Console bị từ chối liệt kê object khi request không đi qua Endpoint](/FCAJ_Report/images/5-Workshop/33_S3_Console_Denied_NonVPCE_Access.png.png)

## TC-04 — Chặn bucket đối chứng qua Endpoint

Từ EC2 private, truy cập bucket đối chứng:

```bash
aws s3 ls s3://s3vault-dev-bucket-other-sand-ap-southeast-1 --region ap-southeast-1
```

Kết quả phải là `AccessDenied`. Endpoint Policy giới hạn request qua Gateway Endpoint vào bucket chính. Ảnh hiện có minh họa policy cấu hình. Hãy lưu thêm output lỗi thực tế của lệnh trên để chứng minh test đã chạy.

![Endpoint Policy cho phép bucket chính và Explicit Deny bucket khác](/FCAJ_Report/images/5-Workshop/25_Endpoint_Edit_Policy_AllowMain_DenyOther.png.png)

## TC-05 — Khôi phục object theo VersionId

Chọn object thử nghiệm `test-upload.txt` đã được tải lên bucket có Versioning. Chạy lệnh xóa thông thường, không truyền `--version-id`, rồi liệt kê các phiên bản:

```bash
aws s3 rm s3://s3vault-dev-bucket-main-sand-ap-southeast-1/test-upload.txt --region ap-southeast-1
aws s3api list-object-versions \
  --bucket s3vault-dev-bucket-main-sand-ap-southeast-1 \
  --prefix test-upload.txt \
  --region ap-southeast-1
```

Tìm `VersionId` của version dữ liệu cũ trong phần `Versions` và tải đúng version đó:

```bash
aws s3api get-object \
  --bucket s3vault-dev-bucket-main-sand-ap-southeast-1 \
  --key test-upload.txt \
  --version-id <VERSION_ID_CU> \
  --region ap-southeast-1 \
  recovered-test-upload.txt
```

Xóa thông thường trong bucket đã bật Versioning tạo Delete Marker. Nó không xóa vĩnh viễn các version trước. Tránh truyền `--version-id` vào lệnh xóa trong test này, vì xóa một version cụ thể là thao tác xóa vĩnh viễn version đó.

![Bucket chính bật Versioning để lưu nhiều version của object](/FCAJ_Report/images/5-Workshop/03_S3_Main_Bucket_Security_Versioning.png.png)

Bộ ảnh hiện có chưa chứa ảnh kết quả `list-object-versions` hoặc tải lại theo VersionId. Hãy chụp terminal của lần chạy thực tế để bổ sung minh chứng TC-05.

## TC-06 — Kiểm chứng định tuyến Gateway Endpoint

Route prefix-list do Gateway Endpoint tạo là route được AWS quản lý và không thể xóa trực tiếp trong Route Table. Để mô phỏng gián đoạn, mở `s3vault-dev-vpce-s3-gw` và tạm bỏ liên kết với `s3vault-dev-rtb-priv`. AWS sẽ gỡ endpoint route khỏi Route Table đó. Từ EC2, chạy lại lệnh list với timeout ngắn:

```bash
aws s3 ls s3://s3vault-dev-bucket-main-sand-ap-southeast-1 \
  --region ap-southeast-1 \
  --cli-connect-timeout 5 \
  --cli-read-timeout 5
```

Request phải thất bại do EC2 không còn route tới S3 và cũng không có đường Internet. Sau đó liên kết lại `s3vault-dev-rtb-priv` với endpoint. AWS tự thêm route prefix-list trở lại. Chạy lệnh list lần nữa để xác nhận S3 hoạt động.

> **Lưu ý:** thao tác này làm gián đoạn truy cập S3 của các subnet dùng Route Table. Chỉ thực hiện trong môi trường lab và liên kết lại ngay sau khi thu thập kết quả.

![Route Table có route S3 prefix-list tới Gateway Endpoint](/FCAJ_Report/images/5-Workshop/29_RouteTable_Main_Priv_Verify_Peering_And_VPCE.png.png)

AWS ghi rõ endpoint route tự được thêm vào Route Table, không thể sửa hoặc xóa riêng lẻ. Có thể thay đổi Route Table được liên kết với endpoint tại [tài liệu Gateway Endpoints của AWS](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html).

## Ghi nhận kết quả và xử lý lỗi

Với từng test, ghi mã TC, thời điểm, lệnh/request, kết quả thực tế và đường dẫn ảnh/log. Không đưa access key, session token hoặc dữ liệu nhạy cảm vào báo cáo.

- **S3 timeout ở TC-01:** kiểm tra Region, subnet association, trạng thái endpoint và route prefix-list.
- **AccessDenied ở TC-01:** kiểm tra IAM Role, tên bucket/ARN, Endpoint Policy và `aws:sourceVpce` trong Bucket Policy.
- **TC-04 không bị từ chối:** xác minh Endpoint Policy đã lưu và bucket được gọi đúng là bucket đối chứng.
- **TC-05 không có version cũ:** xác nhận Versioning đã Enabled trước khi upload object thử nghiệm.
- **TC-06 vẫn truy cập được khi bỏ liên kết:** kiểm tra EC2 có route khác hoặc đường mạng khác tới S3 hay không.

Sau khi lưu đủ minh chứng, chuyển sang [dọn dẹp tài nguyên](../5.6-Cleanup/).
