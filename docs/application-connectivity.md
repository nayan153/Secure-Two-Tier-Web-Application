# Application Connectivity

## Secure Two-Tier Web Application on AWS

---

# Overview

This document describes how the web server communicates securely with the MySQL database server using the private network inside the Amazon VPC.

The application is built using PHP and MySQL. The web server receives HTTP requests from users, connects to the database using the database server's private IP address, retrieves data, and displays it in the browser.

---

# Architecture

```text
                    Internet
                        │
                 Internet Gateway
                        │
                  Public Subnet
                        │
                 Web Server (EC2)
                 Apache + PHP
                        │
            Private Network (VPC)
                        │
              MySQL Port (3306)
                        │
               Database Server
                   MySQL
```

---

# Connectivity Flow

```text
User
  │
  ▼
Browser
  │
  ▼
Apache Web Server
  │
  ▼
PHP Application
  │
  ▼
MySQL Client
  │
  ▼
Database Server
```

---

# Network Communication

| Component       | Description                    |
| --------------- | ------------------------------ |
| Web Server      | Hosts the PHP application      |
| Database Server | Stores application data        |
| Connection Type | Private IPv4 Communication     |
| Database Port   | 3306                           |
| Security Group  | Only `web-sg` can access MySQL |

---

# Step 1 – Install MySQL Client

Install the MySQL client on the web server.

```bash
sudo apt update
sudo apt install mysql-client -y
```

Verify the installation:

```bash
mysql --version
```

---

# Step 2 – Verify Database Connectivity

Connect from the web server to the database server.

```bash
mysql -h <DB_PRIVATE_IP> \
-u webapp_user \
-p
```

Successful login confirms:

* Network routing is correct.
* Security Groups are configured correctly.
* MySQL is accepting remote connections.
* User credentials are valid.

---

# Step 3 – Database Creation

Create the project database.

```sql
CREATE DATABASE webapp_db;
```

Verify:

```sql
SHOW DATABASES;
```

---

# Step 4 – Create Application Table

```sql
USE webapp_db;

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    course VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Verify:

```sql
SHOW TABLES;
```

---

# Step 5 – Insert Sample Data

```sql
INSERT INTO students(name, course)
VALUES
('Nayan Kumar Ray','Cloud Computing'),
('Abdul Wasim','AWS'),
('Ram','Linux');
```

Verify:

```sql
SELECT * FROM students;
```

---

# Step 6 – PHP Database Configuration

Create the database configuration file.

File:

```text
/var/www/html/db.php
```

Example:

```php
<?php

$host = "10.0.2.xxx";   // Database Private IP
$user = "webapp_user";
$password = "********";
$database = "webapp_db";

$conn = new mysqli($host, $user, $password, $database);

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

?>
```

For security reasons, never upload real passwords to GitHub.

---

# Step 7 – PHP Application

The application performs the following tasks:

* Connects to MySQL.
* Retrieves records from the `students` table.
* Displays the records in an HTML table.
* Confirms successful database connectivity.

Example workflow:

```text
Browser
    │
HTTP Request
    │
Apache
    │
index.php
    │
db.php
    │
MySQL Database
    │
Query Results
    │
Browser Response
```

---

# Verification

The application is considered successful if:

* Apache loads the PHP application.
* Database connection succeeds.
* Student records are displayed.
* No PHP or MySQL errors appear in the browser.

---

# Screenshots

Store screenshots in:

```text
screenshots/phase-6-connectivity/
```

Recommended files:

* `01-ping-db-server.png`
* `02-mysql-client.png`
* `03-mysql-remote-login.png`
* `04-create-table.png`
* `05-insert-data.png`
* `06-web-application.png`

---

# Troubleshooting

| Problem            | Possible Cause                    | Solution                                                     |
| ------------------ | --------------------------------- | ------------------------------------------------------------ |
| Connection refused | MySQL service not running         | Start or restart MySQL using `sudo systemctl restart mysql`. |
| Access denied      | Incorrect username or password    | Verify the database user credentials and granted privileges. |
| Unable to connect  | Incorrect private IP              | Verify the database server's private IPv4 address.           |
| Timeout            | Security Group blocking port 3306 | Confirm that `db-sg` allows MySQL access from `web-sg`.      |
| PHP database error | PHP MySQL extension missing       | Install `php-mysql` and restart Apache.                      |

---

# Best Practices

* Always use the database server's private IP address.
* Do not expose MySQL to the public Internet.
* Use a dedicated database user instead of the MySQL root account.
* Store credentials securely and avoid committing secrets to version control.
* Validate and sanitize application input when building production applications.
* Use HTTPS and environment variables for sensitive configuration in production.

---

# Conclusion

The web server and database server communicate securely over the private network within the VPC. The PHP application successfully retrieves data from the MySQL database, demonstrating a functional and secure two-tier architecture that follows AWS networking and security best practices.

