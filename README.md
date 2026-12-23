# 🔐 Secure & Monitored Linux Web Server

A practical Linux system administration and cybersecurity project focused on deploying, securing, and monitoring a web server using **Ubuntu Server**.

The project combines web hosting, secure remote administration, firewall management, intrusion prevention, system monitoring, and web traffic analysis in a virtualized environment.

---

## 📌 Project Overview

The main objective of this project is to build a secure and monitored Linux web server while applying essential system administration and cybersecurity practices.

The server hosts a responsive static website through Apache HTTP Server and integrates several security and monitoring tools to improve protection, visibility, and administration.

The project demonstrates how different Linux services and security mechanisms work together to protect and manage a web server.

## 🎯 Objectives

- Deploy and configure an Ubuntu Server environment.
- Install and manage Apache HTTP Server.
- Host a custom HTML/CSS website.
- Enable secure remote administration using SSH.
- Configure UFW firewall rules to control network access.
- Implement Fail2Ban to protect against repeated authentication failures.
- Monitor system resources and performance using Netdata.
- Analyze Apache access logs using GoAccess.
- Apply basic Linux server hardening practices.
- Document the deployment, configuration, and testing procedures.

---

## 🏗️ Architecture

The project uses a virtualized Linux server environment.

```text
                 Windows Host
                      |
               VMware Workstation
                      |
                Ubuntu Server
                      |
          +-----------+-----------+
          |           |           |
       Apache       SSH         UFW
       Web Server   Remote      Firewall
          |          Access        |
          |                         |
      HTML/CSS                 Network Rules
       Website
          |
    +-----+----------------+
    |                      |
  Fail2Ban               Monitoring
  Intrusion              and Analysis
  Prevention                 |
                        +----+----+
                        |         |
                      Netdata  GoAccess
                      System    Apache Log
                      Metrics   Analysis
```

### Environment

| Component             | Technology         |
| --------------------- | ------------------ |
| Operating System      | Ubuntu Server      |
| Virtualization        | VMware Workstation |
| Web Server            | Apache HTTP Server |
| Website               | HTML5, CSS3        |
| Remote Administration | OpenSSH            |
| Firewall              | UFW                |
| Intrusion Prevention  | Fail2Ban           |
| System Monitoring     | Netdata            |
| Log Analysis          | GoAccess           |

---

## 🛠️ Technologies & Tools

| Technology         | Purpose                             |
| ------------------ | ----------------------------------- |
| Ubuntu Server      | Main server operating system        |
| Apache             | Hosting the website                 |
| OpenSSH            | Secure remote administration        |
| UFW                | Firewall and network access control |
| Fail2Ban           | Automatic and manual IP banning     |
| Netdata            | Real-time system monitoring         |
| GoAccess           | Web traffic and access log analysis |
| HTML5 / CSS3       | Website development                 |
| VMware Workstation | Virtual machine environment         |

---

## 🔒 Security Implementation

### 1. SSH – Secure Remote Administration

SSH provides encrypted remote access to the Ubuntu Server.

Security configuration includes:

- SSH service management.
- Remote administration from a client machine.
- SSH configuration hardening.
- Controlled access to the server.

### 2. UFW – Firewall Configuration

UFW is used to manage incoming network traffic and restrict access to unnecessary services.

Example firewall rules:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing

sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

sudo ufw enable
sudo ufw status verbose
```

Only enable the ports required by the services configured on the server. Restrict administrative and monitoring ports to trusted networks where possible.

### 3. Fail2Ban – Intrusion Prevention

Fail2Ban monitors authentication logs and protects services against repeated failed login attempts.

Features:

- Detects repeated failed SSH authentication attempts.
- Automatically bans suspicious IP addresses.
- Allows administrators to manually ban or unban IP addresses.
- Provides information about active jails and banned addresses.

Useful commands:

```bash
sudo fail2ban-client status
sudo fail2ban-client status sshd

# Manually ban an IP
sudo fail2ban-client set sshd banip IP_ADDRESS

