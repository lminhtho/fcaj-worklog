
---
title: "Worklog Tuần 12"
date: 2026-11-24
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

# Capstone: Student Market

**Thời gian:** 24/11/2026 – 29/11/2026

## Mục tiêu tuần 12

- Tổng hợp kiến thức AWS đã học trong chương trình FCAJ.
- Tìm hiểu kiến trúc và mã nguồn dự án Student Market.
- Thiết lập môi trường phát triển Backend và Frontend trên máy local.
- Phát triển và kiểm thử chức năng của dự án nhóm.
- Tìm hiểu CloudFront, Route 53 và AWS Certificate Manager.
- Tổng hợp kiến trúc, hoàn thiện tài liệu dự án và Worklog.
- Ôn tập các phương pháp quản lý và tối ưu chi phí AWS.

## Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Ba | Clone mã nguồn Backend và Frontend, cấu hình PostgreSQL và chạy dự án trên localhost. | 24/11/2026 | 24/11/2026 | GitHub Project Repository |
| Thứ Tư | Tìm hiểu cấu trúc dự án, REST API, kiến trúc Serverless và luồng xử lý dữ liệu. | 25/11/2026 | 25/11/2026 | AWS Architecture Center |
| Thứ Năm | Tìm hiểu CloudFront, Route 53, ACM và quy trình xử lý hình ảnh bằng S3, Lambda. | 26/11/2026 | 26/11/2026 | AWS Documentation |
| Thứ Sáu | Phát triển chức năng giỏ hàng, kiểm tra giao diện và cập nhật mã nguồn lên GitHub. | 27/11/2026 | 27/11/2026 | Student Market Repository |
| Chủ Nhật | Tổng hợp kiến trúc dự án, ôn tập kiến thức AWS và hoàn thiện Worklog. | 29/11/2026 | 29/11/2026 | AWS Well-Architected Framework |

## Nội dung học tập và thực hành

### 1. Giới thiệu dự án Student Market

Student Market (Student Flea Market) là nền tảng hỗ trợ sinh viên mua bán và trao đổi các sản phẩm đã qua sử dụng như giáo trình, tài liệu học tập, thiết bị điện tử và đồ dùng cá nhân.

Các chức năng chính:

- Đăng ký và đăng nhập tài khoản.
- Đăng bán và quản lý sản phẩm.
- Tìm kiếm và phân loại sản phẩm.
- Giỏ hàng và yêu cầu giao dịch.
- Trao đổi sản phẩm giữa sinh viên.
- Nhắn tin giữa người mua và người bán.
- Đánh giá và báo cáo người dùng.

### 2. Công nghệ sử dụng trong dự án

| Thành phần | Công nghệ |
|---|---|
| Frontend | Next.js, TypeScript |
| Backend | ASP.NET Core (.NET 8) |
| Database | PostgreSQL |
| Frontend Hosting | Vercel |
| Database Hosting | Supabase |
| Cloud Infrastructure | Amazon Web Services |
| Infrastructure as Code | AWS SAM, CloudFormation |
| Version Control | Git, GitHub |
| Project Management | Jira |

### 3. Thiết lập môi trường phát triển

Clone mã nguồn dự án từ GitHub:

```powershell
git clone https://github.com/AWS-Final-Project-Season-4/student-flea-market-be.git

git clone https://github.com/AWS-Final-Project-Season-4/student-flea-market-fe.git
```

Khởi chạy Backend:

```powershell
cd student-flea-market-be
dotnet restore
dotnet build
dotnet run --project .\StudentFleaMarket.API\StudentFleaMarket.API.csproj
```

Khởi chạy Frontend:

```powershell
cd student-flea-market-fe
npm.cmd install
npm.cmd run dev
```

Kết quả môi trường phát triển:

| Thành phần | Địa chỉ |
|---|---|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:5033 |
| PostgreSQL | localhost:5432 |

### 4. Phát triển chức năng dự án

Trong quá trình tham gia dự án nhóm, thực hiện các công việc:

- Tìm hiểu cấu trúc mã nguồn Frontend và Backend.
- Phát triển chức năng giỏ hàng.
- Bổ sung nút thêm sản phẩm vào giỏ hàng.
- Sử dụng Zustand để quản lý trạng thái giỏ hàng.
- Tìm hiểu giải pháp nhập địa chỉ giao dịch và tích hợp Google Maps.
- Kiểm tra giao diện và xử lý lỗi trong quá trình phát triển.
- Quản lý mã nguồn trên branch cá nhân và cập nhật lên GitHub.

### 5. Kiến trúc AWS của Student Market

Dự án sử dụng kiến trúc Serverless nhằm giảm công việc quản trị máy chủ và tối ưu chi phí vận hành.

