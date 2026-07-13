# Security Configuration

## Secure Two-Tier Web Application on AWS

---

# Overview

Security is one of the most important aspects of cloud infrastructure. This project follows the principle of **least privilege**, ensuring that every AWS resource has only the permissions and network access required to perform its task.

The security design consists of:

* Security Groups
* Network ACL (Default)
* SSH Key Pair
* Private Database Network
* Restricted Administrative Access

---

# Security Architecture

```text
Internet
    │
Web Security Group
    │
Web Server
    │
Database Security Group
    │
Database Server
```

Only the web server is exposed to the Internet. The database server remains isolated inside the private subnet.

---

# Web Security Group (web-sg)

## Purpose

The Web Security Group protects the EC2 instance running the Apache web server.

### Inbound Rules

| Protocol | Port | Source    | Purpose               |
| -------- | ---- | --------- | --------------------- |
| SSH      | 22   | My IP     | Secure administration |
| HTTP     | 80   | 0.0.0.0/0 | Website access        |
| HTTPS    | 443  | 0.0.0.0/0 | Secure website access |

### Outbound Rules

| Protocol    | Destination |
| ----------- | ----------- |
| All Traffic | 0.0.0.0/0   |

The outbound rule allows the web server to communicate with other AWS resources and download required software packages.

---

# Database Security Group (db-sg)

## Purpose

The Database Security Group protects the MySQL database server.

### Inbound Rules

| Protocol | Port | Source |
| -------- | ---- | ------ |
| MySQL    | 3306 | web-sg |

Instead of allowing a specific IP address, the source is the **Web Security Group**. This ensures that only EC2 instances associated with `web-sg` can connect to the database.

### Outbound Rules

| Protocol    | Destination |
| ----------- | ----------- |
| All Traffic | 0.0.0.0/0   |

---

# SSH Key Pair

A key pair is used to securely access EC2 instances using SSH.

## Configuration

| Property | Value             |
| -------- | ----------------- |
| Name     | secure-webapp-key |
| Type     | RSA               |
| Format   | PEM               |

The private key is stored securely on the administrator's local machine and is never uploaded to GitHub.

---

# Network ACL

This project uses the default Network ACL provided by AWS.

## Reason

* Simple to manage for a learning project.
* Security Groups provide the primary access control.
* The default Network ACL allows traffic within the VPC while Security Groups enforce application-level access restrictions.

Custom Network ACLs can be implemented in future enhancements if stricter subnet-level filtering is required.

---

# Security Best Practices

* Restrict SSH access to the administrator's public IP.
* Do not expose the MySQL database to the Internet.
* Use Security Group references instead of IP addresses whenever possible.
* Keep the database inside a private subnet.
* Use meaningful names for all security resources.
* Protect the private SSH key and never commit it to version control.

---

# Security Summary

| Resource        | Protection                                          |
| --------------- | --------------------------------------------------- |
| Web Server      | SSH restricted to administrator IP, HTTP/HTTPS open |
| Database Server | Accessible only from the Web Security Group         |
| Private Subnet  | No direct Internet access                           |
| Network ACL     | Default AWS Network ACL                             |
| Authentication  | SSH Key Pair                                        |

---

# Conclusion

The security configuration ensures that public users can access the web application while preventing direct access to the database. Administrative access is restricted, and communication between the web and database tiers is controlled using AWS Security Groups, following the principle of least privilege.

