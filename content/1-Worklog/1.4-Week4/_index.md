
---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

# Amazon S3 and Object Storage

**Duration:** 05/10/2026 – 09/10/2026

## Week 4 Objectives

- Learn about Amazon S3 and the Object Storage model.
- Understand the differences between Object Storage, Block Storage, and File Storage.
- Explore different S3 Storage Classes.
- Understand access management and data security.
- Learn about Versioning, Lifecycle, and data encryption.
- Understand how to manage storage costs on AWS.

## Tasks Completed During the Week

| Day | Task | Start Date | Completion Date | Reference |
|---|---|---|---|---|
| Monday | Learn about Amazon S3, Buckets, Objects, and Object Keys. | 05/10/2026 | 05/10/2026 | Amazon S3 Documentation |
| Tuesday | Explore S3 Storage Classes and storage costs. | 06/10/2026 | 06/10/2026 | AWS S3 Storage Classes |
| Wednesday | Learn about Bucket Policies, IAM Policies, Block Public Access, and Presigned URLs. | 07/10/2026 | 07/10/2026 | AWS S3 Security |
| Thursday | Learn about Versioning, Delete Markers, SSE-S3, and SSE-KMS encryption. | 08/10/2026 | 08/10/2026 | Amazon S3 Documentation |
| Friday | Explore Lifecycle, Replication, and storage cost optimization. | 09/10/2026 | 09/10/2026 | AWS S3 Lifecycle |

## Learning and Practical Activities

### 1. Understanding Amazon S3

- Learn about the structure of Buckets, Objects, and Object Keys.
- Understand the differences between Object Storage, Block Storage, and File Storage.
- Explore the process of creating an S3 Bucket and uploading data.
- Learn how to organize and manage data within a Bucket.

### 2. Understanding S3 Storage Classes

| Storage Class | Use Case |
|---|---|
| S3 Standard | Frequently accessed data. |
| S3 Intelligent-Tiering | Data with changing access patterns. |
| S3 Standard-IA | Infrequently accessed data. |
| S3 One Zone-IA | Infrequently accessed data stored in a single Availability Zone. |
| S3 Glacier Instant Retrieval | Long-term archival data requiring immediate retrieval. |
| S3 Glacier Flexible Retrieval | Long-term archival data that does not require immediate retrieval. |
| S3 Glacier Deep Archive | Long-term archival data with low storage costs. |

### 3. Understanding Data Security and Management

- Manage access permissions using IAM Policies and Bucket Policies.
- Use Block Public Access to restrict public access.
- Learn about Presigned URLs for granting time-limited access.
- Explore Versioning to manage multiple versions of data.
- Learn about data encryption using SSE-S3 and SSE-KMS.
- Explore Lifecycle Rules to manage data lifecycles and optimize storage costs.

### 4. AWS CLI Commands Explored

```powershell
aws s3 ls
aws s3 ls s3://BUCKET_NAME
aws s3 cp sample.txt s3://BUCKET_NAME/sample.txt
aws s3 sync ./data s3://BUCKET_NAME/data/
aws s3api get-bucket-versioning --bucket BUCKET_NAME
```

## Achievements

- Gained an understanding of how Amazon S3 operates.
- Understood the differences between AWS storage models.
- Learned the use cases of different S3 Storage Classes.
- Understood the differences between IAM Policies and Bucket Policies.
- Understood how to protect data using Versioning and Encryption.
- Learned how to use Lifecycle Rules to optimize storage costs.
- Became familiar with AWS CLI commands for Amazon S3.

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Difficulty distinguishing between different Storage Classes. | Compare storage costs, access frequency, and use cases. |
| Limited understanding of IAM Policies and Bucket Policies. | Refer to AWS documentation on access control mechanisms. |
| Limited understanding of Versioning and Delete Markers. | Explore scenarios involving data updates, deletion, and recovery. |
| Concerns about unauthorized public access to data. | Learn about Block Public Access and the principle of least privilege. |

## References

- [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [S3 Storage Classes](https://aws.amazon.com/s3/storage-classes/)
- [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
