
---
title: "Worklog Tuần 2"
date: 2026-09-22
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# AWS Account, IAM, STS, CLI và Budget

**Thời gian:** 22/09/2026 – 26/09/2026

## Mục tiêu tuần 2

- Tìm hiểu AWS Identity and Access Management (IAM).
- Phân biệt Root User, IAM User, IAM Group và IAM Role.
- Tìm hiểu bảo mật tài khoản bằng MFA.
- Hiểu cấu trúc IAM Policy và nguyên tắc Least Privilege.
- Làm quen với AWS STS và AWS CLI.
- Tìm hiểu cách quản lý chi phí bằng AWS Budgets.

## Các công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Ba | Tìm hiểu Root User, IAM User, IAM Group, IAM Role và MFA. | 22/09/2026 | 22/09/2026 | AWS IAM Documentation |
| Thứ Tư | Tìm hiểu cấu trúc JSON và các thành phần của IAM Policy. | 23/09/2026 | 23/09/2026 | AWS IAM Policy |
| Thứ Năm | Tìm hiểu Allow, Deny, Permissions Boundary và nguyên tắc phân quyền. | 24/09/2026 | 24/09/2026 | AWS IAM Documentation |
| Thứ Sáu | Tìm hiểu AWS STS, Temporary Credentials, AWS CLI và Region. | 25/09/2026 | 25/09/2026 | AWS CLI Documentation |
| Thứ Bảy | Tìm hiểu Least Privilege, AWS Budgets và Cost Explorer. | 26/09/2026 | 26/09/2026 | AWS Billing and Cost Management |

## Nội dung học tập và thực hành

- Tìm hiểu cách quản lý người dùng, nhóm người dùng và quyền truy cập thông qua IAM.
- Làm quen với cấu trúc IAM Policy và cách cấp quyền cho từng dịch vụ.
- Tìm hiểu cách bảo vệ tài khoản AWS bằng MFA.
- Tìm hiểu thông tin xác thực tạm thời thông qua AWS STS.
- Làm quen với AWS CLI và các lệnh cơ bản trên PowerShell.
- Tìm hiểu cách kiểm tra AWS Credits, Billing và AWS Budgets.
- Hiểu nguyên tắc cấp quyền tối thiểu (Least Privilege).

### Các lệnh AWS CLI tìm hiểu

```powershell
aws --version
aws configure list
aws sts get-caller-identity
aws ec2 describe-regions
```

## Kết quả đạt được

- Phân biệt được Root User, IAM User, IAM Group và IAM Role.
- Hiểu cấu trúc và cách hoạt động của IAM Policy.
- Hiểu vai trò của MFA trong bảo mật tài khoản.
- Nắm được nguyên tắc Least Privilege.
- Hiểu mục đích sử dụng AWS STS và thông tin xác thực tạm thời.
- Làm quen với cú pháp các lệnh AWS CLI cơ bản.
- Hiểu cách theo dõi và kiểm soát chi phí trên AWS.
- Chuẩn bị kiến thức về bảo mật và phân quyền trước khi thực hành Amazon EC2.

## Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
|---|---|
| Chưa phân biệt rõ IAM User và IAM Role. | Tham khảo tài liệu AWS và các trường hợp sử dụng thực tế. |
| Chưa quen với cấu trúc JSON của IAM Policy. | Tìm hiểu ý nghĩa của Effect, Action, Resource và Condition. |
| Chưa quen với các lệnh AWS CLI. | Tham khảo tài liệu hướng dẫn và tìm hiểu cú pháp lệnh cơ bản. |
| Lo ngại cấp quyền quá mức cần thiết. | Tìm hiểu và áp dụng nguyên tắc Least Privilege. |

## Tài liệu tham khảo

- [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [IAM JSON Policy Elements](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html)
- [Policy Evaluation Logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [AWS CLI Documentation](https://docs.aws.amazon.com/cli/latest/userguide/)
- [AWS Security Token Service](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html)
- [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/)
