
---
title: "Week 10 Worklog"
date: 2026-11-11
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

# AWS IoT Core, MQTT, and Data Pipeline

**Duration:** 11/11/2026 – 17/11/2026

## Week 10 Objectives

- Learn about AWS IoT Core and the MQTT protocol.
- Understand how data is collected and processed from IoT devices.
- Explore the integration of IoT Core with S3, Lambda, and DynamoDB.
- Become familiar with AWS Glue and Data Pipelines.
- Learn about CI/CD and GitHub Actions.
- Understand automated application build and deployment processes.

## Tasks Completed During the Week

| Day | Task | Start Date | Completion Date | Reference |
|---|---|---|---|---|
| Wednesday | Learn about AWS IoT Core, MQTT, Publish/Subscribe, Topics, and QoS. | 11/11/2026 | 11/11/2026 | AWS IoT Core |
| Thursday | Learn about IoT Things, Certificates, IoT Policies, and device security. | 12/11/2026 | 12/11/2026 | AWS IoT Documentation |
| Friday | Explore IoT Rules and integration with Lambda, S3, DynamoDB, and AWS Glue. | 13/11/2026 | 13/11/2026 | AWS IoT Rules and AWS Glue |
| Monday | Learn about CI/CD, GitHub Actions, Workflows, Jobs, Steps, and Runners. | 16/11/2026 | 16/11/2026 | GitHub Actions |
| Tuesday | Explore automated Docker image builds, application deployment, and GitHub Secrets. Review knowledge and complete the Worklog. | 17/11/2026 | 17/11/2026 | AWS CodePipeline |

## Learning and Practical Activities

### 1. Understanding AWS IoT Core and MQTT

AWS IoT Core enables IoT devices to connect to AWS for data collection, transmission, and processing.

| Concept | Function |
|---|---|
| MQTT | A lightweight messaging protocol designed for IoT devices. |
| Broker | An intermediary that receives and distributes messages. |
| Publish | Sends data to a specific topic. |
| Subscribe | Registers to receive data from a topic. |
| QoS | Defines the level of message delivery assurance. |
| IoT Thing | Represents a device in AWS IoT Core. |
| IoT Policy | Controls connection and messaging permissions. |
| X.509 Certificate | Authenticates device identity. |

### 2. IoT Data Model Design

Explore a reference model for collecting data from a weather station.

MQTT Topic:

```text
weather/station-01/telemetry
```

JSON Payload:

```json
{
  "station_id": "station-01",
  "timestamp": "2026-11-12T07:00:00Z",
  "temperature_c": 29.4,
  "humidity_percent": 74
}
```

Reference data processing architecture:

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

### 3. Understanding AWS Glue and Data Pipelines

- Use Amazon S3 to store raw data.
- Learn how AWS Glue Crawlers identify data structures.
- Explore AWS Glue Data Catalog for metadata management.
- Become familiar with the ETL (Extract, Transform, Load) process.
- Learn how to handle duplicate data and optimize storage.

### 4. Understanding CI/CD and GitHub Actions

| Concept | Function |
|---|---|
| CI | Automates source code builds and testing. |
| CD | Automates application delivery or deployment. |
| GitHub Actions | A CI/CD automation tool integrated into GitHub. |
| Workflow | An automated process defined in YAML. |
| Job | A collection of execution steps. |
| Step | An individual action or command within a job. |
| Runner | An environment that executes jobs. |
| GitHub Secrets | Securely stores encrypted sensitive information. |
| AWS CodePipeline | An AWS service that automates application release processes. |

Reference CI/CD pipeline for the E-commerce system:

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

### 5. Understanding GitHub Actions Workflow Structure

Reference configuration file:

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

Explore how to extend the workflow to build Docker images, push them to Docker Hub, and deploy applications to Amazon EC2.

Docker Hub credentials and SSH private keys should be managed using GitHub Secrets instead of being stored directly in the source code.

## Achievements

- Gained an understanding of how AWS IoT Core and MQTT operate.
- Designed a topic structure and JSON payload for IoT devices.
- Understood the data processing flow from IoT Core to S3, Lambda, and DynamoDB.
- Understood the role of AWS Glue in Data Pipelines.
- Learned the fundamental concepts of CI/CD and GitHub Actions.
- Understood the structure of YAML workflow files.
- Gained an understanding of automated Docker container builds and deployment processes.
- Learned how to protect sensitive information within CI/CD pipelines.

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Limited familiarity with the MQTT protocol. | Study the Publish/Subscribe model and topic organization. |
| Difficulty distinguishing between IoT Policies and IAM Policies. | Refer to AWS documentation on device authentication and access permissions. |
| Limited understanding of IoT data processing. | Explore the integration of IoT Rules with S3 and Lambda. |
| Limited familiarity with GitHub Actions workflows. | Review YAML structures and sample workflows. |
| Concerns about exposing credentials in CI/CD pipelines. | Learn about GitHub Secrets and the principle of least privilege. |

## References

- [AWS IoT Core Overview](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html)
- [AWS IoT Core Getting Started](https://docs.aws.amazon.com/iot/latest/developerguide/iot-gs.html)
- [AWS IoT Rules](https://docs.aws.amazon.com/iot/latest/developerguide/iot-rules.html)
- [AWS Glue Overview](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Deploying CI/CD with ECS Container](https://000017.awsfcaj.com/)
- [CI/CD with GitHub Actions](https://000017.awsfcaj.com/4-cicd-github/)
- [Deploy Applications to EC2 with AWS CodePipeline](https://000023.awsfcaj.com/)
