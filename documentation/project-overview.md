# Secure and Monitored Linux Web Server

## 1. Project Overview

This project focuses on deploying, securing, and monitoring a Linux-based web server using Ubuntu Server.

The infrastructure uses Apache HTTP Server to host a website and several security tools to protect the server against unauthorized access and suspicious activities.

Monitoring and log analysis tools are also integrated to observe system performance and analyze web traffic.

## 2. Project Objectives

The main objectives are:

- Deploy and configure an Ubuntu Server environment.
- Install and configure Apache HTTP Server.
- Host a responsive website accessible through a web browser.
- Secure remote administration using SSH.
- Configure UFW firewall rules to control network traffic.
- Implement Fail2Ban to protect against repeated authentication failures.
- Enable HTTPS using TLS encryption.
- Monitor system resources using Netdata.
- Analyze Apache access logs using GoAccess.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Ubuntu Server | Linux server operating system |
| Apache | Web server |
| SSH | Secure remote administration |
| UFW | Firewall management |
| Fail2Ban | Intrusion prevention |
| Netdata | Real-time system monitoring |
| GoAccess | Web server log analysis |
| TLS/SSL | Encrypted HTTPS communication |
| VMware Workstation | Virtualization environment |

## 4. Project Architecture

The project is deployed in a virtual machine running Ubuntu Server.

The main components interact as follows:

1. Clients access the hosted website through a web browser.
2. UFW filters incoming network traffic.
3. Apache processes HTTP and HTTPS requests.
4. SSH provides secure remote server administration.
5. Fail2Ban monitors authentication failures and blocks suspicious IP addresses.
6. Netdata monitors system resources and performance.
7. GoAccess analyzes Apache access logs and generates traffic reports.

## 5. Security Implementation

Several security measures are implemented:

- SSH configuration hardening.
- Firewall rules restricting unnecessary network access.
- Fail2Ban protection against repeated failed login attempts.
- HTTPS encryption using TLS.
- Apache security configuration.

## 6. Monitoring and Analysis

Two tools are used:

**Netdata:** Provides real-time information about CPU, memory, disk usage, network traffic, and other system resources.

**GoAccess:** Processes Apache access logs and generates reports containing information about requests, visitors, requested pages, response codes, and traffic activity.

## 7. Testing and Validation

The following tests are performed to verify the infrastructure:

- Access the website from a client browser.
- Verify Apache service status.
- Check firewall rules.
- Verify SSH remote connectivity.
- Test Fail2Ban service and jail status.
- Access the Netdata monitoring dashboard.
- Generate a GoAccess report.
- Verify HTTPS access.

## 8. Project Outcome

The result is a functional Linux web server with a hosted website, multiple security mechanisms, and monitoring capabilities.

This project provides practical experience in Linux system administration, web server management, network security, and infrastructure monitoring.

## 9. Environment Information

Complete this section with your actual configuration.

- Operating System: Ubuntu Server 
- Virtualization Platform: VMware Workstation
- Server IP Address:192.168.159.10
- Web Server: Apache
- HTTP Port: 80
- HTTPS Port: 443
- SSH Port: 22
- Netdata Port: 19999

## 10. Author

**Project:** Secure and Monitored Linux Web Server

**Repository:** `secure-linux-web-server`

**Author:** SEIFEDDINE NAILI
