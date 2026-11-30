
---
title: "Worklog Tuần 8"
date: 2026-10-29
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

# Infrastructure as Code: CloudFormation và AWS SAM

**Thời gian:** 29/10/2026 – 04/11/2026

## Mục tiêu tuần 8

- Tìm hiểu Infrastructure as Code (IaC).
- Làm quen với AWS CloudFormation và AWS SAM.
- Hiểu cấu trúc và cách quản lý template YAML.
- Tìm hiểu cách triển khai ứng dụng Serverless bằng AWS SAM.
- Tìm hiểu cách xây dựng React Frontend và kết nối Backend API.
- Tìm hiểu triển khai giao diện website trên Amazon S3.

## Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Năm | Tìm hiểu Infrastructure as Code và AWS CloudFormation. | 29/10/2026 | 29/10/2026 | AWS CloudFormation |
| Thứ Sáu | Tìm hiểu cấu trúc YAML Template, Resources, Parameters và Outputs. | 30/10/2026 | 30/10/2026 | CloudFormation Documentation |
| Thứ Hai | Tìm hiểu Stack, Change Set, Rollback và AWS SAM. | 02/11/2026 | 02/11/2026 | AWS SAM Documentation |
| Thứ Ba | Tìm hiểu React, Vite, Axios và cách kết nối Frontend với Backend API. | 03/11/2026 | 03/11/2026 | Frontend Development for Serverless APIs |
| Thứ Tư | Tìm hiểu CORS, S3 Static Hosting, quản lý và dọn dẹp tài nguyên. | 04/11/2026 | 04/11/2026 | Amazon S3 Documentation |

## Nội dung học tập và thực hành

### 1. Tìm hiểu Infrastructure as Code

Infrastructure as Code cho phép quản lý và triển khai hạ tầng AWS thông qua mã nguồn thay vì cấu hình thủ công trên AWS Console.

- Tìm hiểu cấu trúc CloudFormation Template.
- Tìm hiểu Resources, Parameters, Outputs và Conditions.
- Hiểu cách tạo, cập nhật và xóa CloudFormation Stack.
- Tìm hiểu Change Set, Rollback và Drift Detection.

### 2. Tìm hiểu AWS SAM

AWS SAM hỗ trợ xây dựng và triển khai các ứng dụng Serverless trên AWS.

Ví dụ template triển khai Lambda Function và API Gateway:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  ProductFunction:
    Type: AWS::Serverless::Function
    Properties:
      Runtime: python3.12
      Handler: app.lambda_handler
      CodeUri: src/
      MemorySize: 128
      Timeout: 10
      Events:
        ProductApi:
          Type: HttpApi
          Properties:
            Path: /products
            Method: GET
```

Các lệnh AWS SAM tìm hiểu:

```powershell
sam --version
sam validate
sam build
sam deploy --guided
sam delete
```

### 3. Tìm hiểu Frontend Integration

Tìm hiểu các công nghệ hỗ trợ xây dựng giao diện cho hệ thống E-commerce:

| Công nghệ | Chức năng |
|---|---|
| React | Xây dựng giao diện người dùng. |
| Vite | Khởi tạo và build Frontend Project. |
| Axios | Gửi HTTP Request đến Backend API. |
| React Router | Điều hướng giữa các trang. |
| CORS | Kiểm soát truy cập giữa các Origin khác nhau. |
| Amazon S3 | Lưu trữ và triển khai website tĩnh. |

Các lệnh khởi tạo React Project tham khảo:

```powershell
npm create vite@latest ecommerce-frontend -- --template react
cd ecommerce-frontend
npm install
npm install axios react-router-dom
npm run dev
```

### 4. Kiến trúc hệ thống tham khảo

```text
User (Browser)
      |
      v
React Frontend (Amazon S3)
      |
      v
Amazon API Gateway
      |
      v
AWS Lambda
      |
      v
Amazon DynamoDB
```

CloudFormation và AWS SAM hỗ trợ quản lý các tài nguyên trong kiến trúc Serverless.

### 5. Tìm hiểu triển khai và quản lý tài nguyên

- Tìm hiểu cách build React Frontend bằng npm run build.
- Tìm hiểu cách triển khai website tĩnh trên Amazon S3.
- Tìm hiểu cấu hình CORS khi gọi Backend API.
- Tìm hiểu DeletionPolicy, Retain và Snapshot.
- Kiểm tra tài nguyên và chi phí sau khi triển khai.

## Kết quả đạt được

- Hiểu được lợi ích của Infrastructure as Code.
- Nắm được cấu trúc cơ bản của CloudFormation Template.
- Hiểu quy trình quản lý vòng đời CloudFormation Stack.
- Làm quen với AWS SAM và các lệnh cơ bản.
- Hiểu cách triển khai Lambda và API Gateway thông qua template.
- Nắm được vai trò của React, Vite và Axios.
- Hiểu luồng kết nối giữa Frontend và Backend API.
- Nắm được quy trình triển khai website tĩnh trên Amazon S3.

## Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
|---|---|
| Chưa quen với cú pháp YAML. | Tham khảo các template mẫu trong tài liệu AWS. |
| Chưa phân biệt rõ CloudFormation và AWS SAM. | Tìm hiểu mục đích và phạm vi sử dụng của từng công cụ. |
| Chưa hiểu rõ cách Frontend kết nối Backend API. | Tìm hiểu Axios, HTTP Request và REST API. |
| Chưa hiểu cơ chế CORS. | Tham khảo cách cấu hình CORS trên API Gateway. |
| Lo ngại tài nguyên còn tồn tại sau khi xóa Stack. | Tìm hiểu DeletionPolicy và kiểm tra AWS Console sau khi dọn dẹp. |


## Tài liệu tham khảo

- [AWS CloudFormation Getting Started](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/GettingStarted.html)
- [CloudFormation Template Anatomy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html)
- [AWS SAM Getting Started](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-getting-started.html)
- [Frontend Development for Serverless APIs](https://000079.awsfcaj.com/)
- [Frontend Integration with API Gateway](https://000135.awsfcaj.com/)
- [Static Website Hosting with Amazon S3](https://000057.awsfcaj.com/)
- [React Documentation](https://react.dev/)
- [Vite Documentation](https://vite.dev/)

