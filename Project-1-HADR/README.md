# Project 1: High Availability Moodle LMS on AWS

A cloud-based Learning Management System (LMS) built using Moodle and deployed on Amazon Web Services (AWS), with a focus on high availability, scalability, security, and cloud infrastructure management.

## 🌐 Live Application

**Website:** https://www.amitmoodle.shop

## 📌 Project Overview

This project demonstrates the design and deployment of a Moodle Learning Management System on AWS.

The application uses an Application Load Balancer and EC2 Auto Scaling across two Availability Zones to improve application availability. Shared file storage, managed database services, caching, secure credential management, and content delivery are integrated into the architecture.

## 🎯 Project Objectives

- Deploy a Moodle LMS application on AWS.
- Implement application-tier high availability across two Availability Zones.
- Configure load balancing and automatic scaling.
- Implement shared storage for Moodle application data.
- Configure a managed MySQL database.
- Improve application performance using caching and CloudFront.
- Secure database credentials using AWS Secrets Manager.
- Implement a basic CI/CD source and build pipeline.

## 🏗️ AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Network isolation |
| Amazon EC2 | Moodle application servers |
| EC2 Auto Scaling | Application instance scaling |
| Application Load Balancer | Distribute incoming traffic |
| Amazon RDS for MySQL | Moodle database |
| Amazon EFS | Shared Moodle file storage |
| Amazon ElastiCache (Valkey) | Application caching |
| AWS Secrets Manager | Secure database credentials |
| Amazon CloudFront | Content delivery |
| Amazon Route 53 | DNS management |
| AWS Certificate Manager | SSL/TLS certificates |
| AWS CodeCommit | Source code repository |
| AWS CodeBuild | Build automation |
| AWS CodePipeline | CI/CD workflow |

## 🏛️ Architecture Highlights

- AWS Mumbai Region (ap-south-1).
- Custom VPC with public and private subnets.
- Application servers distributed across two Availability Zones.
- Internet-facing Application Load Balancer.
- EC2 Auto Scaling Group with a desired capacity of two instances.
- Shared Moodle data using Amazon EFS.
- MySQL database hosted on Amazon RDS.
- Valkey caching using Amazon ElastiCache.
- HTTPS access using SSL/TLS certificates.
- CloudFront distribution connected to the application through the load balancer.

## 🔐 Security Implementation

- Private subnets for application servers.
- Security groups controlling communication between application, load balancer, and database tiers.
- IAM role-based access to AWS Secrets Manager.
- Encrypted EFS and RDS storage.
- Encrypted ElastiCache connections.
- HTTPS for public application access.

## ⚙️ CI/CD Implementation

AWS CodePipeline integrates:

1. AWS CodeCommit – Source stage.
2. AWS CodeBuild – Build stage.

The source and build stages have been executed successfully. Automated deployment to the application servers is not yet implemented.

## 🛡️ High Availability and Disaster Recovery

The application tier uses an Application Load Balancer and EC2 Auto Scaling across two Availability Zones.

Shared EFS storage supports access to Moodle data from multiple application instances.

**Current DR limitations:**
- RDS is configured as Single-AZ.
- EFS automatic backups and replication are not configured.
- Cross-region disaster recovery is not implemented.

Multi-AZ database deployment, automated recovery, and cross-region backup strategies are potential future enhancements.

## 📂 Repository Structure

```text
Project-1-HADR/
│
├── README.md
├── architecture/
├── documentation/
├── screenshots/
└── scripts/
```

## 🚀 Skills Demonstrated

- AWS Cloud Infrastructure
- VPC and Networking
- EC2 and Auto Scaling
- Application Load Balancing
- RDS and EFS
- ElastiCache
- IAM and Secrets Manager
- CloudFront and Route 53
- SSL/TLS Configuration
- CI/CD Fundamentals
- Linux Server Administration
- Moodle Deployment and Configuration

## 👨‍💻 Author

**Amit Pujari**

GitHub: https://github.com/Amit-Pujari

Project Portfolio: https://github.com/Amit-Pujari/AWS
