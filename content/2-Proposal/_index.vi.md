---
title: "Bản đề xuất"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

### Tổng quan dự án

**s3vault-dev** là dự án thiết kế và kiểm chứng một môi trường lưu trữ đối tượng nội bộ trên Amazon S3, được cô lập khỏi Internet công cộng. Phạm vi cốt lõi sử dụng Amazon VPC, Amazon EC2, Amazon S3 và AWS IAM. EC2 Instance Connect Endpoint (EICE) cho phép quản trị máy chủ riêng qua SSH mà không cần Public IP, Bastion Host, Internet Gateway (IGW) hoặc NAT Gateway.

Máy chủ riêng truy cập bucket S3 thông qua S3 Gateway VPC Endpoint trong Region **ap-southeast-1 (Singapore)**. Endpoint Policy và Bucket Policy tạo hai lớp kiểm soát truy cập. S3 Versioning hỗ trợ phục hồi dữ liệu khi đối tượng bị xóa nhầm. Hệ thống được kiểm chứng bằng sáu kịch bản TC-01 đến TC-06.

- **Mã dự án / môi trường:** s3vault / dev
- **Tiền tố tài nguyên:** s3vault-dev-*
- **Bucket chính:** s3vault-dev-bucket-main-sand-ap-southeast-1
- **Người đề xuất:** Đinh Tùng Dương
- **Phạm vi mở rộng tùy chọn:** VPC Peering mô phỏng kết nối on-premises và S3 Interface Endpoint. Các thành phần này chỉ được triển khai khi cần minh họa và sẽ được dọn dẹp sau kiểm thử.

### Mục tiêu

| Mã | Mục tiêu | Tiêu chí hoàn thành |
| --- | --- | --- |
| MT-01 | Cô lập VPC khỏi Internet công cộng | VPC 10.10.0.0/16 có hai Private Subnet ở hai AZ, không có IGW, NAT Gateway hoặc route 0.0.0.0/0. Thử truy cập Internet từ EC2 bị timeout. |
| MT-02 | Quản trị EC2 không cần Public IP | EC2 chỉ có địa chỉ riêng và SSH qua EICE, với IAM và Security Group giới hạn cổng TCP 22. |
| MT-03 | Không lưu khóa truy cập tĩnh trên EC2 | EC2 dùng IAM Role và Instance Profile theo nguyên tắc đặc quyền tối thiểu để truy cập S3. |
| MT-04 | Giới hạn truy cập S3 theo hai lớp | Endpoint Policy chỉ cho phép bucket chính và Explicit Deny bucket khác. Bucket Policy từ chối yêu cầu không đi qua đúng VPC Endpoint. |
| MT-05 | Bảo vệ dữ liệu và xác minh định tuyến | Bật Versioning, khôi phục được phiên bản trước và xác nhận việc gỡ route S3 làm gián đoạn truy cập. |
| MT-06 | Hoàn thiện kiểm thử và dọn dẹp | Hoàn thành TC-01 đến TC-06, lưu bằng chứng và xóa tài nguyên theo đúng thứ tự phụ thuộc. |

### Vấn đề cần giải quyết

Kiến trúc EC2 riêng truy cập S3 có thể tạo ra rủi ro nếu tuyến mạng hoặc chính sách truy cập chưa được giới hạn chặt chẽ.

1. **Rò rỉ dữ liệu:** Nếu chỉ dựa vào IAM, thông tin xác thực bị lộ hoặc EC2 bị chiếm quyền có thể dẫn đến truy cập bucket từ ngoài VPC hoặc chuyển dữ liệu sang bucket không mong muốn.
2. **Bề mặt tấn công khi quản trị máy chủ:** Public IP hoặc Bastion Host thường kéo theo kết nối Internet và cổng quản trị công khai, làm tăng nguy cơ dò quét và brute-force.
3. **Đường truyền vòng qua NAT:** Định tuyến lưu lượng S3 qua NAT Gateway làm tăng chi phí và thêm phụ thuộc mạng dù EC2 và S3 cùng Region.
4. **Mất dữ liệu do xóa nhầm:** Khi không bật Versioning, thao tác xóa hoặc ghi đè có thể làm mất phiên bản cần khôi phục.

Giải pháp dùng VPC Endpoint để giữ lưu lượng S3 trong mạng AWS, EICE để quản trị EC2 riêng, hai lớp chính sách để giới hạn đích truy cập và Versioning để hỗ trợ phục hồi dữ liệu.

### Kiến trúc giải pháp

![Sơ đồ kiến trúc s3vault-dev: lưu trữ S3 cô lập qua VPC Endpoint](/FCAJ_Report/images/2-Proposal/use_case.png)

**Luồng truy cập hợp lệ:** Người quản trị xác thực qua IAM và kết nối SSH đến EC2 riêng bằng EICE. EC2 dùng IAM Role để đọc/ghi bucket chính. Lưu lượng S3 đi qua Route Table, S3 Prefix List và Gateway Endpoint, không đi qua Internet công cộng.

**Các điểm kiểm soát chính**

