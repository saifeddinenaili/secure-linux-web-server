# Monitoring Guide — Secure Linux Web Server

## 1. Introduction

Monitoring is an important part of server administration. It helps administrators understand system performance, detect abnormal activity, and analyze web traffic.

This project uses two monitoring tools:

- Netdata: Real-time system monitoring.
- GoAccess: Apache access log analysis.

## 2. Netdata Installation

Netdata provides a web-based dashboard for monitoring system resources.

### 2.1 Install Required Tools

```bash
sudo apt update
sudo apt install curl wget -y
```

### 2.2 Download the Official Installer

```bash
wget -O /tmp/netdata-kickstart.sh https://get.netdata.cloud/kickstart.sh
```

### 2.3 Install Netdata

```bash
sudo sh /tmp/netdata-kickstart.sh --stable-channel
```

Follow the installation instructions.

### 2.4 Verify Netdata

Check the service:

```bash
sudo systemctl status netdata
```

Enable it at startup:

```bash
sudo systemctl enable --now netdata
```

Check whether the dashboard port is listening:

```bash
sudo ss -tulnp | grep 19999
```

Test the local API:

```bash
curl http://localhost:19999/api/v1/info
```

### 2.5 Access the Netdata Dashboard

From a browser, visit:

```text
http://YOUR_SERVER_IP:19999
```

The dashboard provides information about:

- CPU utilization.
- Memory usage.
- Disk activity.
- Network traffic.
- System load.
- Running processes.

### 2.6 Restrict Network Access

For a laboratory environment, restrict access to the trusted management network.

Example for a VMware NAT subnet:

```bash
sudo ufw allow from 192.168.159.0/24 to any port 19999 proto tcp
```

Replace the example subnet with your actual trusted network.

Do not expose the Netdata dashboard publicly without appropriate access controls.

## 3. GoAccess Installation

GoAccess analyzes web server access logs and generates visual reports.

Install GoAccess:

```bash
sudo apt update
sudo apt install goaccess -y
```

Verify the installation:

```bash
goaccess --version
```

## 4. Analyze Apache Access Logs

Apache normally stores access logs at:

```text
/var/log/apache2/access.log
```

Generate an HTML report:

```bash
sudo goaccess /var/log/apache2/access.log \
-o /tmp/goaccess-report.html \
--log-format=COMBINED
```

The report contains information about:

- Visitors and requests.
- Requested URLs.
- HTTP status codes.
- Referrers.
- User agents.
- Frequently accessed resources.

## 5. Open the GoAccess Report

For a quick local test, you can serve the report using a temporary HTTP server:

```bash
cd /tmp
python3 -m http.server 8080 --bind 127.0.0.1
```

On the server itself, open:

```text
http://127.0.0.1:8080/goaccess-report.html
```

Alternatively, transfer the report securely to your computer and open it locally.

Do not publish real server logs or visitor information in a public repository.

## 6. Generate an Updated Report

Whenever you want to refresh the report, run:

```bash
sudo goaccess /var/log/apache2/access.log \
-o /tmp/goaccess-report.html \
--log-format=COMBINED
```

The generated HTML report reflects the access log contents at the time it is created.

## 7. Verify Monitoring Services

Check Netdata:

```bash
sudo systemctl status netdata
```

Check the dashboard port:

```bash
sudo ss -tulnp | grep 19999
```

Check GoAccess:

```bash
goaccess --version
```

Check that Apache is generating logs:

```bash
sudo tail -n 20 /var/log/apache2/access.log
```

## 8. Monitoring Results

Netdata provides real-time visibility into server resource usage.

GoAccess provides an overview of website traffic and HTTP activity through Apache access logs.

Together, these tools help administrators monitor infrastructure performance and understand web server activity.
