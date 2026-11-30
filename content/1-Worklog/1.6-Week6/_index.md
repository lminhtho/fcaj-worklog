
---
title: "Week 6 Worklog"
date: 2026-10-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

# Databases: Amazon RDS and DynamoDB

**Duration:** 16/10/2026 – 22/10/2026

## Week 6 Objectives

- Understand the differences between relational and NoSQL databases.
- Learn about Amazon RDS and Amazon DynamoDB.
- Practice creating an Amazon RDS MySQL instance in a private subnet.
- Configure DB Subnet Groups and Security Groups.
- Connect EC2 to RDS and execute basic SQL statements.
- Learn about Multi-AZ, Read Replicas, and cost management.

## Tasks Completed During the Week

| Day | Task | Start Date | Completion Date | Reference Materials |
|---|---|---|---|---|
| Monday | Learn about relational databases, NoSQL, schemas, and transactions. | 19/10/2026 | 19/10/2026 | [Amazon RDS](https://000005.awsfcaj.com/), [Amazon DynamoDB](https://000060.awsfcaj.com/) |
| Tuesday | Create a DB Subnet Group, Security Group, and Amazon RDS MySQL instance. | 20/10/2026 | 20/10/2026 | [Amazon RDS](https://000005.awsfcaj.com/), [Amazon VPC](https://000003.awsfcaj.com/) |
| Wednesday | Connect an EC2 instance to RDS, create a database, and execute SQL statements. | 21/10/2026 | 21/10/2026 | [Amazon RDS](https://000005.awsfcaj.com/), [Amazon EC2](https://000004.awsfcaj.com/) |
| Thursday | Learn about DynamoDB, Partition Keys, Sort Keys, Query, and Scan operations. | 22/10/2026 | 22/10/2026 | [Amazon DynamoDB](https://000060.awsfcaj.com/) |
| Friday | Learn about Multi-AZ deployments, Read Replicas, backups, and database cost management. | 23/10/2026 | 23/10/2026 | [Amazon RDS](https://000005.awsfcaj.com/), [AWS Backup](https://000013.awsfcaj.com/), [Cost and Usage Management](https://000064.awsfcaj.com/) |

## Learning and Practical Activities

### 1. Understanding Amazon RDS and DynamoDB

| Criteria | Amazon RDS | Amazon DynamoDB |
|---|---|---|
| Database Type | Relational Database | NoSQL Database |
| Data Structure | Table, Row, Column | Table, Item, Attribute |
| Query Methods | SQL | Query, Scan |
| Use Cases | Systems with relational data | Systems requiring fast data access and flexible scalability |

### 2. Creating an Amazon RDS MySQL Instance

Practice creating a database for the E-commerce system with the following configuration:

| Information | Configuration |
|---|---|
| DB Instance Identifier | ecommerce-db |
| Region | US East (N. Virginia) |
| Database Engine | MySQL Community |
| Engine Version | MySQL 8.4.11 |
| Instance Class | db.t4g.micro |
| Storage | 20 GiB gp2 |
| VPC | ecommerce-vpc |
| DB Subnet Group | rds-subnet-group |
| Security Group | db-server-sg |
| Public Access | No |
| Multi-AZ | No |
| Port | 3306 |

### 3. Database Security Configuration

- Create a DB Subnet Group using private subnets across two Availability Zones.
- Configure the db-server-sg Security Group.
- Allow MySQL connections through port 3306 from the ec2-rds-client-sg Security Group.
- Prevent direct database access from the Internet.

### 4. Connecting EC2 to Amazon RDS

Use PowerShell to establish an SSH connection to the ecommerce-ec2-client EC2 instance, then install the MySQL Client.

```bash
sudo apt update
sudo apt install mysql-client -y
```

Connect to RDS using its endpoint:

```bash
mysql -h <RDS-ENDPOINT> -P 3306 -u admin -p
```

Verify the database connection:

```sql
SHOW DATABASES;
SELECT VERSION();
```

### 5. Creating a Database and Sample Data

Create the ecommerce database and the products table to store product information.

```sql
CREATE DATABASE ecommerce;
USE ecommerce;

CREATE TABLE products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255),
    price DECIMAL(10,2),
    description TEXT,
    image_url VARCHAR(500),
    stock INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO products (name, price, stock)
VALUES
    ('Ipad', 30000000, 10),
    ('Iphone', 47000000, 25),
    ('Airpod', 5000000, 50);

SELECT * FROM products;
```

Sample product data:

| Product | Price (VND) | Quantity |
|---|---:|---:|
| Ipad | 30,000,000 | 10 |
| Iphone | 47,000,000 | 25 |
| Airpod | 5,000,000 | 50 |

### 6. Exploring Related Concepts

- Understand the differences between Multi-AZ and Read Replicas.
- Learn about database backups and snapshots.
- Explore DynamoDB Partition Keys and Sort Keys.
- Understand the differences between Query and Scan.
- Learn about On-demand and Provisioned Capacity.
- Explore database cost management strategies.

## Achievements

- Successfully created an Amazon RDS MySQL instance.
- Successfully configured the DB Subnet Group and Security Group.
- Deployed the database in a private subnet.
- Successfully connected from EC2 to RDS.
- Successfully created the ecommerce database and products table.
- Successfully inserted and queried sample product data.
- Understood the differences between Amazon RDS and DynamoDB.
- Gained an understanding of database security and cost management.

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| The DB Subnet Group did not meet the Availability Zone requirements. | Add a private subnet in another Availability Zone. |
| Encountered difficulties connecting EC2 to RDS. | Verify the endpoint, Security Group, and port 3306. |
| MySQL Client was not installed on the EC2 instance. | Install MySQL Client on Ubuntu. |
| Concerns about additional database costs. | Monitor AWS Billing and clean up unused resources. |

