
---
title: "Week 7 Worklog"
date: 2026-10-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

# Serverless: Lambda, API Gateway, and Event-Driven Architecture

**Duration:** 23/10/2026 – 28/10/2026

## Week 7 Objectives

- Learn about Serverless and Event-Driven Architecture.
- Become familiar with AWS Lambda and Amazon API Gateway.
- Learn how to build REST APIs for the E-commerce system.
- Explore the integration of Lambda with DynamoDB.
- Understand how to use IAM Roles to grant permissions to Lambda.
- Learn how to test APIs using Postman.

## Tasks Completed During the Week

| Day | Task | Start Date | Completion Date | Reference |
|---|---|---|---|---|
| Friday | Learn about Serverless Architecture and AWS Lambda. | 23/10/2026 | 23/10/2026 | AWS Lambda Documentation |
| Saturday | Practice creating a Lambda function and learn about Handler, Memory, and Timeout configurations. | 24/10/2026 | 24/10/2026 | AWS Lambda Getting Started |
| Monday | Learn about API Gateway, HTTP APIs, Routes, and Integrations. | 26/10/2026 | 26/10/2026 | Amazon API Gateway |
| Tuesday | Learn about IAM Execution Roles and building product management APIs with DynamoDB. | 27/10/2026 | 27/10/2026 | AWS Lambda and DynamoDB |
| Wednesday | Learn about API testing using Postman, CloudWatch Logs, and error handling. | 28/10/2026 | 28/10/2026 | AWS Documentation |

## Learning and Practical Activities

### 1. Understanding Serverless Architecture

Serverless enables developers to build and deploy applications without directly managing servers.

Reference architecture for the E-commerce system:

```text
Client / Postman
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

Amazon CloudWatch is used to monitor Lambda logs and operational activities.

### 2. Creating an AWS Lambda Function

Reference Lambda function configuration:

| Information | Configuration |
|---|---|
| Function Name | ecommerce-product-api |
| Region | us-east-1 |
| Runtime | Python 3.12 |
| Memory | 128 MB |
| Timeout | 10 seconds |
| Execution Role | IAM Role for Lambda |

Basic Lambda function:

```python
import json

def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "body": json.dumps({
            "message": "Welcome to E-commerce API"
        })
    }
```

### 3. Understanding API Gateway and REST APIs

Design product management APIs for the E-commerce system.

| Method | Endpoint | Function |
|---|---|---|
| GET | /products | Retrieve the product list |
| GET | /products/{id} | Retrieve product details |
| POST | /products | Create a new product |
| PUT | /products/{id} | Update a product |
| DELETE | /products/{id} | Delete a product |

Explore how to integrate API Gateway with Lambda and use Postman to test HTTP requests.

### 4. Understanding Lambda Integration with DynamoDB

- Learn how to store product information in DynamoDB.
- Use Product ID as the partition key.
- Explore PutItem, GetItem, UpdateItem, and DeleteItem operations.
- Use an IAM Execution Role to grant DynamoDB access permissions.
- Apply the principle of least privilege instead of storing access keys directly in source code.

### 5. Understanding Monitoring and Error Handling

- Monitor Lambda logs using Amazon CloudWatch.
- Understand the differences between HTTP status codes 2xx, 4xx, and 5xx.
- Learn about CORS, Cold Starts, Retries, and Idempotency.
- Distinguish between Synchronous and Asynchronous Invocation.
- Explore Serverless cost management strategies.

## Achievements

- Gained an understanding of how Serverless Architecture operates.
- Understood the process of creating and configuring Lambda functions.
- Understood how to integrate API Gateway with Lambda.
- Designed basic REST APIs for the E-commerce system.
- Understood how to use IAM Roles to grant DynamoDB access permissions.
- Learned the API testing process using Postman.
- Understood how to monitor Lambda functions through CloudWatch Logs.

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Limited familiarity with Serverless Architecture. | Explore the processing flow between API Gateway, Lambda, and DynamoDB. |
| Limited understanding of Lambda access permissions. | Learn about IAM Execution Roles and the principle of least privilege. |
| Limited experience in REST API design. | Review HTTP methods such as GET, POST, PUT, and DELETE. |
| Limited understanding of Lambda error troubleshooting. | Learn about CloudWatch Logs and HTTP status codes. |

## References

- [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Lambda Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
- [Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html)
- [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html)
- [Postman](https://www.postman.com/)
