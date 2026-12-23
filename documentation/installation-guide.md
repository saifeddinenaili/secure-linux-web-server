# Installation Guide — Secure Linux Web Server

## 1. Introduction

This document explains the installation and initial configuration of the Ubuntu Server environment used in the Secure Linux Web Server project.

The server is deployed in a virtual machine using VMware Workstation.

## 2. Environment Requirements

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation |
| Operating System | Ubuntu Server |
| RAM | 2–4 GB |
| CPU | 2 virtual processors |
| Storage | 25 GB |
| Network | NAT or Bridged |

*Adjust these values to match your actual virtual machine.*

## 3. Ubuntu Server Installation

1. Download the Ubuntu Server ISO from the official Ubuntu website.
2. Create a new virtual machine in VMware.
3. Attach the Ubuntu Server ISO.
4. Start the virtual machine.
5. Follow the installation wizard.
6. Create a user account and password.
7. Enable OpenSSH Server during installation if required.
8. Complete the installation and reboot.

## 4. Update the System

After logging in, update the package lists:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade -y
```

## 5. Identify the Server IP Address

Execute:

```bash
hostname -I
```

Record the server IP address:

```text
Server IP: [YOUR_SERVER_IP]
```

This address will be used to access the website and monitoring services.

## 6. Install and Configure Apache

Install Apache:

```bash
sudo apt install apache2 -y
```

Start Apache:

```bash
sudo systemctl start apache2
```

Enable automatic startup:

```bash
sudo systemctl enable apache2
```

Verify the service:

```bash
sudo systemctl status apache2
```

Open a browser on the host machine and visit:

```text
http://YOUR_SERVER_IP
```

The default Apache page should appear.

## 7. Deploy the Project Website

Create or edit the website file:

```bash
sudo nano /var/www/html/index.html
```

Insert the project website HTML code.

Save the file and reload Apache:

```bash
sudo systemctl reload apache2
```

Access the website:

```text
http://YOUR_SERVER_IP
```

## 8. Install and Configure SSH

Install OpenSSH Server if it is not already installed:

```bash
sudo apt install openssh-server -y
```

Enable and start SSH:

```bash
sudo systemctl enable --now ssh
```

Check its status:

```bash
sudo systemctl status ssh
```

From a Windows terminal, connect using:

```bash
ssh USERNAME@YOUR_SERVER_IP
```

Replace `USERNAME` with your actual Ubuntu username.

## 9. Verify the Installation

Run the following commands:

```bash
sudo systemctl status apache2
sudo systemctl status ssh
hostname -I
```

Verify that the website is accessible from a browser and that remote SSH access works.

## 10. Result

At this stage, the Ubuntu Server is installed and accessible through SSH. Apache is running and hosting the project website.

The next stage is to implement firewall rules, SSH hardening, Fail2Ban, and Apache security settings.
