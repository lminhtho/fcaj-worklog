
---
title: "Week 12 Worklog"
date: 2026-11-24
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

# Capstone: Student Market

**Duration:** 24/11/2026 – 29/11/2026

## Week 12 Objectives

- Consolidate AWS knowledge acquired throughout the FCAJ program.
- Explore the architecture and source code of the Student Market project.
- Set up the local development environment for both Backend and Frontend.
- Develop and test features of the team project.
- Learn about CloudFront, Route 53, and AWS Certificate Manager.
- Summarize the system architecture and finalize project documentation and Worklog.
- Review AWS cost management and optimization strategies.

## Tasks Completed During the Week

| Day | Task | Start Date | Completion Date | Reference |
|---|---|---|---|---|
| Tuesday | Clone the Backend and Frontend repositories, configure PostgreSQL, and run the project on localhost. | 24/11/2026 | 24/11/2026 | GitHub Project Repository |
| Wednesday | Explore the project structure, REST APIs, Serverless architecture, and data processing flow. | 25/11/2026 | 25/11/2026 | AWS Architecture Center |
| Thursday | Learn about CloudFront, Route 53, ACM, and image processing using S3 and Lambda. | 26/11/2026 | 26/11/2026 | AWS Documentation |
| Friday | Develop the shopping cart feature, test the user interface, and push source code updates to GitHub. | 27/11/2026 | 27/11/2026 | Student Market Repository |
| Sunday | Summarize the project architecture, review AWS knowledge, and finalize the Worklog. | 29/11/2026 | 29/11/2026 | AWS Well-Architected Framework |

## Learning and Practical Activities

### 1. Introduction to the Student Market Project

Student Market (Student Flea Market) is a platform that enables students to buy, sell, and exchange second-hand products such as textbooks, learning materials, electronic devices, and personal belongings.

Main features:

- User registration and authentication.
- Product listing and management.
- Product search and categorization.
- Shopping cart and transaction requests.
- Product exchange between students.
- Messaging between buyers and sellers.
- User reviews and reporting.

### 2. Technologies Used in the Project

| Component | Technology |
|---|---|
| Frontend | Next.js, TypeScript |
| Backend | ASP.NET Core (.NET 8) |
| Database | PostgreSQL |
| Frontend Hosting | Vercel |
| Database Hosting | Supabase |
| Cloud Infrastructure | Amazon Web Services |
| Infrastructure as Code | AWS SAM, CloudFormation |
| Version Control | Git, GitHub |
| Project Management | Jira |

### 3. Development Environment Setup

Clone the project repositories from GitHub:

```powershell
git clone https://github.com/AWS-Final-Project-Season-4/student-flea-market-be.git

git clone https://github.com/AWS-Final-Project-Season-4/student-flea-market-fe.git
```

Start the Backend:

```powershell
cd student-flea-market-be
dotnet restore
dotnet build
dotnet run --project .\StudentFleaMarket.API\StudentFleaMarket.API.csproj
```

Start the Frontend:

```powershell
cd student-flea-market-fe
npm.cmd install
npm.cmd run dev
```

Development environment results:

| Component | Address |
|---|---|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:5033 |
| PostgreSQL | localhost:5432 |

### 4. Project Feature Development

During the team project, the following tasks were carried out:

- Explored the Frontend and Backend source code structure.
- Developed the shopping cart feature.
- Added an Add to Cart button to product cards.
- Used Zustand for shopping cart state management.
- Explored transaction address input solutions and Google Maps integration.
- Tested the user interface and resolved development issues.
- Managed source code on a personal branch and pushed updates to GitHub.

### 5. AWS Architecture of Student Market

The project uses a Serverless architecture to reduce server management overhead and optimize operational costs.

| AWS Service | Role in the Project |
|---|---|
| AWS Lambda | Processes Backend API requests and product images. |
| Amazon API Gateway | Receives and forwards HTTP requests to Lambda. |
| Amazon S3 | Stores original and processed images. |
| Amazon CloudFront | Delivers images and forwards API requests. |
| AWS WAF | Protects the system against malicious requests. |
| AWS IAM | Manages access permissions for AWS resources. |
| AWS KMS | Supports encryption of data and sensitive information. |
| AWS Systems Manager Parameter Store | Manages connection strings, JWT keys, and secrets. |
| Amazon SQS | Stores failed image processing events. |
| Amazon SNS | Sends email alert notifications. |
| Amazon CloudWatch | Monitors metrics, logs, and alarms. |
| AWS CloudTrail | Tracks and audits API activities. |
| AWS SAM / CloudFormation | Manages and deploys infrastructure as code. |
| AWS Budgets / Cost Explorer | Monitors and manages AWS costs. |

Amazon ECS Fargate, ALB, CodeBuild, and ECR are optional services supporting real-time chat and application build processes.

### 6. System Architecture Diagram

```text
User (Browser)
      |
      +----> Vercel (Next.js Frontend)
      |
      v
Amazon CloudFront
      |
    AWS WAF
      |
      +---- /api/* ----> Amazon API Gateway
      |                         |
      |                         v
      |                  AWS Lambda (.NET 8)
      |                         |
      |                         v
      |                  Supabase PostgreSQL
      |
      +---- /processed/* ----> Amazon S3 (OAC)

Image Processing Pipeline:

User
  |
  v
Presigned URL
  |
  v
Amazon S3 (raw/)
  |
  v
Lambda ImageProcessor
  |
  +----> Amazon S3 (processed/)
  |
  +----> Amazon SQS (Failed Events)

Monitoring:
CloudWatch Alarm --> SNS --> Email
```

