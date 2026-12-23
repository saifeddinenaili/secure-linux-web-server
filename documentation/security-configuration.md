# Security Configuration — Secure Linux Web Server

## 1. Introduction

This document describes the security mechanisms implemented to protect the Ubuntu Server infrastructure.

The project uses UFW, SSH hardening, Fail2Ban, and Apache security configurations.

## 2. UFW Firewall Configuration

### 2.1 Install UFW

```bash
sudo apt install ufw -y
```

### 2.2 Configure Default Policies

Deny incoming connections by default:

```bash
sudo ufw default deny incoming
```

Allow outgoing connections:

```bash
sudo ufw default allow outgoing
```

### 2.3 Allow Required Services

Allow SSH:

```bash
sudo ufw allow OpenSSH
```

Allow HTTP:

```bash
sudo ufw allow 80/tcp
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

### 2.4 Enable the Firewall

```bash
sudo ufw enable
```

Check the firewall rules:

```bash
sudo ufw status verbose
```

**Important:** Always allow SSH before enabling UFW if you administer the server remotely. Otherwise, you may lose your remote connection.

## 3. SSH Hardening

SSH provides remote administration. Its configuration should be hardened to reduce unauthorized access risks.

Open the SSH configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Recommended settings:

```text
PermitRootLogin no
MaxAuthTries 3
PubkeyAuthentication yes
```

For stronger security, SSH public-key authentication can be configured.

Before disabling password authentication, verify that key-based login works in a separate terminal session.

To validate the configuration:

```bash
sudo sshd -t
```

Restart SSH:

```bash
sudo systemctl restart ssh
```

Verify the service:

```bash
sudo systemctl status ssh
```

**Note:** Keep a working administrative session open while testing SSH changes.

## 4. Fail2Ban Installation

Fail2Ban monitors authentication logs and blocks IP addresses that generate repeated failed login attempts.

Install Fail2Ban:

```bash
sudo apt install fail2ban -y
```

Enable the service:

```bash
sudo systemctl enable --now fail2ban
```

Check its status:

```bash
sudo systemctl status fail2ban
```

## 5. Configure Fail2Ban

Create a local configuration file:

```bash
sudo nano /etc/fail2ban/jail.local
```

Example configuration:

```ini
[DEFAULT]
bantime = 10m
findtime = 10m
maxretry = 5

[sshd]
enabled = true
```

Save the file and restart Fail2Ban:

```bash
sudo systemctl restart fail2ban
```

Check the SSH jail:

```bash
sudo fail2ban-client status sshd
```

Display all active jails:

```bash
sudo fail2ban-client status
```

## 6. Apache Security Configuration

Apache can be hardened by hiding unnecessary server information and disabling directory listings.

Create a security configuration file:

```bash
sudo nano /etc/apache2/conf-available/security-hardening.conf
```

Add:

```apache
ServerTokens Prod
ServerSignature Off
```

Enable the configuration:

```bash
sudo a2enconf security-hardening
```

Disable directory listing in the relevant Apache directory configuration by removing the `Indexes` option where appropriate.

Check the Apache configuration:

```bash
sudo apache2ctl configtest
```

Reload Apache:

```bash
sudo systemctl reload apache2
```

## 7. HTTPS Configuration

HTTPS encrypts communication between the client and the web server using TLS.

For a laboratory environment, a self-signed certificate can be generated:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/ssl/private/apache-selfsigned.key \
-out /etc/ssl/certs/apache-selfsigned.crt
```

Enable the SSL module:

```bash
sudo a2enmod ssl
```

Enable the default SSL site:

```bash
sudo a2ensite default-ssl
```

Allow HTTPS through the firewall:

```bash
sudo ufw allow 443/tcp
```

Check and reload Apache:

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

Test using:

```text
https://YOUR_SERVER_IP
```

A browser warning is expected with a self-signed certificate because it is not issued by a publicly trusted certificate authority.

## 8. Security Verification

Use the following commands to verify the main security services:

```bash
sudo ufw status verbose
```

```bash
sudo fail2ban-client status
```

```bash
sudo fail2ban-client status sshd
```

```bash
sudo sshd -t
```

```bash
sudo apache2ctl configtest
```

## 9. Security Results

The implemented security measures provide:

- Network traffic filtering through UFW.
- More secure remote administration through SSH hardening.
- Automatic temporary IP blocking through Fail2Ban.
- Reduced disclosure of Apache server information.
- Encrypted HTTPS communication.

These measures help reduce common security risks in a Linux web server environment.