| Dịch vụ AWS | Vai trò trong dự án |
|---|---|
| AWS Lambda | Xử lý Backend API và hình ảnh sản phẩm. |
| Amazon API Gateway | Tiếp nhận và chuyển tiếp HTTP Request đến Lambda. |
| Amazon S3 | Lưu trữ hình ảnh gốc và hình ảnh đã xử lý. |
| Amazon CloudFront | Phân phối hình ảnh và chuyển tiếp API Request. |
| AWS WAF | Bảo vệ hệ thống trước các request độc hại. |
| AWS IAM | Quản lý quyền truy cập tài nguyên. |
| AWS KMS | Hỗ trợ mã hóa dữ liệu và thông tin nhạy cảm. |
| AWS Systems Manager Parameter Store | Quản lý Connection String, JWT Key và Secret. |
| Amazon SQS | Lưu thông tin các sự kiện xử lý ảnh thất bại. |
| Amazon SNS | Gửi thông báo cảnh báo qua Email. |
| Amazon CloudWatch | Giám sát Metrics, Logs và Alarms. |
| AWS CloudTrail | Theo dõi và kiểm toán hoạt động API. |
| AWS SAM / CloudFormation | Quản lý và triển khai hạ tầng bằng mã nguồn. |
| AWS Budgets / Cost Explorer | Theo dõi và quản lý chi phí. |

Các dịch vụ ECS Fargate, ALB, CodeBuild và ECR được sử dụng như phương án hỗ trợ tùy chọn cho Realtime Chat và quá trình build ứng dụng.

### 6. Sơ đồ kiến trúc hệ thống

```text
User (Browser)
      |
      +----> Vercel (Next.js Frontend)
      |
      v
Amazon CloudFront
      |
    AWS WAF
      |
      +---- /api/* ----> Amazon API Gateway
      |                         |
      |                         v
      |                  AWS Lambda (.NET 8)
      |                         |
      |                         v
      |                  Supabase PostgreSQL
      |
      +---- /processed/* ----> Amazon S3 (OAC)

Image Processing Pipeline:

User
  |
  v
Presigned URL
  |
  v
Amazon S3 (raw/)
  |
  v
Lambda ImageProcessor
  |
  +----> Amazon S3 (processed/)
  |
  +----> Amazon SQS (Failed Events)

Monitoring:
CloudWatch Alarm --> SNS --> Email
```

Region chính của dự án là ap-southeast-1 (Singapore).

Frontend được triển khai trên Vercel và PostgreSQL được triển khai trên Supabase. Kiến trúc chính không sử dụng EC2, RDS hoặc NAT Gateway nhằm giảm chi phí vận hành.

### 7. Tìm hiểu CloudFront, Route 53 và ACM

| Dịch vụ | Chức năng |
|---|---|
| Amazon CloudFront | CDN giúp phân phối nội dung, giảm độ trễ và hỗ trợ HTTPS. |
| Amazon Route 53 | Dịch vụ DNS hỗ trợ quản lý và định tuyến tên miền. |
| AWS Certificate Manager | Quản lý chứng chỉ TLS/SSL cho kết nối HTTPS. |
| Origin Access Control | Cho phép CloudFront truy cập S3 Bucket private theo quyền được cấp. |
| AWS WAF | Lọc request độc hại và giới hạn tần suất truy cập API. |

Cấu hình CloudFront trong kiến trúc Student Market:

