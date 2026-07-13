# EC2 Deployment Guide

## Secure Two-Tier Web Application on AWS

---

# Overview

This document describes the deployment of the EC2 instances used in the Secure Two-Tier Web Application project.

The infrastructure consists of two Ubuntu EC2 instances:

* **Web Server** – Runs Apache and PHP in a public subnet.
* **Database Server** – Runs MySQL in a private subnet.

The deployment follows AWS networking and security best practices by exposing only the web server to the Internet while keeping the database isolated.

---

# EC2 Architecture

```text
                    Internet
                        │
                Internet Gateway
                        │
                  Public Subnet
                        │
               EC2 Web Server
             Apache + PHP
                        │
                Private Network
                        │
                 Private Subnet
                        │
              EC2 Database Server
                    MySQL
```

---

# Web Server Configuration

| Property         | Value                                          |
| ---------------- | ---------------------------------------------- |
| Instance Name    | web-server                                     |
| Operating System | Ubuntu Server 24.04 LTS (or latest Ubuntu LTS) |
| Instance Type    | t2.micro (or t3.micro if required)             |
| VPC              | secure-webapp-vpc                              |
| Subnet           | public-subnet                                  |
| Public IP        | Enabled                                        |
| Security Group   | web-sg                                         |
| Key Pair         | secure-webapp-key                              |
| Root Volume      | 8 GB gp3                                       |

---

## Purpose

The web server hosts the application and accepts requests from users over HTTP and HTTPS.

Responsibilities:

* Serve web pages
* Process PHP requests
* Connect securely to the database server
* Respond to client requests

---

# Database Server Configuration

| Property         | Value                                          |
| ---------------- | ---------------------------------------------- |
| Instance Name    | db-server                                      |
| Operating System | Ubuntu Server 24.04 LTS (or latest Ubuntu LTS) |
| Instance Type    | t2.micro (or t3.micro if required)             |
| VPC              | secure-webapp-vpc                              |
| Subnet           | private-subnet                                 |
| Public IP        | Disabled                                       |
| Security Group   | db-sg                                          |
| Key Pair         | secure-webapp-key                              |
| Root Volume      | 8 GB gp3                                       |

---

## Purpose

The database server stores application data using MySQL.

Responsibilities:

* Store application data
* Accept MySQL connections only from the web server
* Remain inaccessible from the public Internet

---

# Network Configuration

## Web Server

| Property        | Configuration          |
| --------------- | ---------------------- |
| Public IP       | Yes                    |
| Private IP      | Assigned automatically |
| Internet Access | Yes                    |
| SSH Access      | Administrator IP only  |

---

## Database Server

| Property        | Configuration                                                            |
| --------------- | ------------------------------------------------------------------------ |
| Public IP       | No                                                                       |
| Private IP      | Assigned automatically                                                   |
| Internet Access | No (until a NAT Gateway or another outbound access method is configured) |
| SSH Access      | Through a secure management method (to be configured later)              |

---

# Security Groups

## Web Security Group (web-sg)

### Inbound Rules

| Port | Source    | Purpose            |
| ---- | --------- | ------------------ |
| 22   | My IP     | SSH Administration |
| 80   | 0.0.0.0/0 | HTTP               |
| 443  | 0.0.0.0/0 | HTTPS              |

### Outbound Rules

* Allow all outbound traffic.

---

## Database Security Group (db-sg)

### Inbound Rules

| Port | Source | Purpose               |
| ---- | ------ | --------------------- |
| 3306 | web-sg | MySQL Database Access |

### Outbound Rules

* Allow all outbound traffic.

---

# SSH Access

Connect to the web server using:

```bash
chmod 400 secure-webapp-key.pem

ssh -i secure-webapp-key.pem ubuntu@<WEB_PUBLIC_IP>
```

The database server does not have a public IP and cannot be accessed directly from the Internet.

---

# Verification Checklist

* [ ] Web Server launched successfully
* [ ] Database Server launched successfully
* [ ] Web Server has a public IP
* [ ] Database Server has no public IP
* [ ] Correct Security Groups attached
* [ ] Correct VPC selected
* [ ] Correct subnets selected
* [ ] SSH access to Web Server verified

---

# Screenshots

Store screenshots in:

```text
screenshots/phase-3-ec2/
├── 01-web-instance-created.png
├── 02-db-instance-created.png
├── 03-web-instance-details.png
├── 04-db-instance-details.png
├── 05-ssh-web-server.png
```

---

# Best Practices

* Place public-facing servers in a public subnet.
* Keep databases in a private subnet.
* Disable public IP assignment for database servers.
* Use Security Groups to enforce least-privilege access.
* Protect the SSH private key and never upload it to GitHub.
* Use descriptive names for EC2 instances and related resources.

---

# Conclusion

The EC2 deployment establishes the compute layer of the application by deploying a web server in the public subnet and a database server in the private subnet. This separation improves security, reduces exposure to the Internet, and provides a strong foundation for configuring the application in the next phases.