- **VPC và mạng:** VPC s3vault-dev-vpc-main dùng CIDR 10.10.0.0/16, gồm hai Private Subnet tại hai AZ. Route Table có tuyến local và tuyến S3 Prefix List. Không tạo IGW hoặc NAT Gateway.
- **Quản trị EC2:** EC2 s3vault-dev-ec2-priv không có Public IP. EICE s3vault-dev-eice-ssh cho phép SSH nội bộ. Security Group của EC2 chỉ nhận TCP 22 từ Security Group của EICE.
- **Danh tính và quyền:** Instance Profile cấp quyền tối thiểu cần thiết. Không cấu hình Access Key hoặc Secret Key tĩnh trên EC2.
- **Lưu trữ S3:** Bucket chính bật Block Public Access và Versioning. Bucket đối chứng được dùng trong TC-04 để xác minh Endpoint Policy chặn truy cập ngoài phạm vi.
- **Endpoint Policy:** Cho phép các thao tác cần thiết trên bucket chính và Explicit Deny các bucket khác.
- **Bucket Policy:** Điều kiện aws:sourceVpce từ chối truy cập bucket chính nếu yêu cầu không đi qua đúng Gateway Endpoint.

**Luồng bị chặn cần xác minh**

- EC2 không truy cập được Internet do VPC không có IGW, NAT Gateway hoặc tuyến mặc định.
- Yêu cầu đến bucket chính từ ngoài VPC Endpoint bị từ chối bởi Bucket Policy.
- Yêu cầu từ EC2 đến bucket đối chứng bị chặn bởi Endpoint Policy.
- Gỡ tuyến S3 Prefix List khỏi Route Table làm mất kết nối S3 cho đến khi tuyến được khôi phục.

**Kiểm thử nghiệm thu**

| Mã | Nội dung kiểm thử | Kết quả mong đợi |
| --- | --- | --- |
| TC-01 | EC2 đọc/ghi bucket chính qua Gateway Endpoint | Thành công, không cần Public IP |
| TC-02 | EC2 thử kết nối Internet | Kết nối timeout |
| TC-03 | Truy cập bucket chính từ ngoài Endpoint | AccessDenied |
| TC-04 | EC2 truy cập bucket đối chứng | AccessDenied do Explicit Deny |
| TC-05 | Xóa đối tượng khi Versioning bật | Tạo Delete Marker và khôi phục được phiên bản trước |
| TC-06 | Tháo rồi gắn lại tuyến S3 Prefix List | Tháo tuyến thì truy cập lỗi, gắn lại thì kết nối hoạt động |

### Timeline thực hiện

Nguồn đề xuất xác định trình tự triển khai theo hai vòng lab, không ấn định ngày cho từng bước. Vì vậy timeline dưới đây thể hiện thứ tự và đầu ra dự kiến, không tự đặt mốc lịch.

| Giai đoạn | Công việc | Đầu ra |
| --- | --- | --- |
| Vòng 1, bước 1 | Tạo IAM Policy, IAM Role và hai bucket; bật Versioning cho bucket chính | Danh tính tối thiểu quyền và nền lưu trữ |
| Vòng 1, bước 2 | Tạo VPC, hai Private Subnet, Route Table và Security Group | VPC cô lập, không có IGW/NAT |
| Vòng 1, bước 3 | Tạo EICE và EC2 riêng; thử kết nối SSH | Quản trị EC2 qua EICE, không có Public IP |
| Vòng 1, bước 4 | Tạo S3 Gateway Endpoint và gắn với Route Table | Lưu lượng EC2–S3 đi qua tuyến nội bộ |
| Vòng 1, bước 5 | Áp dụng Endpoint Policy và Bucket Policy; chạy thử và sửa lỗi | Hai lớp chính sách hoạt động |
| Bước mở rộng tùy chọn | Mô phỏng on-premises bằng VPC Peering và tạo Interface Endpoint khi cần minh họa | Bằng chứng bổ sung; xóa tài nguyên mở rộng sau khi chụp |
| Vòng 2, bước 7 | Dựng lại sạch, chạy TC-01 đến TC-06, lưu ảnh bằng chứng và dọn dẹp | Bộ kiểm thử hoàn chỉnh và không còn tài nguyên s3vault-dev-* |

Thứ tự dọn dẹp dự kiến là xóa Endpoint và Peering, kết thúc EC2, xóa chính sách và dữ liệu S3 gồm cả versions và Delete Markers, xóa VPC, sau đó xóa IAM Role và Policy.

### Rủi ro tiềm ẩn

| Rủi ro | Ảnh hưởng | Phòng ngừa hoặc xử lý |
| --- | --- | --- |
| Bucket Policy tự khóa quyền quản trị | Không thể cập nhật chính sách qua Console | Chỉ áp dụng Deny cho các thao tác dữ liệu cần giới hạn, tránh chặn toàn bộ quyền S3 quản trị chính sách |
| SSH qua EICE thất bại | Không quản trị được EC2 | Kiểm tra Security Group hai chiều, đúng VPC, IAM permission và subnet |
| AccessDenied khi truy cập hợp lệ | TC-01 thất bại do sai tên bucket, Endpoint ID hoặc Role | Đối chiếu hậu tố bucket, aws:sourceVpce, IAM Role và tên bucket trong lệnh CLI |
| Mất kết nối S3 sau TC-06 | Route Prefix List chưa được gắn lại | Gắn lại tuyến trong Route Table và chạy lại lệnh kiểm tra S3 |
| Không xóa được bucket | Còn versions hoặc Delete Markers | Xóa toàn bộ versions và Delete Markers trước khi xóa bucket |
| Không xóa được VPC | Còn ENI hoặc Endpoint phụ thuộc | Xóa Endpoint và kiểm tra Network Interfaces trước khi xóa VPC |
| Lộ Access Key hoặc trùng tên bucket | Rủi ro bảo mật hoặc lỗi tạo bucket | Chỉ dùng IAM Role, không đưa khóa vào EC2/GitHub; dùng hậu tố bucket duy nhất |

