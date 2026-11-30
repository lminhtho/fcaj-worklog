
---
title: "Week 8 Worklog"
date: 2026-10-29
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

# Week 8 — Infrastructure as Code: CloudFormation and AWS SAM

**Duration:** 29/10/2026 – 04/11/2026

## Week 8 Objectives

- Learn about Infrastructure as Code (IaC).
- Become familiar with AWS CloudFormation and AWS SAM.
- Understand the structure and management of YAML templates.
- Learn how to deploy Serverless applications using AWS SAM.
- Explore React Frontend development and Backend API integration.
- Learn how to deploy static websites on Amazon S3.

## Tasks Completed During the Week

| Day | Task | Start Date | Completion Date | Reference |
|---|---|---|---|---|
| Thursday | Learn about Infrastructure as Code and AWS CloudFormation. | 29/10/2026 | 29/10/2026 | AWS CloudFormation |
| Friday | Explore YAML template structure, Resources, Parameters, and Outputs. | 30/10/2026 | 30/10/2026 | CloudFormation Documentation |
| Monday | Learn about Stacks, Change Sets, Rollback, and AWS SAM. | 02/11/2026 | 02/11/2026 | AWS SAM Documentation |
| Tuesday | Learn about React, Vite, Axios, and Frontend integration with Backend APIs. | 03/11/2026 | 03/11/2026 | Frontend Development for Serverless APIs |
| Wednesday | Explore CORS, S3 Static Hosting, resource management, and cleanup. | 04/11/2026 | 04/11/2026 | Amazon S3 Documentation |

## Learning and Practical Activities

### 1. Understanding Infrastructure as Code

Infrastructure as Code enables AWS infrastructure management and deployment through source code instead of manual configuration in the AWS Console.

- Explore the structure of CloudFormation templates.
- Learn about Resources, Parameters, Outputs, and Conditions.
- Understand how to create, update, and delete CloudFormation stacks.
- Learn about Change Sets, Rollback, and Drift Detection.

### 2. Understanding AWS SAM

AWS SAM supports the development and deployment of Serverless applications on AWS.

Example template for deploying a Lambda function and API Gateway:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  ProductFunction:
    Type: AWS::Serverless::Function
    Properties:
      Runtime: python3.12
      Handler: app.lambda_handler
      CodeUri: src/
      MemorySize: 128
      Timeout: 10
      Events:
        ProductApi:
          Type: HttpApi
          Properties:
            Path: /products
            Method: GET
```

AWS SAM commands explored:

```powershell
sam --version
sam validate
sam build
sam deploy --guided
sam delete
```

### 3. Understanding Frontend Integration

Explore technologies used to develop the user interface for the E-commerce system:

| Technology | Function |
|---|---|
| React | Builds user interfaces. |
| Vite | Initializes and builds Frontend projects. |
| Axios | Sends HTTP requests to Backend APIs. |
| React Router | Handles navigation between pages. |
| CORS | Controls cross-origin access. |
| Amazon S3 | Stores and hosts static websites. |

Reference commands for initializing a React project:

```powershell
npm create vite@latest ecommerce-frontend -- --template react
cd ecommerce-frontend
npm install
npm install axios react-router-dom
npm run dev
```

### 4. Reference System Architecture

```text
User (Browser)
      |
      v
React Frontend (Amazon S3)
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

CloudFormation and AWS SAM support resource management within the Serverless architecture.

### 5. Understanding Deployment and Resource Management

- Learn how to build a React Frontend using npm run build.
- Explore how to deploy static websites on Amazon S3.
- Learn how to configure CORS when accessing Backend APIs.
- Learn about DeletionPolicy, Retain, and Snapshot.
- Review resources and costs after deployment.

## Achievements

- Gained an understanding of the benefits of Infrastructure as Code.
- Understood the basic structure of CloudFormation templates.
- Understood the CloudFormation stack lifecycle management process.
- Became familiar with AWS SAM and its basic commands.
- Understood how to deploy Lambda and API Gateway using templates.
- Learned the roles of React, Vite, and Axios.
- Understood the communication flow between Frontend and Backend APIs.
- Gained an understanding of the static website deployment process on Amazon S3.

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Limited familiarity with YAML syntax. | Refer to sample templates in AWS documentation. |
| Difficulty distinguishing between CloudFormation and AWS SAM. | Explore the purpose and scope of each tool. |
| Limited understanding of Frontend and Backend API integration. | Learn about Axios, HTTP requests, and REST APIs. |
| Limited understanding of the CORS mechanism. | Review CORS configuration in API Gateway. |
| Concerns about resources remaining after stack deletion. | Learn about DeletionPolicy and review the AWS Console after resource cleanup. |

## References

- [AWS CloudFormation Getting Started](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/GettingStarted.html)
- [CloudFormation Template Anatomy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html)
- [AWS SAM Getting Started](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-getting-started.html)
- [Frontend Development for Serverless APIs](https://000079.awsfcaj.com/)
- [Frontend Integration with API Gateway](https://000135.awsfcaj.com/)
- [Static Website Hosting with Amazon S3](https://000057.awsfcaj.com/)
- [React Documentation](https://react.dev/)
- [Vite Documentation](https://vite.dev/)
