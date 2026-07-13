# Database Server Configuration

## Secure Two-Tier Web Application on AWS

---

# Overview

This document describes the installation and configuration of the MySQL database server used in the Secure Two-Tier Web Application project.

The database server is deployed on an Ubuntu EC2 instance inside a private subnet. It is not directly accessible from the Internet and only accepts database connections from the web server through the configured Security Group.

---

# Server Information

| Property         | Value                                          |
| ---------------- | ---------------------------------------------- |
| Instance Name    | db-server                                      |
| Operating System | Ubuntu Server 24.04 LTS (or latest Ubuntu LTS) |
| Instance Type    | t2.micro (or t3.micro)                         |
| VPC              | secure-webapp-vpc                              |
| Subnet           | private-subnet                                 |
| Public IP        | Disabled                                       |
| Security Group   | db-sg                                          |

---

# Objectives

The database server is responsible for:

* Storing application data.
* Running the MySQL Database Server.
* Accepting connections only from the web server.
* Remaining isolated from the public Internet.
* Providing secure and reliable database services.

---

# Architecture

```text
Internet
    │
Internet Gateway
    │
Public Subnet
    │
Web Server (Apache + PHP)
    │
Private Network
    │
Private Subnet
    │
Database Server (MySQL)
```

---

# Step 1 – Access the Database Server

The database server is located in a private subnet and does not have a public IP address.

Access is performed through the web server using SSH.

Example:

```bash
ssh -i ~/secure-webapp-key.pem ubuntu@<DB_PRIVATE_IP>
```

---

# Step 2 – Update the Operating System

Update package information:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade -y
```

Purpose:

* Install the latest security patches.
* Update system packages before installing MySQL.

---

# Step 3 – Install MySQL Server

Install MySQL:

```bash
sudo apt install mysql-server -y
```

Verify installation:

```bash
mysql --version
```

---

# Step 4 – Verify MySQL Service

Check service status:

```bash
sudo systemctl status mysql
```

Expected:

```text
Active: active (running)
```

Enable automatic startup:

```bash
sudo systemctl enable mysql
```

---

# Step 5 – Secure MySQL Installation

Run:

```bash
sudo mysql_secure_installation
```

Recommended configuration:

| Prompt                      | Recommendation |
| --------------------------- | -------------- |
| Validate Password Component | No             |
| Remove Anonymous Users      | Yes            |
| Disallow Remote Root Login  | Yes            |
| Remove Test Database        | Yes            |
| Reload Privilege Tables     | Yes            |

Purpose:

* Remove insecure default settings.
* Improve database security.
* Prevent unauthorized access.

---

# Step 6 – Create Application Database

Log in to MySQL:

```bash
sudo mysql
```

Create the application database:

```sql
CREATE DATABASE webapp_db;
```

Verify:

```sql
SHOW DATABASES;
```

---

# Step 7 – Create Database User

Create a dedicated application user:

```sql
CREATE USER 'webapp_user'@'10.0.1.%' IDENTIFIED BY 'StrongPassword123!';
```

Grant privileges:

```sql
GRANT ALL PRIVILEGES ON webapp_db.* TO 'webapp_user'@'10.0.1.%';

FLUSH PRIVILEGES;
```

Verify:

```sql
SELECT user, host FROM mysql.user;
```

Exit MySQL:

```sql
EXIT;
```

Purpose:

* Avoid using the MySQL root account for applications.
* Restrict database access to the web subnet.

---

# Step 8 – Configure Remote Database Access

Open the MySQL configuration file:

```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Locate:

```text
bind-address = 127.0.0.1
```

Modify it to:

```text
bind-address = 0.0.0.0
```

Restart MySQL:

```bash
sudo systemctl restart mysql
```

Note:

Although MySQL listens on all network interfaces, it remains protected because the `db-sg` Security Group allows port **3306** only from the `web-sg` Security Group.

---

# Security Configuration

## Database Security Group

### Inbound Rules

| Port | Source | Purpose                          |
| ---- | ------ | -------------------------------- |
| 3306 | web-sg | MySQL access from the web server |

### Outbound Rules

| Destination | Purpose                                                |
| ----------- | ------------------------------------------------------ |
| All Traffic | System updates and package downloads (via NAT Gateway) |

---

# Verification Checklist

* [ ] SSH access through the web server successful
* [ ] Operating system updated
* [ ] MySQL installed
* [ ] MySQL service running
* [ ] MySQL enabled on boot
* [ ] Database created
* [ ] Application user created
* [ ] Privileges assigned
* [ ] MySQL listening for private network connections

---

# Screenshots

Store screenshots in:

```text
screenshots/phase-5-database/
```

Recommended files:

* `01-ssh-db-server.png`
* `02-system-update-db.png`
* `03-mysql-installed.png`
* `04-mysql-service.png`
* `05-mysql-secure-installation.png`
* `06-database-created.png`
* `07-database-user-created.png`
* `08-bind-address.png`

---

# Troubleshooting

| Problem                   | Possible Cause                                  | Solution                                                         |
| ------------------------- | ----------------------------------------------- | ---------------------------------------------------------------- |
| Unable to install MySQL   | No outbound Internet access                     | Verify NAT Gateway configuration and private route table.        |
| MySQL service not running | Installation issue                              | Restart the service using `sudo systemctl restart mysql`.        |
| Web server cannot connect | Incorrect Security Group or MySQL configuration | Verify `db-sg`, port 3306, user permissions, and `bind-address`. |
| Access denied for user    | Incorrect username, password, or host           | Verify the MySQL user and granted privileges.                    |
| Connection refused        | MySQL not listening on the private interface    | Check the `bind-address` setting and restart MySQL.              |

---

# Best Practices

* Keep the database server in a private subnet.
* Never assign a public IP to the database server.
* Avoid using the root account for application access.
* Grant only the minimum required database privileges.
* Restrict database access using Security Group references instead of public IP addresses.
* Keep the operating system and MySQL packages updated.

---

# Conclusion

The MySQL database server has been successfully deployed in a private subnet and configured according to AWS security best practices. Access is restricted to the web server, and the database is ready to support the application in the next phase, where the web server and database server will be connected through the private network.

