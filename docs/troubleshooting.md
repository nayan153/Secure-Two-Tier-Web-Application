# Troubleshooting Guide

## Secure Two-Tier Web Application on AWS

---

# Overview

This guide provides common issues encountered during the deployment of the Secure Two-Tier Web Application and the steps required to resolve them.

---

# Apache Issues

## Website Not Loading

### Possible Causes

* Apache service stopped.
* Port 80 blocked.
* Incorrect Security Group configuration.

### Solution

```bash id="dbv69x"
sudo systemctl status apache2

sudo systemctl restart apache2
```

Verify that the `web-sg` Security Group allows HTTP (80).

---

# PHP Issues

## PHP Code Downloads Instead of Executing

### Cause

The PHP Apache module is missing.

### Solution

```bash id="5m1lkf"
sudo apt install php libapache2-mod-php php-mysql -y

sudo systemctl restart apache2
```

---

# MySQL Issues

## MySQL Service Not Running

### Solution

```bash id="q4ot5l"
sudo systemctl status mysql

sudo systemctl restart mysql
```

---

## Cannot Connect to MySQL

### Possible Causes

* Incorrect username or password.
* MySQL not listening on the private interface.
* Security Group blocking port 3306.

### Verification

```bash id="znlfyl"
sudo systemctl status mysql

sudo ss -tulnp | grep 3306
```

Check:

```text id="h40khv"
bind-address = 0.0.0.0
```

---

# Database Connection Refused

### Verify

* Database server private IP.
* Database Security Group.
* MySQL service.
* User permissions.
* Route tables.

---

# SSH Issues

## Permission Denied (Public Key)

### Verify File Permission

```bash id="e58l5w"
chmod 400 secure-webapp-key.pem
```

### Connect

```bash id="oigft7"
ssh -i secure-webapp-key.pem ubuntu@<WEB_PUBLIC_IP>
```

---

## SSH Timeout

Check:

* EC2 instance state.
* Public IP address.
* SSH rule in the Security Group.
* UFW configuration.

---

# NAT Gateway Issues

## Private Server Cannot Access Internet

### Verify

* NAT Gateway status is **Available**.
* Private route table contains:

```text id="34ig6j"
0.0.0.0/0 → NAT Gateway
```

* Private subnet is associated with `private-rt`.

---

# Route Table Issues

## Public Server Not Reachable

Verify:

```text id="r7wl7i"
0.0.0.0/0 → Internet Gateway
```

The public subnet must be associated with the public route table.

---

# Security Group Issues

## Web Server Not Accessible

Verify:

| Port | Purpose |
| ---- | ------- |
| 22   | SSH     |
| 80   | HTTP    |
| 443  | HTTPS   |

---

## Database Connection Fails

Verify that `db-sg` allows:

| Port | Source |
| ---- | ------ |
| 3306 | web-sg |

---

# Firewall Issues

## UFW Blocking Connections

View rules:

```bash id="frpczz"
sudo ufw status verbose
```

Allow required ports if necessary:

```bash id="7azb2l"
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Database server:

```bash id="dkx21m"
sudo ufw allow from 10.0.1.0/24 to any port 3306 proto tcp
```

---

# Useful Diagnostic Commands

## Apache

```bash id="fgwt80"
sudo systemctl status apache2
```

## MySQL

```bash id="hwgkg9"
sudo systemctl status mysql
```

## Firewall

```bash id="dx92mh"
sudo ufw status verbose
```

## Network Ports

```bash id="2lmr3i"
sudo ss -tulnp
```

## Network Interfaces

```bash id="25l23p"
ip addr
```

## Routing Table

```bash id="o3knkg"
ip route
```

## Disk Usage

```bash id="8r87yo"
df -h
```

## Memory Usage

```bash id="s5g7sp"
free -h
```

---

# Best Practices

* Test each phase before moving to the next.
* Use meaningful resource names.
* Restrict network access using Security Groups and UFW.
* Keep regular backups of configuration files.
* Never expose the database to the public Internet.
* Document all configuration changes.

---

# Conclusion

Most deployment issues are related to networking, security rules, service configuration, or incorrect credentials. Following a structured troubleshooting process helps identify and resolve problems efficiently while maintaining a secure and reliable AWS environment.

