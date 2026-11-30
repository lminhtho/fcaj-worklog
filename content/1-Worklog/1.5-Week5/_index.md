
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

| Day | Task | Start Date | Completion Date | Reference |
|---|---|---|---|---|
| Saturday | Learn about IPv4 and CIDR, and practice creating a VPC. | 10/10/2026 | 10/10/2026 | Amazon VPC Documentation |
| Monday | Create public subnets, private subnets, an Internet Gateway, and Route Tables. | 12/10/2026 | 12/10/2026 | AWS VPC Documentation |
| Tuesday | Configure a NAT Gateway and explore Internet connectivity flows. | 13/10/2026 | 13/10/2026 | AWS NAT Gateway |
| Wednesday | Learn about and configure Security Groups, and distinguish them from Network ACLs. | 14/10/2026 | 14/10/2026 | AWS VPC Security |
| Thursday | Learn about VPC Endpoints, review network configurations, and clean up resources. | 15/10/2026 | 15/10/2026 | AWS VPC Endpoints |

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

## References

- [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [Route Tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [VPC Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [S3 Gateway Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
