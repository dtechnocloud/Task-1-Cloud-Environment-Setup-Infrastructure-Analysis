# Task-1-Cloud-Environment-Setup-Infrastructure-Analysis
Cloud account onboarding, IAM configuration, AWS CLI setup, and infrastructure analysis for Week 1 Cloud Computing Internship.

## Overview

This project documents the completion of Task 1 of the Cloud Computing Internship Program. The task focused on cloud account onboarding, IAM configuration, AWS CLI setup, and infrastructure analysis.

## Objectives

- Configure and secure cloud account access.
- Enable Multi-Factor Authentication (MFA).
- Create and manage IAM users.
- Install and configure AWS CLI.
- Analyze cloud infrastructure architecture.
- Document networking and service dependencies.

## Activities Performed

### 1. Cloud Account Onboarding
- Created and verified cloud accounts.
- Configured security settings.
- Enabled Multi-Factor Authentication (MFA).
- Verified account access.

### 2. IAM User Setup
- Reviewed AWS IAM services.
- Created IAM users with console access.
- Configured security credentials.
- Successfully logged in using IAM user credentials.

### 3. AWS CLI Configuration
- Installed AWS CLI.
- Generated Access Key and Secret Access Key.
- Configured AWS CLI using IAM credentials.
- Verified authentication and connectivity.

### 4. Infrastructure Mapping
- Explored AWS networking components.
- Identified VPC, Public Subnet, and Private Subnet architecture.
- Analyzed EC2, Internet Gateway, NAT Gateway, and service dependencies.
- Created an architecture diagram for reference.

## Architecture Overview

The infrastructure consists of a Virtual Private Cloud (VPC) containing a public subnet and a private subnet. A Web Server EC2 instance is deployed in the public subnet and connected to the internet through an Internet Gateway and Elastic IP. A Database Server EC2 instance is placed in the private subnet and communicates securely with the web server through internal networking. A NAT Gateway provides outbound internet access to private resources without exposing them directly to the internet.

## Technologies Used

- AWS IAM
- AWS CLI
- Amazon EC2
- Amazon VPC
- Internet Gateway
- NAT Gateway
- Multi-Factor Authentication (MFA)
- Draw.io

## Outcome

- Successfully completed cloud onboarding activities.
- Configured secure IAM access management.
- Established AWS CLI connectivity.
- Analyzed cloud infrastructure components and dependencies.
- Created architecture documentation for future reference.

## Repository Structure

```text
Task-1/
│
├── Screenshots/
├── Architecture-Diagram/
├── Documentation/
└── README.md
```
