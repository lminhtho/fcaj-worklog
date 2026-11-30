
---
title: "Week 9 Worklog"
date: 2026-11-05
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

# Monitoring, Logging, and Auditing

**Duration:** 05/11/2026 – 10/11/2026

## Week 9 Objectives

- Learn about Amazon CloudWatch and AWS CloudTrail.
- Practice monitoring Amazon EC2 and Amazon RDS.
- Learn about CloudWatch Alarms, Dashboards, and Amazon SNS.
- Practice using AWS CLI on PowerShell.
- Explore Docker and containerized application monitoring.
- Monitor AWS resource activities and manage operational costs.

## Tasks Completed During the Week

| Day | Task | Start Date | Completion Date | Reference |
|---|---|---|---|---|
| Thursday | Learn about Monitoring, Logging, Metrics, and Amazon CloudWatch. | 05/11/2026 | 05/11/2026 | AWS CloudWatch Documentation |
| Friday | Practice monitoring EC2 and RDS, and explore CloudWatch Dashboards. | 06/11/2026 | 06/11/2026 | Amazon CloudWatch |
| Saturday | Create an SNS Topic and learn about CloudWatch Alarms and email notifications. | 07/11/2026 | 07/11/2026 | Amazon SNS Documentation |
| Monday | Learn about AWS CloudTrail, Docker, Images, and Containers. | 09/11/2026 | 09/11/2026 | AWS CloudTrail and Docker |
| Tuesday | Practice using AWS CLI, review resources, and monitor AWS costs. | 10/11/2026 | 10/11/2026 | AWS CLI Documentation |

## Learning and Practical Activities

### 1. Resource Monitoring with Amazon CloudWatch

Practice monitoring the operational metrics of Amazon EC2 and Amazon RDS.

| Service | Metric | Function |
|---|---|---|
| EC2 | CPUUtilization | Monitors CPU utilization. |
| EC2 | NetworkIn | Monitors incoming network traffic. |
| EC2 | NetworkOut | Monitors outgoing network traffic. |
| EC2 | StatusCheckFailed | Monitors instance status check failures. |
| RDS | CPUUtilization | Monitors database CPU utilization. |
| RDS | DatabaseConnections | Monitors the number of database connections. |
| RDS | FreeStorageSpace | Monitors available storage space. |

### 2. Understanding CloudWatch Alarms and Amazon SNS

Practice creating an SNS Topic in preparation for sending alert notifications.

| Information | Configuration |
|---|---|
| SNS Topic Name | aws-learning-alerts |
| Region | us-east-1 |
| Planned Protocol | Email |
| Alarm Metric | CPUUtilization |
| Planned Alarm Threshold | CPU > 80% |
| Planned Evaluation Duration | 5 minutes |

Alert notification workflow:

```text
Amazon EC2 / Amazon RDS
          |
          v
Amazon CloudWatch Metrics
          |
          v
CloudWatch Alarm
          |
          v
Amazon SNS
          |
          v
Email Notification
```

### 3. Understanding CloudWatch Dashboards

Design a dashboard named ecommerce-monitoring to monitor:

- EC2 CPU Utilization.
- RDS Database Connections.
- RDS Free Storage Space.
- CloudWatch Alarm Status.

### 4. Understanding AWS CloudTrail

| Criteria | CloudWatch | CloudTrail |
|---|---|---|
| Purpose | Monitors system operations. | Tracks and audits API activities. |
| Data | Metrics, Logs, and Alarms. | API Events and Audit Records. |
| Use Cases | Detects errors and performance issues. | Identifies identities and actions performed on AWS. |

Learn about CloudTrail Event History, Management Events, and Data Events.

### 5. AWS CLI Practice

Install and configure AWS CLI on Windows PowerShell.

```powershell
aws --version
aws configure list
```

Check EC2 instance status:

```powershell
aws ec2 describe-instances --query "Reservations[*].Instances[*].[InstanceId,State.Name,PublicIpAddress]" --output table
```

Check RDS instance status:

```powershell
aws rds describe-db-instances --query "DBInstances[*].[DBInstanceIdentifier,DBInstanceStatus]" --output table
```

### 6. Understanding Docker and Containerization

- **Docker Image:** A template containing source code, runtime, and libraries required to run an application.
- **Container:** An application runtime environment created from a Docker Image.
- **Dockerfile:** A file that defines the process of building a Docker Image.
- **Docker Compose:** A tool for defining and managing multi-container applications.
- **Docker Hub:** A platform for storing and sharing Docker Images.
- **Multi-stage Build:** A technique used to optimize Docker Image size.

Explore the container deployment workflow on Amazon EC2:

```text
Dockerfile
    |
    v
Docker Build
    |
    v
Docker Image
    |
    v
Docker Hub
    |
    v
EC2 Container
    |
    v
Monitoring and Logging
```

Learn common container inspection commands:

```bash
docker ps
docker images
docker logs CONTAINER_NAME
docker stats
```

## Achievements

- Understood the differences between CloudWatch and CloudTrail.
- Successfully monitored EC2 and RDS metrics.
- Successfully created the SNS Topic aws-learning-alerts.
- Understood the configuration process for CloudWatch Alarms and Dashboards.
- Successfully installed and used AWS CLI on PowerShell.
- Successfully checked EC2 and RDS instance statuses using AWS CLI.
- Gained an understanding of fundamental Docker and Containerization concepts.
- Learned how to monitor AWS resource activities and manage operational costs.

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Limited familiarity with CloudWatch metrics. | Study the purpose of each metric and review metrics for EC2 and RDS. |
| Limited understanding of email alert notifications. | Explore the integration of CloudWatch Alarms with Amazon SNS. |
| AWS CLI encountered character encoding issues on PowerShell. | Adjust the encoding configuration and verify AWS CLI functionality. |
| Difficulty distinguishing between Docker Images and Containers. | Refer to Docker documentation and explore the container build and run processes. |
| Concerns about additional resource monitoring costs. | Review AWS Billing and delete unused resources. |

## References

- [Amazon CloudWatch Concepts](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html)
- [Amazon CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
- [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [AWS CLI Documentation](https://docs.aws.amazon.com/cli/latest/userguide/)
- [Deploy Application on Docker](https://000015.awsfcaj.com/)
- [Docker Compose](https://000015.awsfcaj.com/7-docker-compose/)
- [Docker Documentation](https://docs.docker.com/)