| Path Pattern | Origin | Chức năng |
|---|---|---|
| /api/* | Amazon API Gateway | Chuyển tiếp REST API Request. |
| /processed/* | Amazon S3 | Phân phối hình ảnh đã xử lý. |
| /hubs/* | Application Load Balancer | Hỗ trợ Realtime Chat khi được bật. |

Tìm hiểu cách sử dụng Route 53 và ACM để cấu hình Custom Domain và HTTPS trong tương lai.

### 8. Quy trình xử lý hình ảnh sản phẩm

- Backend tạo Presigned URL cho người dùng upload ảnh.
- Hình ảnh gốc được tải trực tiếp lên S3 tại thư mục raw/.
- S3 Event kích hoạt Lambda ImageProcessor.
- Lambda chuyển đổi hình ảnh sang định dạng WebP.
- Hình ảnh được lưu vào thư mục processed/.
- CloudFront phân phối hình ảnh đến người dùng thông qua OAC.
- Các sự kiện xử lý thất bại được chuyển đến SQS để theo dõi và xử lý lại.

Quy trình này giúp giảm tải cho Backend API và tối ưu dung lượng hình ảnh.

### 9. Bảo mật và tối ưu chi phí

- Áp dụng Least Privilege cho IAM Role.
- Không lưu mật khẩu và Secret trực tiếp trong mã nguồn.
- Sử dụng SSM Parameter Store và KMS để bảo vệ thông tin nhạy cảm.
- Giữ S3 Bucket ở chế độ Private.
- Sử dụng AWS WAF để bảo vệ API.
- Theo dõi lỗi thông qua CloudWatch và SNS.
- Sử dụng AWS Budgets và Cost Explorer để theo dõi chi phí.
- Chỉ bật các tài nguyên Realtime Chat khi cần thiết.
- Kiểm tra và dọn dẹp tài nguyên thực hành không còn sử dụng.

### 10. Tổng kết kiến thức sau 12 tuần

| Chủ đề | Kiến thức và kỹ năng tích lũy |
|---|---|
| Cloud Fundamentals | Hiểu Cloud Computing, Region, Availability Zone và AWS Global Infrastructure. |
| IAM và Security | Hiểu IAM User, Role, Policy, MFA và Least Privilege. |
| Compute | Thực hành tạo EC2, kết nối SSH và triển khai Nginx. |
| Storage | Tìm hiểu Amazon S3, Storage Class, Versioning và Lifecycle. |
| Networking | Thực hành VPC, Public/Private Subnet, Route Table và Security Group. |
| Database | Thực hành tạo RDS MySQL và kết nối Database từ EC2. |
| Serverless | Tìm hiểu Lambda, API Gateway và DynamoDB. |
| Infrastructure as Code | Tìm hiểu CloudFormation và AWS SAM. |
| Monitoring | Thực hành theo dõi CloudWatch Metrics, tạo SNS Topic và sử dụng AWS CLI. |
| DevOps | Tìm hiểu Docker, GitHub Actions và CI/CD Pipeline. |
| Data Pipeline | Tìm hiểu AWS IoT Core, MQTT và AWS Glue. |
| Cost Optimization | Kiểm tra Billing, AWS Credits và dọn dẹp tài nguyên. |
| Capstone Project | Áp dụng kiến thức vào dự án Student Market. |

## Kết quả đạt được

- Thiết lập và chạy được Backend, Frontend của Student Market trên localhost.
- Cấu hình và kết nối PostgreSQL phục vụ phát triển dự án.
- Tham gia phát triển chức năng giỏ hàng và cập nhật mã nguồn lên GitHub.
- Hiểu được kiến trúc Serverless của dự án Student Market.
- Nắm được luồng xử lý API và hình ảnh sản phẩm trên AWS.
- Hiểu vai trò của CloudFront, Route 53, ACM và AWS WAF.
- Tổng hợp kiến thức và kỹ năng đã học trong 12 tuần.
- Hoàn thiện nội dung Worklog và chuẩn bị tài liệu tổng kết dự án.

## Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
|---|---|
| Backend gặp lỗi kết nối PostgreSQL. | Kiểm tra Database Service, Connection String và thông tin xác thực. |
| PowerShell không cho phép chạy npm. | Sử dụng npm.cmd để khởi chạy Frontend. |
| Gặp lỗi trong quá trình phát triển chức năng giỏ hàng. | Kiểm tra TypeScript Interface, Component Props và State Management. |
| Chưa hiểu rõ kiến trúc Serverless của dự án. | Phân tích vai trò từng dịch vụ AWS và luồng xử lý dữ liệu. |
| Lo ngại phát sinh chi phí AWS. | Kiểm tra Billing, AWS Credits và quản lý tài nguyên không sử dụng. |

## Tài liệu tham khảo

- [Student Market Backend](https://github.com/AWS-Final-Project-Season-4/student-flea-market-be)
- [Student Market Frontend](https://github.com/AWS-Final-Project-Season-4/student-flea-market-fe)
- [Content Delivery with Amazon CloudFront](https://000094.awsfcaj.com/)
- [Hybrid DNS Management with Amazon Route 53](https://000010.awsfcaj.com/)
- [Custom Domains and SSL for Serverless Applications](https://000082.awsfcaj.com/)
- [Cost and Usage Management](https://000064.awsfcaj.com/)
- [AWS SAM Developer Guide](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/)
- [Amazon S3 Presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [Amazon CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)

## Kế hoạch sau chương trình

- Tiếp tục hoàn thiện các chức năng của dự án Student Market.
- Hoàn thiện Workshop, Proposal và tài liệu triển khai dự án.
- Nâng cao kỹ năng phát triển Backend và Frontend.
- Tìm hiểu chuyên sâu về AWS Serverless, DevOps và Cloud Security.
- Chuẩn bị kiến thức cho chứng chỉ AWS Certified Cloud Practitioner và AWS Certified Solutions Architect – Associate.
