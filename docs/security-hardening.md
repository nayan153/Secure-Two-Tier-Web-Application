# Security Hardening

## Secure Two-Tier Web Application on AWS

---

# Overview

This document describes the security hardening measures implemented for the Secure Two-Tier Web Application project.

After deploying and configuring the web server and database server, additional security controls were applied to reduce the attack surface, protect administrative access, and improve the overall security posture of the infrastructure.

The hardening process includes:

* Operating system updates
* Ubuntu Firewall (UFW)
* SSH security
* Fail2Ban
* Automatic security updates
* Network service verification

---

# Security Architecture

```text
                   Internet
                       │
             AWS Security Group
                       │
                Ubuntu UFW Firewall
                       │
                 SSH / Apache / MySQL
                       │
                  EC2 Instances
```

Multiple security layers provide defense in depth, ensuring that a single misconfiguration does not expose the entire environment.

---

# Step 1 – System Updates

Update the operating system packages:

```bash
sudo apt update
sudo apt upgrade -y
```

## Purpose

* Install the latest security patches.
* Fix known software vulnerabilities.
* Keep installed packages up to date.

---

# Step 2 – Ubuntu Firewall (UFW)

## Web Server Firewall

Allow required services:

```bash
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Enable UFW:

```bash
sudo ufw enable
```

Verify:

```bash
sudo ufw status verbose
```

### Expected Rules

| Port | Purpose            |
| ---- | ------------------ |
| 22   | SSH Administration |
| 80   | HTTP               |
| 443  | HTTPS              |

---

## Database Server Firewall

Allow SSH:

```bash
sudo ufw allow 22/tcp
```

Allow MySQL only from the web subnet:

```bash
sudo ufw allow from 10.0.1.0/24 to any port 3306 proto tcp
```

Enable:

```bash
sudo ufw enable
```

Verify:

```bash
sudo ufw status verbose
```

### Expected Rules

| Port | Source        | Purpose |
| ---- | ------------- | ------- |
| 22   | Administrator | SSH     |
| 3306 | 10.0.1.0/24   | MySQL   |

---

# Step 3 – Disable SSH Password Authentication

Open the SSH configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Update:

```text
PasswordAuthentication no
```

Restart SSH:

```bash
sudo systemctl restart ssh
```

Verify:

```bash
grep PasswordAuthentication /etc/ssh/sshd_config
```

## Benefit

Only users with the correct SSH private key can log in, significantly reducing the risk of brute-force password attacks.

---

# Step 4 – Disable Root Login

Edit the SSH configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Update:

```text
PermitRootLogin no
```

Restart SSH:

```bash
sudo systemctl restart ssh
```

Verify:

```bash
grep PermitRootLogin /etc/ssh/sshd_config
```

## Benefit

Administrators must log in with a normal user account and use `sudo` for administrative tasks, reducing the risk of direct root compromise.

---

# Step 5 – Install Fail2Ban

Install:

```bash
sudo apt install fail2ban -y
```

Enable the service:

```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

Verify:

```bash
sudo systemctl status fail2ban
```

## Purpose

Fail2Ban monitors authentication logs and temporarily blocks IP addresses that repeatedly fail to authenticate.

---

# Step 6 – Enable Automatic Security Updates

Install:

```bash
sudo apt install unattended-upgrades -y
```

Configure:

```bash
sudo dpkg-reconfigure unattended-upgrades
```

Choose:

```text
Yes
```

Verify:

```bash
systemctl status unattended-upgrades
```

## Benefit

Security updates are installed automatically, reducing exposure to newly discovered vulnerabilities.

---

# Step 7 – Verify Listening Services

List active network services:

```bash
sudo ss -tulnp
```

### Expected Services

## Web Server

| Port | Service     |
| ---- | ----------- |
| 22   | SSH         |
| 80   | Apache HTTP |

If HTTPS is configured later:

| Port | Service      |
| ---- | ------------ |
| 443  | Apache HTTPS |

---

## Database Server

| Port | Service |
| ---- | ------- |
| 22   | SSH     |
| 3306 | MySQL   |

Verify that no unnecessary services are listening on the network.

---

# Security Verification Checklist

* [ ] System packages updated
* [ ] UFW enabled on both servers
* [ ] Required ports allowed
* [ ] SSH password authentication disabled
* [ ] Root SSH login disabled
* [ ] Fail2Ban running
* [ ] Automatic security updates enabled
* [ ] Network services verified

---

# Screenshots

Store screenshots in:

```text
screenshots/phase-7-hardening/
```

Recommended filenames:

* `01-system-updated.png`
* `02-web-ufw-status.png`
* `03-db-ufw-status.png`
* `04-password-auth-disabled.png`
* `05-root-login-disabled.png`
* `06-fail2ban-running.png`
* `07-unattended-upgrades.png`
* `08-listening-ports.png`

---

# Best Practices

* Keep operating systems updated.
* Restrict SSH access to trusted administrators.
* Disable SSH password authentication.
* Disable direct root login.
* Use Security Groups together with host-based firewalls.
* Allow only the minimum required network ports.
* Regularly review listening services.
* Protect SSH private keys and never upload them to GitHub.

---

# Troubleshooting

| Problem                                       | Possible Cause                           | Solution                                                                    |
| --------------------------------------------- | ---------------------------------------- | --------------------------------------------------------------------------- |
| SSH connection lost after enabling UFW        | SSH port not allowed before enabling UFW | Allow port 22 before enabling the firewall.                                 |
| Cannot log in after editing SSH configuration | Invalid SSH configuration                | Validate the configuration with `sudo sshd -t` before restarting SSH.       |
| Fail2Ban not running                          | Installation or configuration issue      | Restart the service and review its logs with `sudo journalctl -u fail2ban`. |
| MySQL inaccessible                            | Firewall blocking port 3306              | Verify UFW rules and the `db-sg` Security Group configuration.              |
| Automatic updates not working                 | Service disabled                         | Check the `unattended-upgrades` service status and configuration.           |

---

# Conclusion

The web server and database server have been hardened using AWS Security Groups, Ubuntu UFW, SSH configuration improvements, Fail2Ban, and automatic security updates. These controls reduce the attack surface, strengthen authentication, and improve the overall security of the two-tier application while following common cloud security best practices.

