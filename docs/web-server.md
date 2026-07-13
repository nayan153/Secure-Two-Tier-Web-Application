# Web Server Configuration

## Secure Two-Tier Web Application on AWS

---

# Overview

This document describes the configuration of the web server used in the Secure Two-Tier Web Application project.

The web server is deployed on an Ubuntu EC2 instance in the **public subnet** and is responsible for serving the web application to users over HTTP.

---

# Server Information

| Property         | Value                                          |
| ---------------- | ---------------------------------------------- |
| Instance Name    | web-server                                     |
| Operating System | Ubuntu Server 24.04 LTS (or latest Ubuntu LTS) |
| Instance Type    | t2.micro (or t3.micro)                         |
| Subnet           | public-subnet                                  |
| Security Group   | web-sg                                         |
| Public IP        | Enabled                                        |

---

# Objectives

The web server performs the following functions:

* Hosts the web application.
* Processes PHP requests.
* Accepts HTTP requests from users.
* Communicates securely with the database server in the private subnet.

---

# Step 1 – Connect to the EC2 Instance

Connect using SSH:

```bash
chmod 400 secure-webapp-key.pem

ssh -i secure-webapp-key.pem ubuntu@<WEB_PUBLIC_IP>
```

Verify that the login is successful before proceeding.

---

# Step 2 – Update the System

Update the package index:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade -y
```

## Purpose

Keeping the operating system updated ensures that the latest security patches and package updates are installed before deploying the application.

---

# Step 3 – Install Apache HTTP Server

Install Apache:

```bash
sudo apt install apache2 -y
```

Verify the service:

```bash
sudo systemctl status apache2
```

Expected output:

```
Active: active (running)
```

Enable Apache to start automatically after reboot:

```bash
sudo systemctl enable apache2
```

Verify:

```bash
systemctl is-enabled apache2
```

Expected output:

```
enabled
```

---

# Step 4 – Install PHP

Install PHP and the required Apache module:

```bash
sudo apt install php libapache2-mod-php php-mysql -y
```

Verify the installation:

```bash
php -v
```

The command should display the installed PHP version.

---

# Step 5 – Verify Apache

Open the following URL in a browser:

```
http://<WEB_PUBLIC_IP>
```

The default Apache page should be displayed.

This confirms that:

* Apache is running.
* Port 80 is open.
* The Security Group is configured correctly.

---

# Step 6 – Test PHP

Navigate to the Apache document root:

```bash
cd /var/www/html
```

Rename the default page:

```bash
sudo mv index.html index.html.bak
```

Create a PHP test page:

```bash
sudo nano index.php
```

Add:

```php
<?php
phpinfo();
?>
```

Save the file and refresh the browser.

The PHP information page confirms that Apache is successfully processing PHP files.

---

# Step 7 – Deploy a Custom Homepage

After verifying PHP, remove the test page:

```bash
sudo rm /var/www/html/index.php
```

Create a new homepage:

```bash
sudo nano /var/www/html/index.html
```

Example:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Secure Two-Tier Web Application</title>
</head>
<body>
    <h1>Secure Two-Tier Web Application</h1>
    <p>Web Server is running successfully.</p>
</body>
</html>
```

Save the file and refresh the browser.

The custom homepage confirms that the web server is functioning correctly.

---

# Verification Checklist

* [ ] SSH connection successful
* [ ] System packages updated
* [ ] Apache installed
* [ ] Apache service running
* [ ] Apache enabled at boot
* [ ] PHP installed
* [ ] PHP verified
* [ ] Custom homepage deployed
* [ ] Web server accessible via public IP

---

# Screenshots

Store screenshots in:

```
screenshots/phase-4-web-server/
```

Recommended filenames:

* `01-ssh-login.png`
* `02-system-update.png`
* `03-apache-running.png`
* `04-apache-enabled.png`
* `05-php-version.png`
* `06-apache-default-page.png`
* `07-php-info-page.png`
* `08-custom-homepage.png`

---

# Troubleshooting

| Problem                                 | Possible Cause                  | Solution                                                                                 |
| --------------------------------------- | ------------------------------- | ---------------------------------------------------------------------------------------- |
| Website does not load                   | Port 80 blocked                 | Verify the `web-sg` Security Group allows HTTP traffic.                                  |
| SSH connection fails                    | Incorrect key or blocked SSH    | Verify the key pair, file permissions (`chmod 400`), and SSH rule in the Security Group. |
| Apache service inactive                 | Apache not installed or stopped | Restart the service using `sudo systemctl restart apache2`.                              |
| PHP page downloads instead of executing | PHP module missing              | Install `libapache2-mod-php` and restart Apache.                                         |
| Permission denied when editing files    | Insufficient privileges         | Use `sudo` when modifying files under `/var/www/html`.                                   |

---

# Best Practices

* Keep the operating system updated.
* Enable Apache to start automatically after reboot.
* Remove the `phpinfo()` page after testing because it exposes server configuration details.
* Restrict SSH access to trusted administrator IP addresses.
* Use descriptive resource names and maintain clear documentation.

---

# Conclusion

The web server has been successfully configured with Apache and PHP on an Ubuntu EC2 instance. It is accessible through the public subnet, serves web content over HTTP, and is ready to communicate securely with the database server in the next phase of the project.

