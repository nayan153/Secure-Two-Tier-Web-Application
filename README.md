# 🛡️ Secure Two-Tier Web Application on AWS
<p align="center">
  <img src="assets/logo.png" width="150" alt="Project Logo">
</p>

<p align="center">
  <img src="assets/banner.png" alt="Cloud Infrastructure Monitoring and Self-Healing Platform">
</p>


## 📖 Project Overview

The **Secure Two-Tier Web Application on AWS** is a cloud infrastructure project that demonstrates how to deploy a secure web application using AWS best practices.

The application is hosted on an **Amazon EC2** instance running **Apache** and **PHP** inside a **public subnet**, while the **MySQL** database runs on a separate EC2 instance inside a **private subnet**. This design keeps the database isolated from the public Internet and allows access only from the web server.

The project also includes **Amazon VPC**, **Internet Gateway**, **NAT Gateway**, **Route Tables**, **Security Groups**, **Network ACLs**, and Linux security hardening with **UFW Firewall**, **SSH key authentication**, **Fail2Ban**, and **automatic security updates**.

The main goal of this project was to gain hands-on experience with AWS networking, Linux server administration, web server deployment, database management, and cloud security by building a complete two-tier application from scratch.


## 🎯 Project Goals

The main goals of this project are:

* Learn AWS networking by building a custom VPC with public and private subnets.
* Deploy a secure two-tier web application on Amazon EC2.
* Configure Apache, PHP, and MySQL on Linux servers.
* Understand how Internet Gateway, NAT Gateway, and Route Tables work together.
* Secure the infrastructure using Security Groups, Network ACLs, UFW Firewall, and SSH hardening.
* Connect the web server with a private MySQL database.
* Test and validate the complete application deployment.
* Improve Linux administration and troubleshooting skills.
* Gain hands-on experience with AWS cloud infrastructure.
* Build a real-world cloud project for GitHub, resume, and interview preparation.


## ✨ Features

* Custom Amazon VPC with public and private subnets
* Secure two-tier architecture
* Apache web server with PHP application
* Private MySQL database server
* Internet Gateway for public access
* NAT Gateway for secure Internet access from the private subnet
* Security Groups and Network ACLs for network security
* UFW Firewall for operating system protection
* SSH key-based authentication
* Disabled SSH password and root login
* Fail2Ban to protect against brute-force attacks
* Automatic security updates
* Web server connected to the private database
* PHP application displays data from MySQL
* Complete testing and validation
* Well-organized documentation and project screenshots
* GitHub-ready project structure

  
# 🏗️ AWS Architecture


<p align="center">
  <img src="architecture/aws-architecture.png" alt="Project Architecture" width="100%">
</p>



---

# 🔄 Project Workflow

<p align="center">
  <img src="architecture/architecture.png" alt="Project Architecture" width="100%">
</p>


---

# ☁️ AWS Services Used

| AWS Service          | Purpose                                                                                      |
| -------------------- | -------------------------------------------------------------------------------------------- |
| **Amazon VPC**       | Created an isolated network for the application.                                             |
| **Amazon EC2**       | Hosted the Apache web server and MySQL database server.                                      |
| **Public Subnet**    | Hosted the web server with Internet access.                                                  |
| **Private Subnet**   | Hosted the database server without public Internet access.                                   |
| **Internet Gateway** | Allowed the web server to receive Internet traffic.                                          |
| **NAT Gateway**      | Allowed the private database server to download updates without exposing it to the Internet. |
| **Elastic IP**       | Assigned a static public IP address to the NAT Gateway.                                      |
| **Route Tables**     | Controlled traffic routing between subnets, the Internet Gateway, and the NAT Gateway.       |
| **Security Groups**  | Acted as virtual firewalls to control inbound and outbound traffic for EC2 instances.        |
| **Network ACL**      | Added an additional subnet-level security layer for network traffic filtering.               |
| **Key Pair**         | Provided secure SSH authentication for connecting to EC2 instances.                          |



## 🛠️ Technology Stack

