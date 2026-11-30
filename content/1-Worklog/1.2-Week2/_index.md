
---
title: "Week 2 Worklog"
date: 2026-09-22
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# AWS Account, IAM, STS, CLI, and Budget

**Duration:** 22/09/2026 – 26/09/2026

## Week 2 Objectives

- Learn about AWS Identity and Access Management (IAM).
- Understand the differences between Root User, IAM User, IAM Group, and IAM Role.
- Learn about account security using MFA.
- Understand the IAM Policy structure and the principle of least privilege.
- Become familiar with AWS STS and AWS CLI.
- Learn how to manage costs using AWS Budgets.

## Tasks Completed During the Week

| Day | Task | Start Date | Completion Date | Reference |
|---|---|---|---|---|
| Tuesday | Learn about Root User, IAM User, IAM Group, IAM Role, and MFA. | 22/09/2026 | 22/09/2026 | AWS IAM Documentation |
| Wednesday | Explore the JSON structure and components of IAM Policies. | 23/09/2026 | 23/09/2026 | AWS IAM Policy |
| Thursday | Learn about Allow, Deny, Permissions Boundaries, and access control principles. | 24/09/2026 | 24/09/2026 | AWS IAM Documentation |
| Friday | Learn about AWS STS, Temporary Credentials, AWS CLI, and Regions. | 25/09/2026 | 25/09/2026 | AWS CLI Documentation |
| Saturday | Learn about Least Privilege, AWS Budgets, and Cost Explorer. | 26/09/2026 | 26/09/2026 | AWS Billing and Cost Management |

## Learning and Practical Activities

- Learn how to manage users, user groups, and access permissions through IAM.
- Become familiar with IAM Policy structures and how to grant permissions for individual services.
- Learn how to protect AWS accounts using MFA.
- Explore temporary security credentials through AWS STS.
- Become familiar with AWS CLI and basic commands on PowerShell.
- Learn how to review AWS Credits, Billing, and AWS Budgets.
- Understand the principle of least privilege.

### AWS CLI Commands Explored

```powershell
aws --version
aws configure list
aws sts get-caller-identity
aws ec2 describe-regions
```

## Achievements

- Understood the differences between Root User, IAM User, IAM Group, and IAM Role.
- Understood the structure and operation of IAM Policies.
- Understood the role of MFA in account security.
- Gained an understanding of the principle of least privilege.
- Understood the purpose of AWS STS and temporary security credentials.
- Became familiar with basic AWS CLI command syntax.
- Learned how to monitor and control AWS costs.
- Developed foundational knowledge of security and access management in preparation for Amazon EC2 practical exercises.

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Difficulty distinguishing between IAM Users and IAM Roles. | Refer to AWS documentation and explore practical use cases. |
| Limited familiarity with the JSON structure of IAM Policies. | Learn the purpose of Effect, Action, Resource, and Condition. |
| Limited familiarity with AWS CLI commands. | Refer to AWS documentation and explore basic command syntax. |
| Concerns about granting excessive permissions. | Learn and apply the principle of least privilege. |

## References

- [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [IAM JSON Policy Elements](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html)
- [Policy Evaluation Logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [AWS CLI Documentation](https://docs.aws.amazon.com/cli/latest/userguide/)
- [AWS Security Token Service](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html)
- [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/)
