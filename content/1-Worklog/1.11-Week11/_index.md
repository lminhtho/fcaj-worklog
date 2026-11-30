
---
title: "Week 11 Worklog"
date: 2026-11-18
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Security, Cost Optimization, and Well-Architected

**Duration:** 18/11/2026 – 23/11/2026

## Week 11 Objectives

- Learn about the six pillars of the AWS Well-Architected Framework.
- Review IAM security, MFA, and Security Groups.
- Learn about AWS Cost Explorer and AWS Pricing Calculator.
- Review and optimize AWS resource costs.
- Evaluate the E-commerce system architecture.
- Learn how to create architecture documentation and deployment guides.

## Tasks Completed During the Week

| Day | Task | Start Date | Completion Date | Reference |
|---|---|---|---|---|
| Wednesday | Learn about the six pillars of the AWS Well-Architected Framework. | 18/11/2026 | 18/11/2026 | AWS Well-Architected Framework |
| Thursday | Review IAM, MFA, Least Privilege, and AWS account security. | 19/11/2026 | 19/11/2026 | AWS Security Documentation |
| Friday | Review Security Groups, VPC, EC2, RDS, and learn about S3 security. | 20/11/2026 | 20/11/2026 | AWS Security Best Practices |
| Saturday | Learn about Cost Explorer, Pricing Calculator, and cost optimization strategies. | 21/11/2026 | 21/11/2026 | Cost and Usage Management |
| Monday | Summarize the system architecture, learn how to write project documentation, and finalize the Worklog. | 23/11/2026 | 23/11/2026 | AWS Architecture Center |

## Learning and Practical Activities

### 1. AWS Well-Architected Framework

Learn about the six pillars of AWS architecture design:

| Pillar | Description |
|---|---|
| Operational Excellence | Optimize operational processes and continuously improve the system. |
| Security | Protect data, accounts, and resources. |
| Reliability | Ensure system reliability and recovery capabilities. |
| Performance Efficiency | Utilize resources efficiently. |
| Cost Optimization | Optimize operational costs. |
| Sustainability | Reduce environmental impact through efficient resource utilization. |

### 2. Security Review

Review the security configurations practiced previously on AWS:

- Use MFA to enhance account security.
- Apply the principle of least privilege to IAM.
- Restrict SSH access on port 22 to My IP only.
- Place RDS instances in private subnets.
- Allow only authorized EC2 instances to connect to RDS through port 3306.
- Avoid storing access keys and passwords directly in source code.
- Learn about S3 Block Public Access and data encryption.

### 3. Cost Optimization

Explore cost optimization strategies for individual AWS services.

| Service | Optimization Strategy |
|---|---|
| EC2 | Select appropriate instance types and stop or terminate unused instances. |
| RDS | Select appropriate instance classes and delete unnecessary databases. |
| NAT Gateway | Delete after completing practical exercises and consider VPC Endpoints when appropriate. |
| S3 | Use appropriate storage classes and lifecycle rules. |
| CloudWatch | Configure log retention periods to reduce storage costs. |
| EBS | Review and delete unused volumes and snapshots. |

Further explore Savings Plans, Reserved Instances, and Spot Instances.

### 4. AWS Resource and Cost Review

Summarize the results of previous practical exercises:

- Check EC2 and RDS statuses using AWS CLI.
- Delete the NAT Gateway after completing practical exercises.
- Terminate unused EC2 instances.
- Delete unnecessary RDS databases.
- Review AWS Billing and the remaining AWS Credits balance.

Results recorded during the previous review:

| Information | Result |
|---|---|
| Estimated Bill | 0.00 USD |
| AWS Credits | Active |
| NAT Gateway | Deleted |
| Practice EC2 Instance | Terminated |

### 5. System Architecture Review

Reference E-commerce architecture based on previous practical exercises:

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

Supporting Services:
- Amazon S3: Object Storage
- Amazon CloudWatch: Monitoring
- Amazon SNS: Notification
- AWS IAM: Access Management
```

Explore ways to improve the architecture through:

- High Availability and Multi-AZ.
- Backup and Disaster Recovery.
- Encryption at Rest and Encryption in Transit.
- Recovery Time Objective (RTO).
- Recovery Point Objective (RPO).

### 6. Documentation

- Learn how to create architecture diagrams using Draw.io.
- Explore the structure of README files and deployment guides.
- Summarize the AWS services covered throughout the program.
- Explore risk assessment methods and appropriate architecture choices for the team project.

## Achievements

- Gained an understanding of the six pillars of the AWS Well-Architected Framework.
- Understood the principles of AWS account and resource security.
- Learned how to restrict access using IAM and Security Groups.
- Understood cost optimization strategies for EC2, RDS, S3, and NAT Gateway.
- Learned how to monitor AWS costs and review active resources.
- Consolidated the E-commerce architecture from previous practical exercises.
- Understood the importance of architecture documentation in project development.

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Concerns about unexpected AWS costs. | Review AWS Billing and Credits, and delete unused resources. |
| NAT Gateway may incur charges even when not in use. | Delete the NAT Gateway after completing practical exercises. |
| Limited knowledge of system security assessment. | Review IAM, MFA, Security Groups, and AWS Security Best Practices. |
| Limited experience in evaluating AWS architectures. | Refer to the six pillars of the AWS Well-Architected Framework. |

## References

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS Cost Management](https://docs.aws.amazon.com/cost-management/latest/userguide/billing-getting-started.html)
- [Cost and Usage Management](https://000064.awsfcaj.com/)
- [Security Compliance with AWS Security Hub](https://000018.awsfcaj.com/)
- [S3 Security Best Practices](https://000069.awsfcaj.com/)
- [Draw.io](https://app.diagrams.net/)