| Category         | Technology                                           |
| ---------------- | ---------------------------------------------------- |
| Cloud Platform   | Amazon Web Services (AWS)                            |
| Operating System | Ubuntu Server                                        |
| Web Server       | Apache HTTP Server                                   |
| Backend Language | PHP                                                  |
| Database         | MySQL                                                |
| Networking       | Amazon VPC, Public & Private Subnets                 |
| Security         | Security Groups, Network ACL, UFW Firewall, Fail2Ban |
| Remote Access    | SSH Key Authentication                               |
| Version Control  | Git & GitHub                                         |
| Documentation    | Markdown                                             |

## 📊 Project Summary

| Item             | Details                                                                   |
| ---------------- | ------------------------------------------------------------------------- |
| Project Name     | Secure Two-Tier Web Application on AWS                                    |
| Cloud Provider   | Amazon Web Services (AWS)                                                 |
| Architecture     | Two-Tier Architecture                                                     |
| Web Server       | Apache with PHP                                                           |
| Database         | MySQL                                                                     |
| Operating System | Ubuntu Server                                                             |
| Network Design   | Custom VPC with Public & Private Subnets                                  |
| Security         | Security Groups, UFW Firewall, Fail2Ban, SSH Hardening                    |
| Version Control  | Git & GitHub                                                              |
| Documentation    | Complete project documentation with architecture diagrams and screenshots |


## 📁 Repository Structure

```text
Secure-Two-Tier-Web-Application/
│
├── architecture/
│   ├── architecture.png
│   ├── aws-architecture.png
│   
│
├── assets/
│   ├── banner.png
│   └── logo.png
│
├── docs/
│   ├── setup-guide.md
│   ├── security.md
│   ├── ec2-deployment.md
│   ├── nat-gateway.md
│   ├── web-server.md
│   ├── database-server.md
│   ├── application-connectivity.md
│   ├── security-hardening.md
│   ├── testing.md
│   └── troubleshooting.md
│
├── screenshots/
├── README.md
├── LICENSE
```

The repository is organized into separate folders for architecture diagrams, documentation, screenshots, and project files, making it easy to navigate and maintain.

# 🌐 Network Architecture

- VPC
- Public Subnet
- Private Subnet
- Internet Gateway
- NAT Gateway
- Route Tables

---

# 🔐 Security Implementation

- Security Groups
- UFW Firewall
- SSH Key Authentication
- Root Login Disabled
- Password Authentication Disabled
- Fail2Ban
- Automatic Updates

---

# 🚀 Deployment Steps

1. Create VPC
2. Configure Networking
3. Launch EC2 Instances
4. Configure Apache & PHP
5. Configure MySQL
6. Connect Application
7. Harden Security
8. Test Application

---


## 🌐 Application

The application follows a **two-tier architecture**, where the web server and database server are deployed on separate EC2 instances.

* The **Web Server** runs **Apache** and **PHP** inside a **public subnet**.
* The **Database Server** runs **MySQL** inside a **private subnet**.
* Users access the application through the web server using a web browser.
* The PHP application securely connects to the private MySQL database to retrieve data.
* The database is not directly accessible from the Internet, improving security.
* The application displays the records stored in the MySQL database on the web page.

### Application Workflow

```text
User
   │
   ▼
Web Browser
   │
HTTP Request
   │
   ▼
Apache Web Server
   │
PHP Application
   │
MySQL Query
   │
   ▼
MySQL Database
   │
Database Response
   │
   ▼
PHP Application
   │
HTML Response
   │
   ▼
User
```

## 📷 Project Screenshots

### ☁️ AWS Infrastructure

| VPC                                   | Public Subnets                      |
| ------------------------------------- | --------------------------------------------- |
| ![](screenshots/phase-1-network/01-vpc-created.png) | ![](screenshots/phase-1-network/02-public-subnet.png) |

| Private Subne                                    | Security Groups                               |
| -------------------------------------------------- | --------------------------------------------- |
| ![](screenshots/phase-1-network/03-private-subnet.png) | ![](screenshots/phase-2-security/01-web-security-group.png) |

