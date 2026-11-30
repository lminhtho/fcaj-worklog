
---
title: "Worklog Tuần 9"
date: 2026-11-05
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

# Monitoring, Logging và Auditing

**Thời gian:** 05/11/2026 – 10/11/2026

## Mục tiêu tuần 9

- Tìm hiểu Amazon CloudWatch và AWS CloudTrail.
- Thực hành giám sát Amazon EC2 và Amazon RDS.
- Tìm hiểu CloudWatch Alarm, Dashboard và Amazon SNS.
- Thực hành sử dụng AWS CLI trên PowerShell.
- Tìm hiểu Docker và cách giám sát ứng dụng Container.
- Theo dõi hoạt động và quản lý chi phí tài nguyên AWS.

## Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Năm | Tìm hiểu Monitoring, Logging, Metrics và Amazon CloudWatch. | 05/11/2026 | 05/11/2026 | AWS CloudWatch Documentation |
| Thứ Sáu | Thực hành giám sát EC2, RDS và tìm hiểu CloudWatch Dashboard. | 06/11/2026 | 06/11/2026 | Amazon CloudWatch |
| Thứ Bảy | Tạo SNS Topic, tìm hiểu CloudWatch Alarm và cảnh báo qua Email. | 07/11/2026 | 07/11/2026 | Amazon SNS Documentation |
| Thứ Hai | Tìm hiểu AWS CloudTrail, Docker, Image và Container. | 09/11/2026 | 09/11/2026 | AWS CloudTrail và Docker |
| Thứ Ba | Thực hành AWS CLI, kiểm tra tài nguyên và theo dõi chi phí AWS. | 10/11/2026 | 10/11/2026 | AWS CLI Documentation |

## Nội dung học tập và thực hành

### 1. Giám sát tài nguyên bằng Amazon CloudWatch

Thực hành theo dõi các chỉ số hoạt động của Amazon EC2 và Amazon RDS.

| Dịch vụ | Metric | Chức năng |
|---|---|---|
| EC2 | CPUUtilization | Theo dõi mức sử dụng CPU. |
| EC2 | NetworkIn | Theo dõi lưu lượng mạng đi vào. |
| EC2 | NetworkOut | Theo dõi lưu lượng mạng đi ra. |
| EC2 | StatusCheckFailed | Kiểm tra lỗi trạng thái Instance. |
| RDS | CPUUtilization | Theo dõi mức sử dụng CPU của Database. |
| RDS | DatabaseConnections | Theo dõi số lượng kết nối Database. |
| RDS | FreeStorageSpace | Theo dõi dung lượng lưu trữ còn trống. |

### 2. Tìm hiểu CloudWatch Alarm và Amazon SNS

Thực hành tạo SNS Topic để chuẩn bị gửi thông báo cảnh báo.

| Thông tin | Cấu hình |
|---|---|
| SNS Topic Name | aws-learning-alerts |
| Region | us-east-1 |
| Protocol dự kiến | Email |
| Metric cảnh báo | CPUUtilization |
| Ngưỡng cảnh báo dự kiến | CPU > 80% |
| Evaluation Period dự kiến | 5 phút |

Luồng hoạt động của hệ thống cảnh báo:

```text
Amazon EC2 / Amazon RDS
          |
          v
Amazon CloudWatch Metrics
          |
          v
CloudWatch Alarm
          |
          v
Amazon SNS
          |
          v
Email Notification
```

### 3. Tìm hiểu CloudWatch Dashboard

Thiết kế Dashboard với tên ecommerce-monitoring để theo dõi:

- EC2 CPU Utilization.
- RDS Database Connections.
- RDS Free Storage Space.
- CloudWatch Alarm Status.

### 4. Tìm hiểu AWS CloudTrail

| Tiêu chí | CloudWatch | CloudTrail |
|---|---|---|
| Mục đích | Giám sát hoạt động hệ thống. | Theo dõi và kiểm toán hoạt động API. |
| Dữ liệu | Metrics, Logs và Alarms. | API Events và Audit Records. |
| Ứng dụng | Phát hiện lỗi và vấn đề hiệu năng. | Kiểm tra danh tính và hành động trên AWS. |

Tìm hiểu CloudTrail Event History, Management Events và Data Events.

### 5. Thực hành AWS CLI

Cài đặt và cấu hình AWS CLI trên Windows PowerShell.

```powershell
aws --version
aws configure list
```

Kiểm tra trạng thái EC2:

```powershell
aws ec2 describe-instances --query "Reservations[*].Instances[*].[InstanceId,State.Name,PublicIpAddress]" --output table
```

Kiểm tra trạng thái RDS:

```powershell
aws rds describe-db-instances --query "DBInstances[*].[DBInstanceIdentifier,DBInstanceStatus]" --output table
```

### 6. Tìm hiểu Docker và Containerization

- **Docker Image:** Mẫu chứa mã nguồn, runtime và các thư viện cần thiết để chạy ứng dụng.
- **Container:** Môi trường chạy ứng dụng được tạo từ Docker Image.
- **Dockerfile:** File định nghĩa quy trình xây dựng Docker Image.
- **Docker Compose:** Công cụ quản lý nhiều Container.
- **Docker Hub:** Nền tảng lưu trữ và chia sẻ Docker Images.
- **Multi-stage Build:** Kỹ thuật giúp tối ưu kích thước Docker Image.

Tìm hiểu quy trình triển khai Container trên EC2:

```text
Dockerfile
    |
    v
Docker Build
    |
    v
Docker Image
    |
    v
Docker Hub
    |
    v
EC2 Container
    |
    v
Monitoring và Logging
```

Tìm hiểu các lệnh kiểm tra Container:

```bash
docker ps
docker images
docker logs CONTAINER_NAME
docker stats
```

## Kết quả đạt được

- Hiểu được sự khác biệt giữa CloudWatch và CloudTrail.
- Theo dõi thành công các Metrics của EC2 và RDS.
- Tạo thành công SNS Topic aws-learning-alerts.
- Nắm được quy trình cấu hình CloudWatch Alarm và Dashboard.
- Cài đặt và sử dụng được AWS CLI trên PowerShell.
- Kiểm tra thành công trạng thái EC2 và RDS thông qua AWS CLI.
- Hiểu các khái niệm cơ bản về Docker và Containerization.
- Nắm được cách theo dõi hoạt động và quản lý chi phí tài nguyên AWS.

## Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
|---|---|
| Chưa quen với các Metrics trên CloudWatch. | Tìm hiểu ý nghĩa của từng Metric và kiểm tra trên EC2, RDS. |
| Chưa hiểu cách gửi cảnh báo qua Email. | Tìm hiểu cách tích hợp CloudWatch Alarm với Amazon SNS. |
| AWS CLI gặp lỗi hiển thị ký tự trên PowerShell. | Điều chỉnh cấu hình encoding và kiểm tra lại AWS CLI. |
| Chưa phân biệt rõ Docker Image và Container. | Tham khảo tài liệu Docker và quy trình build, run Container. |
| Lo ngại phát sinh chi phí khi giám sát tài nguyên. | Kiểm tra AWS Billing và xóa tài nguyên không còn sử dụng. |

## Tài liệu tham khảo

- [Amazon CloudWatch Concepts](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html)
- [Amazon CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
- [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [AWS CLI Documentation](https://docs.aws.amazon.com/cli/latest/userguide/)
- [Deploy Application on Docker](https://000015.awsfcaj.com/)
- [Docker Compose](https://000015.awsfcaj.com/7-docker-compose/)
- [Docker Documentation](https://docs.docker.com/)
