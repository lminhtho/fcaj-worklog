
---
title: "Week 3 Worklog"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

#  Compute: EC2, EBS, and Systems Manager

**Duration:** 28/09/2026 – 02/10/2026

## Week 3 Objectives

- Learn about Amazon EC2 and different instance types.
- Understand the differences between EBS and Instance Store.
- Learn about Security Groups and EC2 security.
- Practice launching an EC2 instance.
- Connect to EC2 through SSH using PowerShell.
- Install and test the Nginx web server.
- Learn about EC2 lifecycle management and cost control.

## Tasks Completed During the Week

| Day | Task | Start Date | Completion Date | Reference |
|---|---|---|---|---|
| Monday | Learn about Amazon EC2, AMIs, and instance types. | 28/09/2026 | 28/09/2026 | Amazon EC2 Documentation |
| Tuesday | Learn about On-Demand Instances, Spot Instances, and Savings Plans. | 29/09/2026 | 29/09/2026 | AWS EC2 Pricing |
| Wednesday | Learn about EBS Volumes, Snapshots, and Instance Store. | 30/09/2026 | 30/09/2026 | Amazon EBS Documentation |
| Thursday | Practice launching EC2, configuring Key Pairs and Security Groups, and connecting through SSH. | 01/10/2026 | 01/10/2026 | AWS EC2 Getting Started |
| Friday | Install Nginx, test the web server, and learn about the EC2 instance lifecycle. | 02/10/2026 | 02/10/2026 | AWS Documentation |

## Learning and Practical Activities

### 1. Launching an Amazon EC2 Instance

Practice launching an EC2 instance with the following configuration:

| Information | Configuration |
|---|---|
| Instance Name | ecommerce-web-server |
| Region | US East (N. Virginia) |
| Region Code | us-east-1 |
| AMI | Ubuntu Server 24.04 LTS |
| Instance Type | t3.micro |
| Key Pair | aws-learning-key.pem |
| Web Server | Nginx |

### 2. Configuring Security Groups

Learn about and configure Inbound Rules for server connectivity and web server access.

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | My IP |
| HTTP | TCP | 80 | 0.0.0.0/0 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |

### 3. Connecting to EC2 Using PowerShell

Use SSH and a Key Pair to connect to the Ubuntu server.

```powershell
ssh -i "$HOME\Downloads\aws-learning-key.pem" ubuntu@<Public-IP>
```

### 4. Installing the Nginx Web Server

After successfully connecting to the EC2 instance, install Nginx.

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

Access the EC2 public IPv4 address through a web browser and verify the default **Welcome to nginx!** page.

### 5. Exploring Related Concepts

- Understand the differences between Amazon EBS and Instance Store.
- Learn about EBS Snapshots.
- Learn about Inbound Rules and Outbound Rules.
- Understand the differences between Stop, Start, Reboot, and Terminate operations for EC2 instances.
- Learn about AWS Systems Manager Session Manager.
- Explore resource cleanup strategies to minimize unnecessary costs.

## Achievements

- Gained an understanding of how Amazon EC2 operates.
- Successfully launched an EC2 instance using Ubuntu Server.
- Successfully connected to EC2 through SSH.
- Configured a Security Group to enable server access.
- Successfully installed and started Nginx.
- Successfully accessed the web server through its public IPv4 address.
- Understood the differences between EBS and Instance Store.
- Learned how to manage the EC2 instance lifecycle.

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Limited familiarity with EC2 instance configuration. | Learn about each component, including AMI, Instance Type, Key Pair, and Security Group. |
| Encountered difficulties establishing an SSH connection. | Verify the Key Pair path, PEM file permissions, and Inbound Rule for port 22. |
| Limited understanding of how to access the web server from the Internet. | Verify the public IPv4 address, Nginx service status, and Inbound Rule for port 80. |
| Concerns about additional EC2 costs. | Review AWS Billing and clean up unused resources. |

## References

- [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [Amazon EC2 Getting Started](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
- [Amazon EBS](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)
- [Amazon EC2 Pricing](https://aws.amazon.com/ec2/pricing/)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Nginx Documentation](https://nginx.org/en/docs/)