# Unban an IP
sudo fail2ban-client set sshd unbanip IP_ADDRESS
```

---

## 🌐 Web Server Implementation

### Apache HTTP Server

Apache is configured to host a custom static website.

The website is developed using HTML5 and CSS3 and presents the project, its architecture, implemented technologies, and security mechanisms.

Default website directory:

```text
/var/www/html/
```

Main website file:

```text
/var/www/html/index.html
```

Useful commands:

```bash
sudo systemctl status apache2
sudo apache2ctl configtest
sudo systemctl restart apache2
```

### HTTPS / TLS

HTTPS can be configured to encrypt communication between the client and the web server using TLS certificates.

The certificate type and trust configuration should be documented according to the actual deployment.

---

## 📊 Monitoring & Log Analysis

### Netdata – System Monitoring

Netdata provides a monitoring dashboard for observing server performance and resource utilization.

It can be used to monitor:

- CPU usage.
- RAM utilization.
- Disk activity.
- Network traffic.
- System performance.

Default dashboard address:

```text
http://SERVER_IP:19999
```

### GoAccess – Web Traffic Analysis

GoAccess analyzes Apache access logs and generates interactive HTML reports.

It provides information about:

- Total requests.
- Visitors and hosts.
- Requested URLs.
- HTTP status codes.
- Not found pages (404).
- Browsers and operating systems.
- Bandwidth usage.

Generate a report:

```bash
sudo goaccess /var/log/apache2/access.log \
-o /var/www/html/goaccess-report.html \
--log-format=COMBINED
```

Access the generated report:

```text
http://SERVER_IP/goaccess-report.html
```

The HTML report is static and must be regenerated to include new log entries.

---

## 📁 Repository Structure

```text
secure-linux-web-server/
│
├── README.md
│
├── documentation/
│   ├── project-overview.md
│   ├── installation-guide.md
│   ├── security-configuration.md
│   └── monitoring-guide.md 
│
└── screenshots/
    ├── apache-website.png
    ├── ufw-status.png
    ├── fail2ban-status.png
    ├── fail2ban-banned-ip.png
    ├── netdata-dashboard.png
    ├── goaccess-overview.png
```

---

## 📸 Screenshots & Demonstrations

Screenshots are included to demonstrate the configuration and operation of the different services.

### Apache Web Server



### UFW Firewall



### SSH Configuration



### Fail2Ban – Intrusion Prevention



### Netdata – System Monitoring



### GoAccess – Web Traffic Analysis



### HTTPS – Secure Web Access



---

## 🧪 Testing & Verification

The following checks can be used to verify the services and security configurations.

| Test               | Command / Action                              |
| ------------------ | --------------------------------------------- |
| Apache status      | `sudo systemctl status apache2`               |
| SSH status         | `sudo systemctl status ssh`                   |
| Firewall rules     | `sudo ufw status verbose`                     |
| Fail2Ban status    | `sudo fail2ban-client status`                 |
| Fail2Ban SSH jail  | `sudo fail2ban-client status sshd`            |
| Netdata status     | `sudo systemctl status netdata`               |
| Apache access logs | `sudo tail -n 20 /var/log/apache2/access.log` |
| Apache error logs  | `sudo tail -n 20 /var/log/apache2/error.log`  |

These tests should be performed on the deployed server, and their results should be documented with screenshots.

---

## 📚 Documentation

Detailed implementation guides are available in the `documentation/` directory:

- **Project Overview:** Architecture, objectives, and technologies.
- **Installation Guide:** Step-by-step server deployment.
- **Security Configuration:** SSH, UFW, Apache security, and Fail2Ban.
- **Monitoring Guide:** Netdata setup and GoAccess log analysis.

---

## 🔮 Future Improvements

Possible extensions to this project include:

- Integrating an IDS/IPS solution such as Suricata.
- Centralizing security logs with Wazuh.
- Implementing automated server backups.
- Configuring automated security updates.
- Adding automated vulnerability scanning.
- Integrating alert notifications for suspicious activity.
- Automating server deployment and configuration with Ansible.

---

## 👨‍💻 Author

**Seifeddine Naili**

Computer Engineering Student | Networks & Systems | DevOps & Cloud | Cybersecurity

- GitHub: [@saifeddinenaili](https://github.com/saifeddinenaili)
- LinkedIn: [Seifeddine Naili](https://www.linkedin.com/in/seifeddine-naili-67758a38b/)
