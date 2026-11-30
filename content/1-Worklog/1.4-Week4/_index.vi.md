
---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

# Amazon S3 và Object Storage

**Thời gian:** 05/10/2026 – 09/10/2026

## Mục tiêu tuần 4

- Tìm hiểu Amazon S3 và mô hình Object Storage.
- Phân biệt Object Storage, Block Storage và File Storage.
- Tìm hiểu các loại S3 Storage Class.
- Hiểu cách quản lý quyền truy cập và bảo mật dữ liệu.
- Tìm hiểu Versioning, Lifecycle và mã hóa dữ liệu.
- Nắm được cách quản lý chi phí lưu trữ trên AWS.

## Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | Tìm hiểu Amazon S3, Bucket, Object và Object Key. | 05/10/2026 | 05/10/2026 | Amazon S3 Documentation |
| Thứ Ba | Tìm hiểu các S3 Storage Class và chi phí lưu trữ. | 06/10/2026 | 06/10/2026 | AWS S3 Storage Classes |
| Thứ Tư | Tìm hiểu Bucket Policy, IAM Policy, Block Public Access và Presigned URL. | 07/10/2026 | 07/10/2026 | AWS S3 Security |
| Thứ Năm | Tìm hiểu Versioning, Delete Marker và mã hóa SSE-S3, SSE-KMS. | 08/10/2026 | 08/10/2026 | Amazon S3 Documentation |
| Thứ Sáu | Tìm hiểu Lifecycle, Replication và cách tối ưu chi phí lưu trữ. | 09/10/2026 | 09/10/2026 | AWS S3 Lifecycle |

## Nội dung học tập và thực hành

### 1. Tìm hiểu Amazon S3

- Tìm hiểu cấu trúc Bucket, Object và Object Key.
- Phân biệt Object Storage, Block Storage và File Storage.
- Tìm hiểu quy trình tạo S3 Bucket và tải dữ liệu lên.
- Tìm hiểu cách tổ chức và quản lý dữ liệu trong Bucket.

### 2. Tìm hiểu S3 Storage Classes

| Storage Class | Mục đích sử dụng |
|---|---|
| S3 Standard | Dữ liệu được truy cập thường xuyên. |
| S3 Intelligent-Tiering | Dữ liệu có tần suất truy cập thay đổi. |
| S3 Standard-IA | Dữ liệu ít được truy cập. |
| S3 One Zone-IA | Dữ liệu ít truy cập, lưu trong một Availability Zone. |
| S3 Glacier Instant Retrieval | Dữ liệu lưu trữ dài hạn cần truy xuất tức thời. |
| S3 Glacier Flexible Retrieval | Dữ liệu lưu trữ dài hạn, không cần truy xuất ngay. |
| S3 Glacier Deep Archive | Dữ liệu lưu trữ dài hạn với chi phí thấp. |

### 3. Tìm hiểu bảo mật và quản lý dữ liệu

- Quản lý quyền truy cập bằng IAM Policy và Bucket Policy.
- Sử dụng Block Public Access để hạn chế truy cập công khai.
- Tìm hiểu Presigned URL để cấp quyền truy cập có thời hạn.
- Tìm hiểu Versioning để quản lý các phiên bản dữ liệu.
- Tìm hiểu mã hóa dữ liệu bằng SSE-S3 và SSE-KMS.
- Tìm hiểu Lifecycle Rules để quản lý vòng đời dữ liệu và tối ưu chi phí.

### 4. Các lệnh AWS CLI tìm hiểu

```powershell
aws s3 ls
aws s3 ls s3://BUCKET_NAME
aws s3 cp sample.txt s3://BUCKET_NAME/sample.txt
aws s3 sync ./data s3://BUCKET_NAME/data/
aws s3api get-bucket-versioning --bucket BUCKET_NAME
```

## Kết quả đạt được

- Hiểu được cách hoạt động của Amazon S3.
- Phân biệt được các mô hình lưu trữ trên AWS.
- Nắm được mục đích sử dụng của các S3 Storage Class.
- Phân biệt được IAM Policy và Bucket Policy.
- Hiểu cách bảo vệ dữ liệu bằng Versioning và Encryption.
- Hiểu cách sử dụng Lifecycle để tối ưu chi phí lưu trữ.
- Làm quen với các lệnh AWS CLI dành cho Amazon S3.

## Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
|---|---|
| Chưa phân biệt rõ các loại Storage Class. | So sánh chi phí, tần suất truy cập và mục đích sử dụng. |
| Chưa hiểu rõ IAM Policy và Bucket Policy. | Tham khảo tài liệu AWS về cơ chế phân quyền. |
| Chưa hiểu cách hoạt động của Versioning và Delete Marker. | Tìm hiểu các trường hợp cập nhật, xóa và khôi phục dữ liệu. |
| Lo ngại dữ liệu bị truy cập công khai. | Tìm hiểu Block Public Access và nguyên tắc Least Privilege. |

## Tài liệu tham khảo

- [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [S3 Storage Classes](https://aws.amazon.com/s3/storage-classes/)
- [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
