
---
title: "Week 5 Worklog"
date: 2026-10-10
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Networking: VPC, Subnets, Routing, and Endpoints

**Duration:** 10/10/2026 – 15/10/2026

## Week 5 Objectives

- Learn about Amazon VPC and IPv4/CIDR.
- Practice creating a VPC, public subnets, and private subnets.
- Understand how Route Tables, Internet Gateways, and NAT Gateways operate.
- Understand the differences between Security Groups and Network ACLs.
- Learn about VPC Endpoints and network cost optimization.

## Tasks Completed During the Week

| Day | Task | Start Date | Completion Date | Reference Materials |
|---|---|---|---|---|
| Monday | Learn about IPv4 and CIDR, and practice creating a VPC. | 12/10/2026 | 12/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| Tuesday | Create Public Subnets, Private Subnets, an Internet Gateway, and Route Tables. | 13/10/2026 | 13/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/), [Networking on AWS Workshop](https://000092.awsfcaj.com/) |
| Wednesday | Configure a NAT Gateway and understand Internet connectivity flows. | 14/10/2026 | 14/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| Thursday | Learn about and configure Security Groups, and distinguish them from Network ACLs. | 15/10/2026 | 15/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/), [Networking on AWS Workshop](https://000092.awsfcaj.com/) |
| Friday | Learn about VPC Endpoints, verify network configurations, and clean up resources. | 16/10/2026 | 16/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/), [VPC Endpoints](https://000111.awsfcaj.com/) |

## Learning and Practical Activities

### 1. Creating an Amazon VPC

Practice creating a VPC for the E-commerce system with the following configuration:

| Information | Configuration |
|---|---|
| VPC Name | ecommerce-vpc |
| Region | US East (N. Virginia) |
| Region Code | us-east-1 |
| IPv4 CIDR | 10.0.0.0/16 |
| Availability Zones | us-east-1a, us-east-1b |
| Internet Gateway | ecommerce-igw |

### 2. Creating Public and Private Subnets

| Subnet Name | IPv4 CIDR | Availability Zone |
|---|---|---|
| public-subnet-1a | 10.0.1.0/24 | us-east-1a |
| public-subnet-1b | 10.0.2.0/24 | us-east-1b |
| private-subnet-1a | 10.0.3.0/24 | us-east-1a |
| private-subnet-1b | 10.0.4.0/24 | us-east-1b |

Public subnets are used to deploy web servers, while private subnets are prepared for database deployment.

### 3. Configuring Internet Gateway and Route Tables

- Create an Internet Gateway named ecommerce-igw.
- Attach the Internet Gateway to ecommerce-vpc.
- Configure the public Route Table with a 0.0.0.0/0 route pointing to the Internet Gateway.
- Associate the public Route Table with the public subnets.
- Configure the private Route Table for the private subnets.

### 4. Understanding and Practicing NAT Gateway

- Create a NAT Gateway in public-subnet-1a.
- Learn how private subnets access the Internet through a NAT Gateway.
- Explore NAT Gateway pricing and associated costs.
- Delete the NAT Gateway after completing practical exercises to avoid unnecessary charges.

### 5. Understanding Security Groups and Network ACLs

| Criteria | Security Group | Network ACL |
|---|---|---|
| Scope | Network Interface | Subnet |
| Mechanism | Stateful | Stateless |
| Rules | Allow | Allow and Deny |
| Return Traffic | Automatically allowed | Requires appropriate rules |

Practice configuring a Security Group for the web server, restricting SSH access to a personal IP address and allowing HTTP access.

### 6. Understanding VPC Endpoints

- Learn about S3 Gateway Endpoints.
- Learn about Interface Endpoints.
- Understand how to access AWS services without traversing the public Internet.
- Explore how VPC Endpoints can reduce dependency on NAT Gateways.

## Achievements

- Successfully created the ecommerce-vpc VPC.
- Successfully created public and private subnets across two Availability Zones.
- Successfully configured the Internet Gateway and Route Tables.
- Practiced creating and managing a NAT Gateway.
- Understood the differences between Security Groups and Network ACLs.
- Learned how to allocate and manage IP addresses within a VPC.
- Understood how to control network resource costs.
- Prepared the network infrastructure for Amazon RDS deployment.

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Limited familiarity with CIDR address allocation. | Study IPv4 addressing and create an address allocation table for each subnet. |
| The EC2 instance in the public subnet did not have a public IPv4 address. | Enable Auto-assign Public IPv4 for the appropriate subnet. |
| Encountered difficulties establishing an SSH connection to EC2. | Verify the Route Table, public IPv4 address, and Security Group. |
| NAT Gateway may incur additional costs. | Delete the NAT Gateway after completing practical exercises. |

