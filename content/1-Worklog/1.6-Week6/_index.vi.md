
---
title: "Worklog Tuần 6"
date: 2026-10-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

# Databases: Amazon RDS và DynamoDB

**Thời gian:** 16/10/2026 – 22/10/2026

## Mục tiêu tuần 6

- Phân biệt Relational Database và NoSQL Database.
- Tìm hiểu Amazon RDS và Amazon DynamoDB.
- Thực hành tạo Amazon RDS MySQL trong Private Subnet.
- Cấu hình DB Subnet Group và Security Group.
- Kết nối EC2 với RDS và thực hiện các câu lệnh SQL cơ bản.
- Tìm hiểu Multi-AZ, Read Replica và quản lý chi phí.

## Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Sáu | Tìm hiểu Relational Database, NoSQL, Schema và Transaction. | 16/10/2026 | 16/10/2026 | AWS Database Documentation |
| Thứ Hai | Tạo DB Subnet Group, Security Group và Amazon RDS MySQL. | 19/10/2026 | 19/10/2026 | Amazon RDS Documentation |
| Thứ Ba | Kết nối EC2 với RDS, tạo Database và thực hiện các câu lệnh SQL. | 20/10/2026 | 20/10/2026 | Amazon RDS Getting Started |
| Thứ Tư | Tìm hiểu DynamoDB, Partition Key, Sort Key, Query và Scan. | 21/10/2026 | 21/10/2026 | Amazon DynamoDB Documentation |
| Thứ Năm | Tìm hiểu Multi-AZ, Read Replica, Backup và quản lý chi phí Database. | 22/10/2026 | 22/10/2026 | AWS Database Documentation |

## Nội dung học tập và thực hành

### 1. Tìm hiểu Amazon RDS và DynamoDB

| Tiêu chí | Amazon RDS | Amazon DynamoDB |
|---|---|---|
| Loại cơ sở dữ liệu | Relational Database | NoSQL Database |
| Cấu trúc dữ liệu | Table, Row, Column | Table, Item, Attribute |
| Truy vấn | SQL | Query, Scan |
| Trường hợp sử dụng | Hệ thống có dữ liệu quan hệ | Hệ thống cần truy cập dữ liệu nhanh và mở rộng linh hoạt |

### 2. Khởi tạo Amazon RDS MySQL

Thực hành tạo cơ sở dữ liệu cho hệ thống E-commerce với cấu hình:

| Thông tin | Cấu hình |
|---|---|
| DB Instance Identifier | ecommerce-db |
| Region | US East (N. Virginia) |
| Database Engine | MySQL Community |
| Engine Version | MySQL 8.4.11 |
| Instance Class | db.t4g.micro |
| Storage | 20 GiB gp2 |
| VPC | ecommerce-vpc |
| DB Subnet Group | rds-subnet-group |
| Security Group | db-server-sg |
| Public Access | No |
| Multi-AZ | No |
| Port | 3306 |

### 3. Cấu hình bảo mật Database

- Tạo DB Subnet Group sử dụng Private Subnet trên hai Availability Zone.
- Cấu hình Security Group db-server-sg.
- Cho phép kết nối MySQL qua port 3306 từ Security Group ec2-rds-client-sg.
- Không cho phép truy cập trực tiếp Database từ Internet.

### 4. Kết nối EC2 với Amazon RDS

Sử dụng PowerShell để kết nối SSH đến EC2 ecommerce-ec2-client, sau đó cài đặt MySQL Client.

```bash
sudo apt update
sudo apt install mysql-client -y
```

Kết nối đến RDS thông qua Endpoint:

```bash
mysql -h <RDS-ENDPOINT> -P 3306 -u admin -p
```

Kiểm tra kết nối Database:

```sql
SHOW DATABASES;
SELECT VERSION();
```

### 5. Tạo Database và dữ liệu mẫu

Tạo Database ecommerce và bảng products để lưu trữ thông tin sản phẩm.

```sql
CREATE DATABASE ecommerce;
USE ecommerce;

CREATE TABLE products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255),
    price DECIMAL(10,2),
    description TEXT,
    image_url VARCHAR(500),
    stock INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO products (name, price, stock)
VALUES
    ('Ipad', 30000000, 10),
    ('Iphone', 47000000, 25),
    ('Airpod', 5000000, 50);

SELECT * FROM products;
```

Dữ liệu sản phẩm mẫu:

| Sản phẩm | Giá (VNĐ) | Số lượng |
|---|---:|---:|
| Ipad | 30.000.000 | 10 |
| Iphone | 47.000.000 | 25 |
| Airpod | 5.000.000 | 50 |

### 6. Tìm hiểu các nội dung liên quan

- Phân biệt Multi-AZ và Read Replica.
- Tìm hiểu Database Backup và Snapshot.
- Tìm hiểu DynamoDB Partition Key và Sort Key.
- Phân biệt Query và Scan.
- Tìm hiểu On-demand và Provisioned Capacity.
- Tìm hiểu cách quản lý chi phí Database.

## Kết quả đạt được

- Tạo thành công Amazon RDS MySQL.
- Cấu hình thành công DB Subnet Group và Security Group.
- Triển khai Database trong Private Subnet.
- Kết nối thành công từ EC2 đến RDS.
- Tạo thành công Database ecommerce và bảng products.
- Thêm và truy vấn thành công dữ liệu sản phẩm mẫu.
- Phân biệt được Amazon RDS và DynamoDB.
- Hiểu cách bảo mật và quản lý chi phí Database.

## Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
|---|---|
| DB Subnet Group chưa đáp ứng yêu cầu về Availability Zone. | Bổ sung Private Subnet tại Availability Zone khác. |
| Gặp khó khăn khi kết nối EC2 với RDS. | Kiểm tra Endpoint, Security Group và port 3306. |
| EC2 chưa có MySQL Client. | Cài đặt MySQL Client trên Ubuntu. |
| Lo ngại Database phát sinh chi phí. | Theo dõi AWS Billing và dọn dẹp tài nguyên khi không còn sử dụng. |

## Tài liệu tham khảo

- [Amazon RDS Getting Started](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.html)
- [Amazon RDS High Availability](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [Amazon RDS Pricing](https://aws.amazon.com/rds/pricing/)
- [DynamoDB Core Components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html)
- [Amazon DynamoDB Getting Started](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html)
