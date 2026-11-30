
---
title: "Worklog Tuần 5"
date: 2026-10-10
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Networking: VPC, Subnet, Routing và Endpoints

**Thời gian:** 10/10/2026 – 15/10/2026

## Mục tiêu tuần 5

- Tìm hiểu Amazon VPC và IPv4/CIDR.
- Thực hành tạo VPC, Public Subnet và Private Subnet.
- Hiểu cách hoạt động của Route Table, Internet Gateway và NAT Gateway.
- Phân biệt Security Group và Network ACL.
- Tìm hiểu VPC Endpoint và cách tối ưu chi phí mạng.

## Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Bảy | Tìm hiểu IPv4, CIDR và thực hành tạo VPC. | 10/10/2026 | 10/10/2026 | Amazon VPC Documentation |
| Thứ Hai | Tạo Public Subnet, Private Subnet, Internet Gateway và Route Table. | 12/10/2026 | 12/10/2026 | AWS VPC Documentation |
| Thứ Ba | Cấu hình NAT Gateway và tìm hiểu luồng kết nối Internet. | 13/10/2026 | 13/10/2026 | AWS NAT Gateway |
| Thứ Tư | Tìm hiểu và cấu hình Security Group, phân biệt với Network ACL. | 14/10/2026 | 14/10/2026 | AWS VPC Security |
| Thứ Năm | Tìm hiểu VPC Endpoint, kiểm tra cấu hình mạng và dọn dẹp tài nguyên. | 15/10/2026 | 15/10/2026 | AWS VPC Endpoints |

## Nội dung học tập và thực hành

### 1. Khởi tạo Amazon VPC

Thực hành tạo VPC dành cho hệ thống E-commerce với cấu hình:

| Thông tin | Cấu hình |
|---|---|
| VPC Name | ecommerce-vpc |
| Region | US East (N. Virginia) |
| Region Code | us-east-1 |
| IPv4 CIDR | 10.0.0.0/16 |
| Availability Zones | us-east-1a, us-east-1b |
| Internet Gateway | ecommerce-igw |

### 2. Tạo Public Subnet và Private Subnet

| Subnet Name | IPv4 CIDR | Availability Zone |
|---|---|---|
| public-subnet-1a | 10.0.1.0/24 | us-east-1a |
| public-subnet-1b | 10.0.2.0/24 | us-east-1b |
| private-subnet-1a | 10.0.3.0/24 | us-east-1a |
| private-subnet-1b | 10.0.4.0/24 | us-east-1b |

Public Subnet được sử dụng để triển khai Web Server, trong khi Private Subnet được chuẩn bị để triển khai Database.

### 3. Cấu hình Internet Gateway và Route Table

- Tạo Internet Gateway với tên ecommerce-igw.
- Gắn Internet Gateway vào ecommerce-vpc.
- Cấu hình Public Route Table với route 0.0.0.0/0 trỏ đến Internet Gateway.
- Liên kết Public Route Table với các Public Subnet.
- Cấu hình Private Route Table cho các Private Subnet.

### 4. Tìm hiểu và thực hành NAT Gateway

- Tạo NAT Gateway trong public-subnet-1a.
- Tìm hiểu cách Private Subnet kết nối ra Internet thông qua NAT Gateway.
- Tìm hiểu chi phí sử dụng NAT Gateway.
- Xóa NAT Gateway sau khi thực hành để hạn chế phát sinh chi phí.

### 5. Tìm hiểu Security Group và Network ACL

| Tiêu chí | Security Group | Network ACL |
|---|---|---|
| Phạm vi | Network Interface | Subnet |
| Cơ chế | Stateful | Stateless |
| Quy tắc | Allow | Allow và Deny |
| Traffic phản hồi | Tự động cho phép | Cần cấu hình quy tắc phù hợp |

Thực hành cấu hình Security Group cho Web Server, giới hạn SSH theo địa chỉ IP cá nhân và cho phép truy cập HTTP.

### 6. Tìm hiểu VPC Endpoint

- Tìm hiểu S3 Gateway Endpoint.
- Tìm hiểu Interface Endpoint.
- Hiểu cách truy cập các dịch vụ AWS mà không cần đi qua Internet công cộng.
- Tìm hiểu khả năng giảm phụ thuộc vào NAT Gateway.

## Kết quả đạt được

- Tạo thành công VPC ecommerce-vpc.
- Tạo thành công Public Subnet và Private Subnet trên hai Availability Zone.
- Cấu hình thành công Internet Gateway và Route Table.
- Thực hành tạo và quản lý NAT Gateway.
- Hiểu sự khác biệt giữa Security Group và Network ACL.
- Nắm được cách phân chia và quản lý địa chỉ IP trong VPC.
- Hiểu cách kiểm soát chi phí tài nguyên mạng.
- Chuẩn bị hạ tầng mạng cho việc triển khai Amazon RDS.

## Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
|---|---|
| Chưa quen với cách phân chia địa chỉ CIDR. | Tìm hiểu IPv4 và lập bảng phân chia địa chỉ cho từng Subnet. |
| EC2 trong Public Subnet chưa có Public IPv4. | Bật Auto-assign Public IPv4 cho Subnet phù hợp. |
| Gặp khó khăn khi kết nối SSH đến EC2. | Kiểm tra Route Table, Public IPv4 và Security Group. |
| NAT Gateway có nguy cơ phát sinh chi phí. | Xóa NAT Gateway sau khi hoàn thành bài thực hành. |

## Tài liệu tham khảo

- [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [Route Tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [VPC Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [S3 Gateway Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
