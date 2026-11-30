
---
title: "Worklog Tuần 7"
date: 2026-10-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

# Serverless: Lambda, API Gateway và Event-Driven Architecture

**Thời gian:** 23/10/2026 – 28/10/2026

## Mục tiêu tuần 7

- Tìm hiểu kiến trúc Serverless và Event-Driven Architecture.
- Làm quen với AWS Lambda và Amazon API Gateway.
- Tìm hiểu cách xây dựng REST API cho hệ thống E-commerce.
- Tìm hiểu cách kết nối Lambda với DynamoDB.
- Hiểu cách sử dụng IAM Role để cấp quyền cho Lambda.
- Tìm hiểu cách kiểm thử API bằng Postman.

## Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Sáu | Tìm hiểu Serverless Architecture và AWS Lambda. | 23/10/2026 | 23/10/2026 | AWS Lambda Documentation |
| Thứ Bảy | Thực hành khởi tạo Lambda Function, tìm hiểu Handler, Memory và Timeout. | 24/10/2026 | 24/10/2026 | AWS Lambda Getting Started |
| Thứ Hai | Tìm hiểu API Gateway, HTTP API, Route và Integration. | 26/10/2026 | 26/10/2026 | Amazon API Gateway |
| Thứ Ba | Tìm hiểu IAM Execution Role và xây dựng API quản lý sản phẩm với DynamoDB. | 27/10/2026 | 27/10/2026 | AWS Lambda và DynamoDB |
| Thứ Tư | Tìm hiểu kiểm thử API bằng Postman, CloudWatch Logs và xử lý lỗi. | 28/10/2026 | 28/10/2026 | AWS Documentation |

## Nội dung học tập và thực hành

### 1. Tìm hiểu kiến trúc Serverless

Serverless cho phép xây dựng và triển khai ứng dụng mà không cần trực tiếp quản lý máy chủ.

Kiến trúc tham khảo cho hệ thống E-commerce:

```text
Client / Postman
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

Amazon CloudWatch được sử dụng để theo dõi log và hoạt động của Lambda.

### 2. Khởi tạo AWS Lambda

Cấu hình Lambda Function tham khảo:

| Thông tin | Cấu hình |
|---|---|
| Function Name | ecommerce-product-api |
| Region | us-east-1 |
| Runtime | Python 3.12 |
| Memory | 128 MB |
| Timeout | 10 seconds |
| Execution Role | IAM Role dành cho Lambda |

Lambda Function cơ bản:

```python
import json

def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "body": json.dumps({
            "message": "Welcome to E-commerce API"
        })
    }
```

### 3. Tìm hiểu API Gateway và REST API

Thiết kế các API quản lý sản phẩm cho hệ thống E-commerce.

| Method | Endpoint | Chức năng |
|---|---|---|
| GET | /products | Lấy danh sách sản phẩm |
| GET | /products/{id} | Lấy thông tin sản phẩm |
| POST | /products | Thêm sản phẩm |
| PUT | /products/{id} | Cập nhật sản phẩm |
| DELETE | /products/{id} | Xóa sản phẩm |

Tìm hiểu cách tích hợp API Gateway với Lambda và sử dụng Postman để kiểm thử các HTTP Request.

### 4. Tìm hiểu kết nối Lambda với DynamoDB

- Tìm hiểu cách lưu trữ thông tin sản phẩm trong DynamoDB.
- Sử dụng Product ID làm Partition Key.
- Tìm hiểu các thao tác PutItem, GetItem, UpdateItem và DeleteItem.
- Sử dụng IAM Execution Role để cấp quyền truy cập DynamoDB.
- Áp dụng nguyên tắc Least Privilege thay vì lưu Access Key trực tiếp trong mã nguồn.

### 5. Tìm hiểu giám sát và xử lý lỗi

- Theo dõi Lambda Logs bằng Amazon CloudWatch.
- Phân biệt HTTP Status Code 2xx, 4xx và 5xx.
- Tìm hiểu CORS, Cold Start, Retry và Idempotency.
- Phân biệt Synchronous và Asynchronous Invocation.
- Tìm hiểu cách quản lý chi phí Serverless.

## Kết quả đạt được

- Hiểu được cách hoạt động của kiến trúc Serverless.
- Nắm được quy trình khởi tạo và cấu hình Lambda Function.
- Hiểu cách tích hợp API Gateway với Lambda.
- Thiết kế được các REST API cơ bản cho hệ thống E-commerce.
- Hiểu cách sử dụng IAM Role để cấp quyền truy cập DynamoDB.
- Nắm được quy trình kiểm thử API bằng Postman.
- Hiểu cách giám sát Lambda thông qua CloudWatch Logs.

## Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
|---|---|
| Chưa quen với kiến trúc Serverless. | Tìm hiểu luồng xử lý giữa API Gateway, Lambda và DynamoDB. |
| Chưa hiểu cách cấp quyền cho Lambda. | Tìm hiểu IAM Execution Role và nguyên tắc Least Privilege. |
| Chưa quen với cách thiết kế REST API. | Tham khảo các phương thức HTTP GET, POST, PUT và DELETE. |
| Chưa hiểu cách kiểm tra lỗi Lambda. | Tìm hiểu CloudWatch Logs và HTTP Status Code. |

## Tài liệu tham khảo

- [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Lambda Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
- [Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html)
- [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html)
- [Postman](https://www.postman.com/)
