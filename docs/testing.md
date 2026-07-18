# Testing and Validation

## Secure Two-Tier Web Application on AWS

---

# Overview

This document describes the testing and validation performed after deploying the Secure Two-Tier Web Application. The objective is to verify that all AWS resources, operating system services, networking components, and application functionality work as expected.

---

# Testing Objectives

* Verify network connectivity.
* Verify Apache web server functionality.
* Verify MySQL database functionality.
* Verify PHP integration.
* Verify communication between the web server and database server.
* Verify security configurations.
* Validate the complete application workflow.

---

# Test Environment

| Component        | Configuration                   |
| ---------------- | ------------------------------- |
| Cloud Platform   | Amazon Web Services (AWS)       |
| Web Server       | Ubuntu EC2 + Apache + PHP       |
| Database Server  | Ubuntu EC2 + MySQL              |
| Network          | Amazon VPC                      |
| Application Type | Secure Two-Tier Web Application |

---

# Test 1 – Web Server Availability

## Objective

Verify that the web server is accessible through its public IP address.

## Procedure

Open a browser and visit:

```text id="nq6qeq"
http://<WEB_PUBLIC_IP>
```

## Expected Result

The application homepage loads successfully.

## Status

PASS ✅

---

# Test 2 – Apache Service

## Command

```bash id="p6e6if"
sudo systemctl status apache2
```

## Expected Result

```text id="wx6g3v"
Active: active (running)
```

## Status

PASS ✅

---

# Test 3 – PHP Installation

## Command

```bash id="31y9y8"
php -v
```

## Expected Result

The installed PHP version is displayed without errors.

## Status

PASS ✅

---

# Test 4 – MySQL Service

## Command

```bash id="0jsbme"
sudo systemctl status mysql
```

## Expected Result

```text id="1snc24"
Active: active (running)
```

## Status

PASS ✅

---

# Test 5 – Database Connectivity

## Objective

Verify that the web server can connect to the MySQL server.

## Command

```bash id="ay8zfx"
mysql -h <DB_PRIVATE_IP> -u webapp_user -p
```

## Expected Result

Successful login to MySQL.

## Status

PASS ✅

---

# Test 6 – Database Operations

## Objective

Verify database operations.

### Create Table

```sql id="gngv8t"
SHOW TABLES;
```

### View Records

```sql id="ckhhzq"
SELECT * FROM students;
```

## Expected Result

The table exists and sample records are displayed.

## Status

PASS ✅

---

# Test 7 – Application Functionality

## Objective

Verify that the PHP application retrieves data from MySQL.

## Expected Result

The browser displays the student records stored in the database.

## Status

PASS ✅

---

# Test 8 – Security Group Verification

Verify:

* HTTP (80) is accessible.
* HTTPS (443) is configured or reserved for future use.
* SSH (22) is restricted to the administrator's IP.
* MySQL (3306) is accessible only from the web server.

## Status

PASS ✅

---

# Test 9 – UFW Firewall

## Command

```bash id="70s7yi"
sudo ufw status verbose
```

## Expected Result

Only required ports are allowed.

## Status

PASS ✅

---

# Test 10 – SSH Hardening

## Verify Password Authentication

```bash id="itjuzg"
grep PasswordAuthentication /etc/ssh/sshd_config
```

Expected:

```text id="rfz8rj"
PasswordAuthentication no
```

## Verify Root Login

```bash id="q7h0ja"
grep PermitRootLogin /etc/ssh/sshd_config
```

Expected:

```text id="vwjby6"
PermitRootLogin no
```

## Status

PASS ✅

---

# Test Results Summary

| Test                  | Status |
| --------------------- | ------ |
| Web Server            | PASS   |
| Apache                | PASS   |
| PHP                   | PASS   |
| MySQL                 | PASS   |
| Database Connectivity | PASS   |
| Application           | PASS   |
| Security Groups       | PASS   |
| UFW Firewall          | PASS   |
| SSH Hardening         | PASS   |

---

# Screenshots

Store testing screenshots in:

```text id="6r0esg"
screenshots/phase-8-testing/
```

Suggested filenames:

* `01-webpage-working.png`
* `02-database-data.png`
* `03-apache-status.png`
* `04-mysql-status.png`
* `05-php-version.png`
* `06-route-tables.png`
* `07-security-check.png`
* `08-resource-summary.png`

---

# Conclusion

All infrastructure components, services, networking, and security controls were successfully validated. The Secure Two-Tier Web Application operates correctly and demonstrates secure communication between the public web server and the private MySQL database server.

