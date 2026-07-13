# Secure Two-Tier Web Application on AWS

## Project Overview

This project demonstrates how to deploy a secure two-tier web application on AWS using a public web server and a private database server. The infrastructure follows AWS networking and security best practices.

## Technologies Used

- Amazon VPC
- Amazon EC2
- Apache
- MySQL
- Security Groups
- Route Tables

## Project Status

- [x] Phase 0 – Planning & Repository Setup
- [ ] Phase 1 – Network Infrastructure
- [ ] Phase 2 – Security Configuration
- [ ] Phase 3 – EC2 Deployment
- [ ] Phase 4 – Web Server Setup
- [ ] Phase 5 – Database Setup
- [ ] Phase 6 – Application Connectivity
- [ ] Phase 7 – Security Hardening
- [ ] Phase 8 – Testing & Validation

## Phase 1 – Network Infrastructure

### Objectives

- Created a custom Amazon VPC.
- Configured public and private subnets.
- Attached an Internet Gateway.
- Configured separate public and private route tables.
- Associated each subnet with the correct route table.

### AWS Services Used

- Amazon VPC
- Subnets
- Internet Gateway
- Route Tables

### Network Design

- VPC: `10.0.0.0/16`
- Public Subnet: `10.0.1.0/24`
- Private Subnet: `10.0.2.0/24`

## Phase 3 – EC2 Deployment

### Completed

- Launched Web Server EC2
- Launched Database EC2
- Configured networking
- Configured Security Groups
- Verified SSH connectivity

## Phase 3.5 – NAT Gateway Configuration

### Completed

- Allocated an Elastic IP
- Created a NAT Gateway in the public subnet
- Updated the private route table
- Enabled outbound Internet access for private instances

### Why NAT Gateway?

The NAT Gateway allows instances in the private subnet to download updates and install packages without exposing them to inbound Internet traffic.


## Phase 4 – Web Server Configuration

### Completed

- Connected to the EC2 instance using SSH
- Updated Ubuntu packages
- Installed Apache HTTP Server
- Installed PHP
- Verified Apache service
- Tested PHP configuration
- Deployed a custom homepage

## Phase 5 – Database Server Configuration

### Completed

- Connected to the private database server through the web server.
- Installed MySQL Server.
- Secured the MySQL installation.
- Created the application database.
- Created a dedicated database user.
- Configured MySQL to accept connections from the web server.

## Phase 6 – Web and Database Connectivity

### Completed

- Installed MySQL client on the web server.
- Verified connectivity to the database server.
- Created the application database table.
- Inserted sample records.
- Developed a PHP application that connects to MySQL.
- Displayed database records through the web application.


## Phase 7 – Security Hardening

### Completed

- Configured UFW firewall on both servers.
- Restricted MySQL access at the host firewall level.
- Disabled SSH password authentication.
- Disabled direct root SSH login.
- Installed and configured Fail2Ban.
- Enabled unattended security updates.
- Verified active network services.
