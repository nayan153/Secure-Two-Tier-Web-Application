# Setup Guide

## Secure Two-Tier Web Application on AWS

---

## Project Overview

This project demonstrates how to deploy a secure two-tier web application on Amazon Web Services (AWS). The application consists of:

* **Web Tier:** Ubuntu EC2 instance running Apache and PHP in a public subnet.
* **Database Tier:** Ubuntu EC2 instance running MySQL in a private subnet.

The objective is to create a secure and well-structured AWS environment by following networking and security best practices.

---

# Architecture Overview

```
Internet
    │
Internet Gateway
    │
Public Route Table
    │
Public Subnet
    │
Web Server (Apache + PHP)
    │
Private Route Table
    │
Private Subnet
    │
Database Server (MySQL)
```

---

# AWS Region

* **Region:** ap-south-1 (Mumbai)

---

# Planned Network Configuration

| Resource       | Configuration |
| -------------- | ------------- |
| VPC            | 10.0.0.0/16   |
| Public Subnet  | 10.0.1.0/24   |
| Private Subnet | 10.0.2.0/24   |

---

# Resource Naming Convention

| Resource                | Name              |
| ----------------------- | ----------------- |
| VPC                     | secure-webapp-vpc |
| Public Subnet           | public-subnet     |
| Private Subnet          | private-subnet    |
| Internet Gateway        | webapp-igw        |
| Public Route Table      | public-rt         |
| Private Route Table     | private-rt        |
| Web Security Group      | web-sg            |
| Database Security Group | db-sg             |
| Web EC2 Instance        | web-server        |
| Database EC2 Instance   | db-server         |
| Key Pair                | secure-webapp-key |

---

# Phase 0 – Planning & Repository Setup

## Completed Tasks

* Created GitHub repository.
* Created project directory structure.
* Added documentation folders.
* Created screenshot directories.
* Planned network architecture.
* Defined naming conventions.
* Initialized README and documentation.

---

# Phase 1 – Network Infrastructure

## Step 1 – Create VPC

Created a custom VPC using the following configuration:

| Property | Value             |
| -------- | ----------------- |
| Name     | secure-webapp-vpc |
| CIDR     | 10.0.0.0/16       |

Purpose:

* Provides an isolated virtual network for all AWS resources.

---

## Step 2 – Create Public Subnet

| Property | Value         |
| -------- | ------------- |
| Name     | public-subnet |
| CIDR     | 10.0.1.0/24   |

Purpose:

* Hosts resources that must be accessible from the Internet, such as the web server.

---

## Step 3 – Create Private Subnet

| Property | Value          |
| -------- | -------------- |
| Name     | private-subnet |
| CIDR     | 10.0.2.0/24    |

Purpose:

* Hosts sensitive resources such as the MySQL database.

---

## Step 4 – Create Internet Gateway

| Property | Value      |
| -------- | ---------- |
| Name     | webapp-igw |

Purpose:

* Enables communication between the VPC and the Internet.

---

## Step 5 – Attach Internet Gateway

The Internet Gateway was attached to the VPC:

* secure-webapp-vpc

---

## Step 6 – Create Public Route Table

| Property | Value     |
| -------- | --------- |
| Name     | public-rt |

Configured Routes:

| Destination | Target           |
| ----------- | ---------------- |
| 10.0.0.0/16 | Local            |
| 0.0.0.0/0   | Internet Gateway |

Purpose:

* Routes Internet-bound traffic from the public subnet through the Internet Gateway.

---

## Step 7 – Associate Public Subnet

The `public-subnet` was associated with `public-rt`.

Purpose:

* Allows instances launched in the public subnet to use the public route table.

---

## Step 8 – Create Private Route Table

| Property | Value      |
| -------- | ---------- |
| Name     | private-rt |

Configured Routes:

| Destination | Target |
| ----------- | ------ |
| 10.0.0.0/16 | Local  |

Purpose:

* Keeps resources in the private subnet isolated from direct Internet access.

---

## Step 9 – Associate Private Subnet

The `private-subnet` was associated with `private-rt`.

Purpose:

* Ensures all traffic from the private subnet follows the private routing policy.

---

# Verification Checklist

* [x] Custom VPC created
* [x] Public subnet created
* [x] Private subnet created
* [x] Internet Gateway attached
* [x] Public route table configured
* [x] Public subnet associated
* [x] Private route table configured
* [x] Private subnet associated

---

# Next Phase

**Phase 2 – Security Configuration**

Topics to be covered:

* Security Groups
* Network ACLs
* Key Pair
* IAM Role
* Secure access strategy



# Phase 3 – EC2 Deployment

## Web Server

- Ubuntu Server
- Public Subnet
- Public IP Enabled
- Security Group: web-sg

## Database Server

- Ubuntu Server
- Private Subnet
- Public IP Disabled
- Security Group: db-sg
