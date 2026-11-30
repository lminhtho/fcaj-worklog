
---
title: "Worklog Tuần 10"
date: 2026-11-11
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

# AWS IoT Core, MQTT và Data Pipeline

**Thời gian:** 11/11/2026 – 17/11/2026

## Mục tiêu tuần 10

- Tìm hiểu AWS IoT Core và giao thức MQTT.
- Hiểu cách thu thập và xử lý dữ liệu từ thiết bị IoT.
- Tìm hiểu tích hợp IoT Core với S3, Lambda và DynamoDB.
- Làm quen với AWS Glue và Data Pipeline.
- Tìm hiểu CI/CD và GitHub Actions.
- Hiểu quy trình tự động hóa build và triển khai ứng dụng.

## Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Tư | Tìm hiểu AWS IoT Core, MQTT, Publish/Subscribe, Topic và QoS. | 11/11/2026 | 11/11/2026 | AWS IoT Core |
| Thứ Năm | Tìm hiểu IoT Thing, Certificate, IoT Policy và bảo mật thiết bị. | 12/11/2026 | 12/11/2026 | AWS IoT Documentation |
| Thứ Sáu | Tìm hiểu IoT Rules, tích hợp Lambda, S3, DynamoDB và AWS Glue. | 13/11/2026 | 13/11/2026 | AWS IoT Rules và AWS Glue |
| Thứ Hai | Tìm hiểu CI/CD, GitHub Actions, Workflow, Job, Step và Runner. | 16/11/2026 | 16/11/2026 | GitHub Actions |
| Thứ Ba | Tìm hiểu tự động build Docker Image, triển khai ứng dụng và bảo mật GitHub Secrets. Ôn tập và viết Worklog. | 17/11/2026 | 17/11/2026 | AWS CodePipeline |

## Nội dung học tập và thực hành

### 1. Tìm hiểu AWS IoT Core và MQTT

AWS IoT Core cho phép kết nối các thiết bị IoT với AWS để thu thập, truyền tải và xử lý dữ liệu.

| Khái niệm | Chức năng |
|---|---|
| MQTT | Giao thức truyền dữ liệu nhẹ dành cho thiết bị IoT. |
| Broker | Trung gian tiếp nhận và phân phối thông điệp. |
| Publish | Gửi dữ liệu đến một Topic. |
| Subscribe | Đăng ký nhận dữ liệu từ Topic. |
| QoS | Mức đảm bảo truyền tải thông điệp. |
| IoT Thing | Đại diện cho thiết bị trong AWS IoT Core. |
| IoT Policy | Kiểm soát quyền kết nối và truyền nhận dữ liệu. |
| X.509 Certificate | Xác thực danh tính thiết bị. |

### 2. Thiết kế mô hình dữ liệu IoT

Tham khảo mô hình thu thập dữ liệu từ trạm thời tiết.

MQTT Topic:

```text
weather/station-01/telemetry
```

Dữ liệu JSON:

```json
{
  "station_id": "station-01",
  "timestamp": "2026-11-12T07:00:00Z",
  "temperature_c": 29.4,
  "humidity_percent": 74
}
```

Kiến trúc xử lý dữ liệu tham khảo:

```text
IoT Device
    |
    v
AWS IoT Core (MQTT)
    |
    v
IoT Rule
    |
    +----> Amazon S3
    |           |
    |           v
    |       AWS Glue
    |
    +----> AWS Lambda
                |
                v
          Amazon DynamoDB
```

### 3. Tìm hiểu AWS Glue và Data Pipeline

- Sử dụng Amazon S3 để lưu trữ dữ liệu thô.
- Tìm hiểu AWS Glue Crawler để nhận diện cấu trúc dữ liệu.
- Tìm hiểu AWS Glue Data Catalog để quản lý metadata.
- Làm quen với quy trình ETL (Extract, Transform, Load).
- Tìm hiểu cách xử lý dữ liệu trùng lặp và tối ưu lưu trữ.

### 4. Tìm hiểu CI/CD và GitHub Actions

| Khái niệm | Chức năng |
|---|---|
| CI | Tự động build và kiểm thử mã nguồn. |
| CD | Tự động hóa quá trình phân phối hoặc triển khai ứng dụng. |
| GitHub Actions | Công cụ tự động hóa CI/CD trên GitHub. |
| Workflow | Quy trình tự động hóa được định nghĩa bằng YAML. |
| Job | Tập hợp các bước thực thi. |
| Step | Một bước thực hiện trong Job. |
| Runner | Môi trường thực thi Job. |
| GitHub Secrets | Lưu trữ thông tin nhạy cảm được mã hóa. |
| AWS CodePipeline | Dịch vụ tự động hóa quy trình phát hành ứng dụng trên AWS. |

Quy trình CI/CD tham khảo cho hệ thống E-commerce:

```text
Developer Push Code
        |
        v
GitHub Actions
        |
        v
Build & Test
        |
        v
Build Docker Image
        |
        v
Docker Hub
        |
        v
Deploy to Amazon EC2
        |
        v
Amazon CloudWatch
```

### 5. Tìm hiểu cấu trúc GitHub Actions Workflow

File cấu hình tham khảo:

`.github/workflows/ci.yml`

```yaml
name: Frontend CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build
```

Tìm hiểu cách mở rộng Workflow để build Docker Image, push lên Docker Hub và triển khai ứng dụng trên EC2.

Thông tin đăng nhập Docker Hub và SSH Private Key cần được quản lý bằng GitHub Secrets thay vì lưu trực tiếp trong mã nguồn.

## Kết quả đạt được

- Hiểu được nguyên lý hoạt động của AWS IoT Core và MQTT.
- Thiết kế được mô hình Topic và JSON Payload cho thiết bị IoT.
- Nắm được luồng xử lý dữ liệu từ IoT Core đến S3, Lambda và DynamoDB.
- Hiểu vai trò của AWS Glue trong Data Pipeline.
- Nắm được các khái niệm cơ bản về CI/CD và GitHub Actions.
- Hiểu cấu trúc file Workflow YAML.
- Nắm được quy trình tự động build và triển khai Docker Container.
- Hiểu cách bảo mật thông tin trong CI/CD Pipeline.

## Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
|---|---|
| Chưa quen với giao thức MQTT. | Tìm hiểu mô hình Publish/Subscribe và cách tổ chức Topic. |
| Chưa phân biệt rõ IoT Policy và IAM Policy. | Tham khảo tài liệu về xác thực thiết bị và phân quyền AWS. |
| Chưa hiểu cách xử lý dữ liệu IoT. | Tìm hiểu luồng tích hợp IoT Rules với S3 và Lambda. |
| Chưa quen với GitHub Actions Workflow. | Tham khảo cấu trúc YAML và các Workflow mẫu. |
| Lo ngại lộ thông tin đăng nhập trong CI/CD. | Tìm hiểu GitHub Secrets và nguyên tắc Least Privilege. |

## Tài liệu tham khảo

- [AWS IoT Core Overview](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html)
- [AWS IoT Core Getting Started](https://docs.aws.amazon.com/iot/latest/developerguide/iot-gs.html)
- [AWS IoT Rules](https://docs.aws.amazon.com/iot/latest/developerguide/iot-rules.html)
- [AWS Glue Overview](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Deploying CI/CD with ECS Container](https://000017.awsfcaj.com/)
- [CI/CD with GitHub Actions](https://000017.awsfcaj.com/4-cicd-github/)
- [Deploy Applications to EC2 with AWS CodePipeline](https://000023.awsfcaj.com/)
