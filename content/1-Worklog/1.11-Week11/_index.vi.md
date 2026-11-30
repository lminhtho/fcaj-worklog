
---
title: "Worklog Tuần 11"
date: 2026-11-18
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Security, Cost Optimization và Well-Architected

**Thời gian:** 18/11/2026 – 23/11/2026

## Mục tiêu tuần 11

- Tìm hiểu sáu trụ cột của AWS Well-Architected Framework.
- Ôn tập bảo mật IAM, MFA và Security Groups.
- Tìm hiểu AWS Cost Explorer và AWS Pricing Calculator.
- Kiểm tra và tối ưu chi phí tài nguyên AWS.
- Đánh giá kiến trúc hệ thống E-commerce.
- Tìm hiểu cách xây dựng tài liệu kiến trúc và triển khai dự án.

## Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Tư | Tìm hiểu sáu trụ cột của AWS Well-Architected Framework. | 18/11/2026 | 18/11/2026 | AWS Well-Architected Framework |
| Thứ Năm | Ôn tập IAM, MFA, Least Privilege và bảo mật tài khoản AWS. | 19/11/2026 | 19/11/2026 | AWS Security Documentation |
| Thứ Sáu | Đánh giá Security Groups, VPC, EC2, RDS và tìm hiểu bảo mật S3. | 20/11/2026 | 20/11/2026 | AWS Security Best Practices |
| Thứ Bảy | Tìm hiểu Cost Explorer, Pricing Calculator và các phương pháp tối ưu chi phí. | 21/11/2026 | 21/11/2026 | Cost and Usage Management |
| Thứ Hai | Tổng hợp kiến trúc hệ thống, tìm hiểu cách viết tài liệu dự án và hoàn thiện Worklog. | 23/11/2026 | 23/11/2026 | AWS Architecture Center |

## Nội dung học tập và thực hành

### 1. AWS Well-Architected Framework

Tìm hiểu sáu trụ cột trong thiết kế kiến trúc AWS:

| Trụ cột | Ý nghĩa |
|---|---|
| Operational Excellence | Tối ưu quy trình vận hành và cải tiến hệ thống. |
| Security | Bảo vệ dữ liệu, tài khoản và tài nguyên. |
| Reliability | Đảm bảo độ tin cậy và khả năng phục hồi. |
| Performance Efficiency | Sử dụng tài nguyên hiệu quả. |
| Cost Optimization | Tối ưu chi phí vận hành. |
| Sustainability | Giảm tác động đến môi trường thông qua sử dụng tài nguyên hợp lý. |

### 2. Security Review

Ôn tập các cấu hình bảo mật đã thực hành trên AWS:

- Sử dụng MFA để tăng cường bảo mật tài khoản.
- Áp dụng nguyên tắc Least Privilege cho IAM.
- Giới hạn SSH port 22 chỉ cho phép My IP.
- Đặt RDS trong Private Subnet.
- Chỉ cho phép EC2 được cấp quyền kết nối đến RDS qua port 3306.
- Không lưu Access Key và mật khẩu trực tiếp trong mã nguồn.
- Tìm hiểu S3 Block Public Access và mã hóa dữ liệu.

### 3. Cost Optimization

Tìm hiểu các phương pháp tối ưu chi phí cho từng dịch vụ AWS.

| Dịch vụ | Giải pháp tối ưu |
|---|---|
| EC2 | Sử dụng Instance phù hợp và dừng hoặc xóa khi không sử dụng. |
| RDS | Lựa chọn Instance Class phù hợp và xóa Database không còn cần thiết. |
| NAT Gateway | Xóa sau khi thực hành, cân nhắc VPC Endpoint khi phù hợp. |
| S3 | Sử dụng Storage Class và Lifecycle Rule phù hợp. |
| CloudWatch | Thiết lập Log Retention để hạn chế chi phí lưu trữ. |
| EBS | Kiểm tra và xóa Volume, Snapshot không còn sử dụng. |

Tìm hiểu thêm về Savings Plans, Reserved Instances và Spot Instances.

### 4. Kiểm tra tài nguyên và chi phí AWS

Tổng hợp lại các kết quả thực hành trước đây:

- Kiểm tra trạng thái EC2 và RDS bằng AWS CLI.
- Xóa NAT Gateway sau khi hoàn thành bài thực hành.
- Terminate EC2 Instance không còn sử dụng.
- Xóa RDS Database không còn cần thiết.
- Kiểm tra AWS Billing và số dư AWS Credits.

Kết quả ghi nhận tại thời điểm kiểm tra trước đó:

| Thông tin | Kết quả |
|---|---|
| Estimated Bill | 0.00 USD |
| AWS Credits | Đang hoạt động |
| NAT Gateway | Đã xóa |
| EC2 thực hành | Đã Terminate |

### 5. Đánh giá kiến trúc hệ thống

Kiến trúc E-commerce tham khảo từ các bài thực hành trước:

```text
Internet
    |
Internet Gateway
    |
Amazon VPC (10.0.0.0/16)
    |
    +-- Public Subnet
    |       |
    |       +-- Amazon EC2
    |               |
    +-- Private Subnet
            |
            +-- Amazon RDS MySQL

Các dịch vụ hỗ trợ:
- Amazon S3: Object Storage
- Amazon CloudWatch: Monitoring
- Amazon SNS: Notification
- AWS IAM: Access Management
```

Tìm hiểu cách cải thiện kiến trúc thông qua:

- High Availability và Multi-AZ.
- Backup và Disaster Recovery.
- Encryption at Rest và Encryption in Transit.
- Recovery Time Objective (RTO).
- Recovery Point Objective (RPO).

### 6. Documentation

- Tìm hiểu cách xây dựng Architecture Diagram bằng Draw.io.
- Tìm hiểu cấu trúc README và Deployment Guide.
- Tổng hợp các dịch vụ AWS đã học.
- Tham khảo cách đánh giá rủi ro và lựa chọn kiến trúc phù hợp cho dự án nhóm.

## Kết quả đạt được

- Hiểu được sáu trụ cột của AWS Well-Architected Framework.
- Nắm được các nguyên tắc bảo mật tài khoản và tài nguyên AWS.
- Hiểu cách giới hạn quyền truy cập bằng IAM và Security Groups.
- Nắm được các phương pháp tối ưu chi phí EC2, RDS, S3 và NAT Gateway.
- Biết cách kiểm tra chi phí và tài nguyên đang hoạt động.
- Tổng hợp được kiến trúc E-commerce từ các bài học trước.
- Hiểu vai trò của tài liệu kiến trúc trong quá trình phát triển dự án.

## Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
|---|---|
| Lo ngại phát sinh chi phí AWS ngoài dự kiến. | Kiểm tra AWS Billing, Credits và xóa tài nguyên không sử dụng. |
| NAT Gateway có thể phát sinh chi phí khi không sử dụng. | Xóa NAT Gateway sau khi hoàn thành bài thực hành. |
| Chưa biết cách đánh giá mức độ bảo mật của hệ thống. | Ôn tập IAM, MFA, Security Groups và AWS Security Best Practices. |
| Chưa quen với việc đánh giá kiến trúc AWS. | Tham khảo sáu trụ cột của Well-Architected Framework. |

## Tài liệu tham khảo

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS Cost Management](https://docs.aws.amazon.com/cost-management/latest/userguide/billing-getting-started.html)
- [Cost and Usage Management](https://000064.awsfcaj.com/)
- [Security Compliance with AWS Security Hub](https://000018.awsfcaj.com/)
- [S3 Security Best Practices](https://000069.awsfcaj.com/)
- [Draw.io](https://app.diagrams.net/)
