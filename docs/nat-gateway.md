# NAT Gateway Configuration

## Secure Two-Tier Web Application on AWS

---

# Overview

This document explains the configuration of the NAT Gateway used in the Secure Two-Tier Web Application project.

The NAT Gateway enables EC2 instances located in the private subnet to access the Internet for outbound traffic while preventing inbound connections from the Internet.

This allows private instances to:

* Download software packages
* Install security updates
* Access external repositories
* Remain inaccessible from the public Internet

---

# Why a NAT Gateway?

Initially, the database server was deployed in a private subnet without Internet access.

As a result, commands such as:

```bash
sudo apt update
```

and

```bash
sudo apt install mysql-server
```

would fail because the instance had no route to the Internet.

The NAT Gateway solves this problem by allowing outbound Internet access while preserving the security of the private subnet.

---

# Architecture

```text
                     Internet
                         │
                 Internet Gateway
                         │
                  Public Subnet
                         │
                  NAT Gateway
                         │
                Private Route Table
                         │
                 Private Subnet
                         │
                  Database Server
```

Traffic flow:

```text
Database Server
      │
Private Route Table
      │
NAT Gateway
      │
Internet Gateway
      │
Internet
```

---

# Components Used

| Resource            | Name                    |
| ------------------- | ----------------------- |
| Elastic IP          | Automatically allocated |
| NAT Gateway         | webapp-nat-gateway      |
| Public Subnet       | public-subnet           |
| Private Route Table | private-rt              |

---

# Elastic IP

An Elastic IP (EIP) is a static public IPv4 address provided by AWS.

The NAT Gateway requires an Elastic IP so it can communicate with the Internet.

## Purpose

* Provides a stable public IP address.
* Allows outbound communication from private instances.
* Remains associated with the NAT Gateway until released.

---

# NAT Gateway Configuration

| Property          | Value                  |
| ----------------- | ---------------------- |
| Name              | webapp-nat-gateway     |
| Connectivity Type | Public                 |
| Deployment Subnet | public-subnet          |
| Elastic IP        | Allocated during setup |

---

# Route Table Configuration

The private route table was updated to forward Internet-bound traffic through the NAT Gateway.

## Routes

| Destination | Target             |
| ----------- | ------------------ |
| 10.0.0.0/16 | Local              |
| 0.0.0.0/0   | webapp-nat-gateway |

This configuration allows outbound Internet access while preventing direct inbound access from the Internet.

---

# Benefits

* Private EC2 instances remain hidden from the Internet.
* Software installation and system updates are possible.
* Outbound Internet access is controlled through a managed AWS service.
* Follows common AWS production architecture.

---

# Verification

After the NAT Gateway is configured, verify the following:

* NAT Gateway status is **Available**.
* The private route table contains:

  * `10.0.0.0/16 → Local`
  * `0.0.0.0/0 → webapp-nat-gateway`
* The private subnet is associated with `private-rt`.

Later in the project, confirm outbound Internet connectivity from the private EC2 instance by running:

```bash
sudo apt update
```

The command should complete successfully.

---

# Screenshots

Store the following screenshots in:

```text
screenshots/phase-3.5-nat/
```

Required screenshots:

* `01-elastic-ip.png`
* `02-nat-gateway.png`
* `03-private-route-table.png`
* `04-vpc-resource-map.png`

---

# Best Practices

* Deploy the NAT Gateway in a public subnet.
* Associate an Elastic IP with the NAT Gateway.
* Route only private subnet Internet traffic through the NAT Gateway.
* Never assign a public IP address to the database server.
* Delete the NAT Gateway and release the Elastic IP after completing the project if they are no longer needed to avoid unnecessary AWS charges.

---

# Troubleshooting

| Problem                      | Possible Cause                                 | Solution                                                                  |
| ---------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------- |
| NAT Gateway stuck in Pending | Resource creation still in progress            | Wait a few minutes and refresh the console.                               |
| `apt update` fails           | Missing route to NAT Gateway                   | Verify the private route table contains `0.0.0.0/0 → webapp-nat-gateway`. |
| No Internet from private EC2 | Wrong subnet association                       | Ensure the private subnet is associated with `private-rt`.                |
| NAT Gateway unavailable      | Elastic IP not attached or configuration issue | Verify the Elastic IP association and NAT Gateway status.                 |

---

# Conclusion

The NAT Gateway enables secure outbound Internet connectivity for instances in the private subnet without exposing them to inbound Internet traffic. This design follows AWS networking best practices by separating public and private resources while maintaining functionality required for software installation, updates, and package management.

