
---
title: "Worklog Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

#  Compute: EC2, EBS và Systems Manager

**Thời gian:** 28/09/2026 – 02/10/2026

## Mục tiêu tuần 3

- Tìm hiểu Amazon EC2 và các loại Instance.
- Hiểu sự khác biệt giữa EBS và Instance Store.
- Tìm hiểu Security Group và cách bảo mật EC2.
- Thực hành khởi tạo EC2 Instance.
- Kết nối EC2 thông qua SSH bằng PowerShell.
- Cài đặt và kiểm tra Nginx Web Server.
- Tìm hiểu cách quản lý vòng đời EC2 và kiểm soát chi phí.

## Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | Tìm hiểu Amazon EC2, AMI và Instance Type. | 28/09/2026 | 28/09/2026 | Amazon EC2 Documentation |
| Thứ Ba | Tìm hiểu On-Demand, Spot Instances và Savings Plans. | 29/09/2026 | 29/09/2026 | AWS EC2 Pricing |
| Thứ Tư | Tìm hiểu EBS Volume, Snapshot và Instance Store. | 30/09/2026 | 30/09/2026 | Amazon EBS Documentation |
| Thứ Năm | Thực hành tạo EC2, Key Pair, Security Group và kết nối SSH. | 01/10/2026 | 01/10/2026 | AWS EC2 Getting Started |
| Thứ Sáu | Cài đặt Nginx, kiểm tra Web Server và tìm hiểu vòng đời EC2. | 02/10/2026 | 02/10/2026 | AWS Documentation |

## Nội dung học tập và thực hành

### 1. Khởi tạo Amazon EC2

Thực hành tạo EC2 Instance với cấu hình:

| Thông tin | Cấu hình |
|---|---|
| Instance Name | ecommerce-web-server |
| Region | US East (N. Virginia) |
| Region Code | us-east-1 |
| AMI | Ubuntu Server 24.04 LTS |
| Instance Type | t3.micro |
| Key Pair | aws-learning-key.pem |
| Web Server | Nginx |

### 2. Cấu hình Security Group

Tìm hiểu và cấu hình các Inbound Rules phục vụ kết nối và truy cập Web Server.

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | My IP |
| HTTP | TCP | 80 | 0.0.0.0/0 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |

### 3. Kết nối EC2 bằng PowerShell

Sử dụng SSH và Key Pair để kết nối đến máy chủ Ubuntu.

```powershell
ssh -i "$HOME\Downloads\aws-learning-key.pem" ubuntu@<Public-IP>
```

### 4. Cài đặt Nginx Web Server

Sau khi kết nối thành công với EC2, tiến hành cài đặt Nginx.

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

Truy cập địa chỉ Public IPv4 của EC2 trên trình duyệt và kiểm tra trang mặc định **Welcome to nginx!**.

### 5. Tìm hiểu các nội dung liên quan

- Phân biệt Amazon EBS và Instance Store.
- Tìm hiểu EBS Snapshot.
- Tìm hiểu Inbound Rules và Outbound Rules.
- Phân biệt Stop, Start, Reboot và Terminate EC2.
- Tìm hiểu AWS Systems Manager Session Manager.
- Tìm hiểu cách dọn dẹp tài nguyên để hạn chế phát sinh chi phí.

## Kết quả đạt được

- Hiểu được cách hoạt động của Amazon EC2.
- Khởi tạo thành công EC2 Instance sử dụng Ubuntu Server.
- Kết nối thành công với EC2 thông qua SSH.
- Cấu hình Security Group phục vụ truy cập máy chủ.
- Cài đặt và khởi chạy thành công Nginx.
- Truy cập được Web Server thông qua Public IPv4.
- Phân biệt được EBS và Instance Store.
- Hiểu cách quản lý vòng đời EC2.

## Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
|---|---|
| Chưa quen với cấu hình EC2 Instance. | Tìm hiểu từng thành phần AMI, Instance Type, Key Pair và Security Group. |
| Gặp khó khăn khi kết nối SSH. | Kiểm tra đường dẫn Key Pair, quyền truy cập file PEM và Inbound Rule port 22. |
| Chưa hiểu rõ cách truy cập Web Server từ Internet. | Kiểm tra Public IPv4, trạng thái Nginx và Inbound Rule port 80. |
| Lo ngại phát sinh chi phí EC2. | Kiểm tra AWS Billing và dọn dẹp tài nguyên không còn sử dụng. |

## Tài liệu tham khảo

- [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [Amazon EC2 Getting Started](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
- [Amazon EBS](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)
- [Amazon EC2 Pricing](https://aws.amazon.com/ec2/pricing/)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Nginx Documentation](https://nginx.org/en/docs/)
