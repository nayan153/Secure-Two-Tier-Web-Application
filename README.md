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