| Internet Gateway                          | NAT Gateway                          |
| ----------------------------------------- | ------------------------------------ |
| ![](screenshots/phase-1-network/04-internet-gateway.png) | ![](screenshots/phase-3.5-nat/02-nat-gateway.png) |

| Web EC2 Instances                             |  DB EC2 Instances                           |
| ----------------------------------------- | ------------------------------------ |
| ![](screenshots/phase-3-ec2/01-web-instance-created.png)| ![](screenshots/phase-3-ec2/02-db-instance-created.png) |


---

### 🖥️ Server Configuration

| Apache Service                                    | MySQL Service                                    |
| ------------------------------------------------- | ------------------------------------------------ |
| ![](screenshots/phase-4-web-server/03-apache-running.png) | ![](screenshots/phase-5-database/04-mysql-service.png) |

| UFW Firewall                                    | Fail2Ban                                    |
| ----------------------------------------------- | ------------------------------------------- |
| ![](screenshots/phase-7-hardening/02-web-ufw-status.png) | ![](screenshots/phase-7-hardening/06-fail2ban-running.png) |




## 📚 Documentation

Detailed documentation for each phase of the project is available in the **docs/** folder.

| Document                      | Description                                                            |
| ----------------------------- | ---------------------------------------------------------------------- |
| `setup-guide.md`              | Initial project setup and AWS environment configuration.               |
| `security.md`                 | Security Groups, Network ACLs, and SSH key configuration.              |
| `ec2-deployment.md`           | Deployment of the web server and database server on Amazon EC2.        |
| `nat-gateway.md`              | NAT Gateway setup and private subnet Internet access.                  |
| `web-server.md`               | Apache, PHP installation, and web server configuration.                |
| `database-server.md`          | MySQL installation, database creation, and user configuration.         |
| `application-connectivity.md` | Connection between the PHP application and MySQL database.             |
| `security-hardening.md`       | UFW firewall, SSH hardening, Fail2Ban, and automatic security updates. |
| `testing.md`                  | Application testing, validation, and verification steps.               |
| `troubleshooting.md`          | Common issues, troubleshooting steps, and useful commands.             |

Each document explains the implementation steps, commands used, screenshots, and best practices followed during the project.


# ⚠️ Challenges Faced

- SSH connectivity issues
- MySQL remote connection
- NAT Gateway routing
- Security Group configuration
- PHP–MySQL connection

---

# 📈 Future Improvements

- Application Load Balancer
- Amazon RDS
- Auto Scaling Group
- Multi-AZ deployment
- HTTPS with SSL
- CloudWatch Monitoring
- Terraform Automation
- CI/CD Pipeline

---

# 📊 Project Outcome

- Successfully deployed a secure two-tier application.
- Connected Apache/PHP with a private MySQL server.
- Implemented AWS networking best practices.
- Applied multiple security layers.
- Documented the complete deployment process.

---

# 🎓 What I Learned

- Amazon VPC
- EC2
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- Apache
- PHP
- MySQL
- Linux Administration
- SSH
- UFW
- Fail2Ban
- Git & GitHub

---

# 🤝 Contributing


Suggestions and improvements are always welcome.

If you find a bug or have an idea to improve the project, feel free to open an issue or submit a pull request.

---

# 📄 License
This project is licensed under the MIT License.


---

# 💡 Why I Built This Project

I built this project to gain hands-on experience with AWS networking, Linux server administration, and secure web application deployment. Instead of only learning theory, I wanted to deploy a complete two-tier architecture using industry best practices and understand how networking, security, and application components work together in a real cloud environment.

---

# 👨‍💻 Author

**Nayan Kumar Ray**

B.Tech Computer Science Engineering Student

Aspiring DevOps & Cloud Engineer

GitHub: https://github.com/nayan153

LinkedIn: https://www.linkedin.com/in/nayan-kumar-ray-368b89297/

If you found this project helpful, consider giving it a ⭐ on GitHub.