The primary AWS Region of the project is ap-southeast-1 (Singapore).

The Frontend is hosted on Vercel, while PostgreSQL is hosted on Supabase. The primary architecture does not use EC2, RDS, or NAT Gateway to reduce operational costs.

### 7. Understanding CloudFront, Route 53, and ACM

| Service | Function |
|---|---|
| Amazon CloudFront | A CDN that delivers content, reduces latency, and supports HTTPS. |
| Amazon Route 53 | A DNS service that supports domain management and traffic routing. |
| AWS Certificate Manager | Manages TLS/SSL certificates for HTTPS connections. |
| Origin Access Control | Allows CloudFront to access private S3 buckets based on granted permissions. |
| AWS WAF | Filters malicious requests and limits API request rates. |

CloudFront configuration in the Student Market architecture:

| Path Pattern | Origin | Function |
|---|---|---|
| /api/* | Amazon API Gateway | Forwards REST API requests. |
| /processed/* | Amazon S3 | Delivers processed images. |
| /hubs/* | Application Load Balancer | Supports real-time chat when enabled. |

Explored how Route 53 and ACM can be used to configure custom domains and HTTPS in the future.

### 8. Product Image Processing Pipeline

- The Backend generates a presigned URL for users to upload images.
- Original images are uploaded directly to Amazon S3 under the raw/ prefix.
- An S3 event triggers the Lambda ImageProcessor function.
- Lambda converts images into WebP format.
- Processed images are stored under the processed/ prefix.
- CloudFront delivers images to users through Origin Access Control (OAC).
- Failed processing events are sent to Amazon SQS for monitoring and reprocessing.

This workflow reduces the workload on the Backend API and optimizes image file sizes.

### 9. Security and Cost Optimization

- Apply the principle of least privilege to IAM roles.
- Avoid storing passwords and secrets directly in source code.
- Use SSM Parameter Store and KMS to protect sensitive information.
- Keep Amazon S3 buckets private.
- Use AWS WAF to protect APIs.
- Monitor errors through CloudWatch and SNS.
- Use AWS Budgets and Cost Explorer to monitor expenses.
- Enable real-time chat resources only when necessary.
- Review and clean up unused practice resources.

### 10. Summary of Knowledge Acquired Over 12 Weeks

| Topic | Knowledge and Skills Acquired |
|---|---|
| Cloud Fundamentals | Understanding Cloud Computing, Regions, Availability Zones, and AWS Global Infrastructure. |
| IAM and Security | Understanding IAM users, roles, policies, MFA, and the principle of least privilege. |
| Compute | Practiced launching EC2 instances, connecting through SSH, and deploying Nginx. |
| Storage | Learned about Amazon S3, storage classes, versioning, and lifecycle rules. |
| Networking | Practiced configuring VPCs, public/private subnets, route tables, and security groups. |
| Database | Practiced creating RDS MySQL databases and connecting to them from EC2. |
| Serverless | Learned about AWS Lambda, API Gateway, and DynamoDB. |
| Infrastructure as Code | Learned about AWS CloudFormation and AWS SAM. |
| Monitoring | Practiced monitoring CloudWatch metrics, creating an SNS topic, and using AWS CLI. |
| DevOps | Learned about Docker, GitHub Actions, and CI/CD pipelines. |
| Data Pipeline | Learned about AWS IoT Core, MQTT, and AWS Glue. |
| Cost Optimization | Reviewed AWS Billing, AWS Credits, and resource cleanup. |
| Capstone Project | Applied acquired knowledge to the Student Market project. |

## Achievements

- Successfully set up and ran the Student Market Backend and Frontend on localhost.
- Configured and connected PostgreSQL for project development.
- Contributed to the development of the shopping cart feature and pushed source code updates to GitHub.
- Gained an understanding of the Student Market Serverless architecture.
- Understood API request flows and product image processing on AWS.
- Understood the roles of CloudFront, Route 53, ACM, and AWS WAF.
- Consolidated the knowledge and skills acquired throughout the 12-week program.
- Finalized the Worklog content and prepared project summary documentation.

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| The Backend encountered PostgreSQL connection errors. | Checked the database service, connection string, and authentication credentials. |
| PowerShell prevented npm scripts from running. | Used npm.cmd to start the Frontend application. |
| Encountered errors during shopping cart feature development. | Reviewed TypeScript interfaces, component props, and state management. |
| Limited understanding of the project's Serverless architecture. | Analyzed the role of each AWS service and the system's data flow. |
| Concerns about unexpected AWS costs. | Reviewed AWS Billing, AWS Credits, and managed unused resources. |

## References

- [Student Market Backend](https://github.com/AWS-Final-Project-Season-4/student-flea-market-be)
- [Student Market Frontend](https://github.com/AWS-Final-Project-Season-4/student-flea-market-fe)
- [Content Delivery with Amazon CloudFront](https://000094.awsfcaj.com/)
- [Hybrid DNS Management with Amazon Route 53](https://000010.awsfcaj.com/)
- [Custom Domains and SSL for Serverless Applications](https://000082.awsfcaj.com/)
- [Cost and Usage Management](https://000064.awsfcaj.com/)
- [AWS SAM Developer Guide](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/)
- [Amazon S3 Presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [Amazon CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)

## Plans After the Program

- Continue improving the features of the Student Market project.
- Finalize the project Workshop, Proposal, and deployment documentation.
- Improve Backend and Frontend development skills.
- Further explore AWS Serverless, DevOps, and Cloud Security.
- Prepare for the AWS Certified Cloud Practitioner and AWS Certified Solutions Architect – Associate certifications.
