# 🔐 Website Security Monitoring with Splunk
### A Complete Hands-On Cybersecurity Project

![Splunk](https://img.shields.io/badge/Splunk-10.x-green) ![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-orange) ![DigitalOcean](https://img.shields.io/badge/DigitalOcean-Droplet-blue) ![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📖 Project Overview

This project demonstrates how to build a **real-time website security monitoring system** using Splunk Enterprise. It covers setting up a cloud-hosted web server, installing and configuring Splunk on a local machine, forwarding logs via a reverse SSH tunnel, building a security dashboard, creating automated alerts, and performing penetration testing to validate detections.

**What you will learn:**
- Setting up a Linux web server on DigitalOcean
- Installing and configuring Apache web server
- Installing Splunk Enterprise on Ubuntu
- Setting up a Splunk Universal Forwarder
- Creating a reverse SSH tunnel for log forwarding
- Writing SPL (Splunk Processing Language) queries
- Building a real-time security dashboard
- Configuring automated security alerts
- Performing basic penetration testing on your own infrastructure

---

## 🗺️ Architecture

```
┌─────────────────────────────────┐         ┌──────────────────────────────────┐
│   DigitalOcean Droplet          │         │   Local Ubuntu Laptop            │
│   (1GB RAM / 25GB Disk)         │         │                                  │
│                                 │         │   ┌──────────────────────────┐   │
│   ┌─────────────────────────┐   │         │   │   Splunk Enterprise      │   │
│   │   Apache Web Server     │   │         │   │   http://localhost:8000  │   │
│   │   Your Website          │   │         │   │                          │   │
│   └─────────────────────────┘   │         │   │   - Security Dashboard   │   │
│              │                  │         │   │   - Triggered Alerts     │   │
│   ┌─────────────────────────┐   │  Logs   │   │   - SPL Searches         │   │
│   │  Universal Forwarder    │───┼────────▶│   └──────────────────────────┘   │
│   │  (Port 9997)            │   │         │                                  │
│   └─────────────────────────┘   │         │   Reverse SSH Tunnel             │
│              │                  │         │   (autossh - persistent)         │
│   Logs Monitored:               │         │                                  │
│   - /var/log/apache2/access.log │         └──────────────────────────────────┘
│   - /var/log/apache2/error.log  │
│   - /var/log/auth.log           │
│   - /var/log/syslog             │
└─────────────────────────────────┘
```

---

## 📋 Prerequisites

| Requirement | Details |
|---|---|
| DigitalOcean account | Free trial available at digitalocean.com |
| Ubuntu Droplet | 1GB RAM / 25GB Disk (basic droplet) |
| Local Ubuntu machine | 4GB+ RAM recommended for Splunk |
| Splunk account | Free at splunk.com |
| Basic Linux knowledge | SSH, terminal commands |

---

## 📁 Project Structure

```
splunk-website-monitoring/
├── README.md                    ← This file
├── docs/
│   ├── 01-droplet-setup.md
│   ├── 02-splunk-install.md
│   ├── 03-ssh-tunnel.md
│   ├── 04-universal-forwarder.md
│   ├── 05-dashboard.md
│   └── 06-penetration-testing.md
├── splunk/
│   ├── dashboards/
│   │   └── website-security-monitor.xml
│   ├── alerts/
│   │   ├── port-scan-detected.spl
│   │   ├── brute-force-ssh.spl
│   │   ├── high-http-error-rate.spl
│   │   └── web-scanner-detected.spl
│   └── searches/
│       └── useful-spl-queries.spl
└── screenshots/
    └── (add your dashboard screenshots here)
```

---

## 🚀 PHASE 1 — DigitalOcean Droplet Setup

### 1.1 Create Your Droplet

1. Log in to [digitalocean.com](https://digitalocean.com)
2. Click **Create** → **Droplets**
3. Choose:
   - **Image:** Ubuntu 24.04 LTS
   - **Plan:** Basic → Regular → $6/month (1GB RAM / 25GB Disk)
   - **Region:** Closest to you
   - **Authentication:** Password (set a strong root password)
4. Click **Create Droplet**

Note your droplet's IP address from the dashboard — referred to as `YOUR_DROPLET_IP` throughout this guide.

---

### 1.2 Connect to Your Droplet

```bash
ssh root@YOUR_DROPLET_IP
# Enter your root password when prompted
```

---

### 1.3 Update the System

```bash
sudo apt update && sudo apt upgrade -y
```

---

### 1.4 Install Apache Web Server

```bash
sudo apt install apache2 -y
sudo systemctl enable apache2
sudo systemctl start apache2
```

Verify Apache is running:
```bash
sudo systemctl status apache2
```

You should see `Active: active (running)`.

Open your browser and visit `http://YOUR_DROPLET_IP` — you should see the Apache default page.

---

### 1.5 Open Required Firewall Ports on Droplet

```bash
sudo ufw allow 22/tcp    # SSH
sudo ufw allow 80/tcp    # HTTP
sudo ufw allow 443/tcp   # HTTPS
sudo ufw enable
sudo ufw status
```

Also open these ports in the **DigitalOcean dashboard** under Networking → Firewalls.

---

## 🖥️ PHASE 2 — Install Splunk Enterprise on Local Ubuntu Laptop

> Splunk Enterprise requires significant resources (4GB+ RAM). Running it on the local machine instead of the droplet prevents resource conflicts with the web server.

### 2.1 Create a Splunk Account

Go to [splunk.com](https://splunk.com) → click **Free Splunk** → create a free account.

The free license allows **500MB/day** of log indexing — more than enough for a personal project.

---

### 2.2 Download Splunk Enterprise

```bash
cd ~/Downloads

wget -O splunk.deb "https://download.splunk.com/products/splunk/releases/10.2.2/linux/splunk-10.2.2-linux-amd64.deb"
```

> Always get the latest `.deb` download link from your Splunk account portal at splunk.com/download

---

### 2.3 Install Splunk

```bash
sudo dpkg -i ~/Downloads/splunk.deb
```

---

### 2.4 Start Splunk and Accept License

```bash
sudo /opt/splunk/bin/splunk start --accept-license --run-as-root
```

You will be prompted to create an **admin username and password** — remember these credentials.

---

### 2.5 Enable Splunk on Boot

```bash
sudo /opt/splunk/bin/splunk enable boot-start --run-as-root
```

---

### 2.6 Enable Receiving Port 9997

This is the port that will receive forwarded logs from the droplet:

```bash
sudo /opt/splunk/bin/splunk enable listen 9997 -auth admin:YOUR_SPLUNK_PASSWORD --run-as-root
```

---

### 2.7 Access Splunk Web UI

Open your browser and navigate to:
```
http://localhost:8000
```

Log in with the admin credentials you created. You should see the Splunk home screen.

---

## 🔒 PHASE 3 — Set Up Reverse SSH Tunnel

Since the local laptop is behind a home router (private IP, no static public IP), a **reverse SSH tunnel** is used. The laptop initiates the connection to the droplet, and the tunnel allows the Universal Forwarder on the droplet to send logs back through it.

```
Laptop ──── SSH tunnel ────▶ Droplet
                    ◀──── Logs flow back through tunnel ────
```

---

### 3.1 Install OpenSSH Server on Laptop

```bash
sudo apt install openssh-server -y
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl status ssh
```

Confirm you see `Active: active (running)`.

---

### 3.2 Generate SSH Key on Laptop

```bash
ssh-keygen -t rsa -b 4096
# Press Enter for all prompts — no passphrase needed for automation
```

---

### 3.3 Copy Laptop's SSH Key to Droplet

```bash
ssh-copy-id root@YOUR_DROPLET_IP
# Enter your droplet root password when prompted
```

Test passwordless login:
```bash
ssh root@YOUR_DROPLET_IP
# Should log in without asking for a password
exit
```

---

### 3.4 Install autossh on Laptop

`autossh` keeps the tunnel alive automatically and restarts it if it drops:

```bash
sudo apt install autossh -y
```

---

### 3.5 Create a Persistent Tunnel Service

```bash
sudo nano /etc/systemd/system/splunk-tunnel.service
```

Paste the following (replace `YOUR_LAPTOP_USERNAME` and `YOUR_DROPLET_IP`):

```ini
[Unit]
Description=Splunk Reverse SSH Tunnel
After=network.target

[Service]
User=YOUR_LAPTOP_USERNAME
ExecStart=/usr/bin/autossh -M 0 -N \
  -o "ServerAliveInterval 30" \
  -o "ServerAliveCountMax 3" \
  -o "StrictHostKeyChecking=no" \
  -R 9997:localhost:9997 \
  root@YOUR_DROPLET_IP
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Save with `Ctrl+X` → `Y` → `Enter`.

---

### 3.6 Start and Enable the Tunnel Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable splunk-tunnel
sudo systemctl start splunk-tunnel
sudo systemctl status splunk-tunnel
```

You should see `Active: active (running)`.

---

### 3.7 Verify Tunnel is Working on the Droplet

```bash
# Run this on your DROPLET
ss -tlnp | grep 9997
```

Expected output:
```
LISTEN 0  128  127.0.0.1:9997  0.0.0.0:*  users:(("sshd",...))
LISTEN 0  128      [::1]:9997     [::]:*  users:(("sshd",...))
```

This confirms port 9997 is listening on the droplet, ready to receive log data and forward it through the tunnel to Splunk on your laptop.

---

## 📦 PHASE 4 — Install Universal Forwarder on Droplet

The Universal Forwarder is a lightweight agent (~100MB RAM) that collects logs and forwards them to Splunk. It runs on the droplet without impacting web server performance.

### 4.1 Download the Universal Forwarder

```bash
# Run on your DROPLET
cd /tmp

wget -O splunkforwarder.deb "https://download.splunk.com/products/universalforwarder/releases/9.3.2/linux/splunkforwarder-9.3.2-linux-amd64.deb"
```

> Get the latest link from splunk.com/en_us/download/universal-forwarder.html

---

### 4.2 Install the Forwarder

```bash
sudo dpkg -i /tmp/splunkforwarder.deb
```

---

### 4.3 Start and Accept License

```bash
sudo /opt/splunkforwarder/bin/splunk start --accept-license --answer-yes
```

Set a username and password for the forwarder when prompted.

---

### 4.4 Enable on Boot

```bash
sudo /opt/splunkforwarder/bin/splunk stop
sudo /opt/splunkforwarder/bin/splunk enable boot-start -user root --answer-yes
sudo /opt/splunkforwarder/bin/splunk start
```

---

### 4.5 Point Forwarder to Splunk via the Tunnel

Since the tunnel makes Splunk available on `localhost:9997` of the droplet:

```bash
sudo /opt/splunkforwarder/bin/splunk add forward-server 127.0.0.1:9997 \
  -auth admin:YOUR_FORWARDER_PASSWORD
```

Expected output: `Added forwarding to: 127.0.0.1:9997`

---

### 4.6 Add Log Inputs

Tell the forwarder which log files to monitor:

```bash
# Apache access logs — web traffic
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/apache2/access.log \
  -index main -sourcetype access_combined \
  -auth admin:YOUR_FORWARDER_PASSWORD

# Apache error logs
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/apache2/error.log \
  -index main -sourcetype apache_error \
  -auth admin:YOUR_FORWARDER_PASSWORD

# Auth logs — SSH logins, sudo activity
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/auth.log \
  -index main -sourcetype linux_secure \
  -auth admin:YOUR_FORWARDER_PASSWORD

# System logs
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/syslog \
  -index main -sourcetype syslog \
  -auth admin:YOUR_FORWARDER_PASSWORD
```

> **Important:** Use `access_combined` (not `apache_access`) for Apache logs. Splunk natively understands `access_combined` format and will automatically extract fields like `clientip`, `uri`, `status`, and `bytes`.

---

### 4.7 Restart Forwarder and Verify

```bash
sudo /opt/splunkforwarder/bin/splunk restart -auth admin:YOUR_FORWARDER_PASSWORD

# Verify all 4 monitors are configured
sudo /opt/splunkforwarder/bin/splunk list monitor -auth admin:YOUR_FORWARDER_PASSWORD
```

---

### 4.8 Verify Logs Are Flowing in Splunk

Generate some test traffic on the droplet:
```bash
curl http://localhost
curl http://localhost/test
curl http://localhost/admin
curl http://localhost/nonexistentpage
```

Then in **Splunk UI → Search & Reporting**, run:
```spl
index=main
```

Set time range to **Last 15 minutes**. You should see events appearing. 🎉

---

## 📊 PHASE 5 — Build the Security Dashboard

### 5.1 Create the Dashboard

1. In Splunk UI, go to **Dashboards**
2. Click **Create New Dashboard**
3. Name: `Website Security Monitor`
4. Select **Classic Dashboard** → **Create**

---

### 5.2 Enable Auto-Refresh

1. Click **Edit** on the dashboard
2. Click the **`< >`** (Source) button to open the XML editor
3. Change the first line from:
```xml
<dashboard version="1.1" theme="dark">
```
to:
```xml
<dashboard version="1.1" theme="dark" refresh="300">
```
4. Click **Save** (300 = 300 seconds = 5 minutes)

---

### 5.3 Dashboard Panels

Add each panel via **Add Panel → New → [Visualization Type]** and paste the SPL query.

---

#### Panel 1 — Traffic Over Time
**Visualization:** Line Chart
```spl
index=main sourcetype=access_combined
| timechart count span=1h as "Requests"
```

---

#### Panel 2 — HTTP Error Rates
**Visualization:** Line Chart
```spl
index=main sourcetype=access_combined
| eval status_class=case(
    status>=500, "5xx Server Error",
    status>=400, "4xx Client Error",
    status>=300, "3xx Redirect",
    status>=200, "2xx Success")
| timechart count by status_class span=1h
```

---

#### Panel 3 — Top Visiting IPs
**Visualization:** Bar Chart
```spl
index=main sourcetype=access_combined
| stats count as "Requests" by clientip
| sort -Requests
| head 10
```

---

#### Panel 4 — HTTP Status Breakdown
**Visualization:** Pie Chart
```spl
index=main sourcetype=access_combined
| stats count by status
| sort -count
```

---

#### Panel 5 — Top Requested URLs
**Visualization:** Statistics Table
```spl
index=main sourcetype=access_combined
| stats count as Hits by uri
| sort -Hits
| head 10
```

---

#### Panel 6 — Port Scan / Scanner Detection
**Visualization:** Statistics Table
```spl
index=main sourcetype=access_combined
| bucket _time span=1m
| stats dc(uri) as unique_urls count as requests by _time, clientip
| where unique_urls > 10 OR requests > 50
| eval threat=case(
    unique_urls > 20, "Likely Nmap/Scanner",
    unique_urls > 10, "Possible Scanner",
    requests > 50, "High Request Rate")
| table _time, clientip, requests, unique_urls, threat
| sort -requests
```

---

#### Panel 7 — Failed SSH Login Attempts
**Visualization:** Statistics Table
```spl
index=main sourcetype=linux_secure "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count as "Failed Attempts" by src_ip
| sort -"Failed Attempts"
| eval threat=case(
    'Failed Attempts' > 20, "Brute Force",
    'Failed Attempts' > 10, "Suspicious",
    'Failed Attempts' > 3, "Watch")
| table src_ip, "Failed Attempts", threat
```

---

## 🚨 PHASE 6 — Configure Security Alerts

For each alert: run the search in **Search & Reporting** → click **Save As → Alert**

---

### Alert 1 — Port Scan Detected

```spl
index=main sourcetype=access_combined
| bucket _time span=1m
| stats dc(uri) as unique_urls by _time, clientip
| where unique_urls > 10
```

| Setting | Value |
|---|---|
| Alert type | Scheduled |
| Cron expression | `*/5 * * * *` |
| Time range | Last 15 minutes |
| Trigger when | Number of Results > 0 |
| Severity | High |
| Action | Add to Triggered Alerts |

---

### Alert 2 — Brute Force SSH Detected

```spl
index=main sourcetype=linux_secure "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip
| where count > 5
```

| Setting | Value |
|---|---|
| Alert type | Scheduled |
| Cron expression | `*/5 * * * *` |
| Time range | Last 15 minutes |
| Trigger when | Number of Results > 0 |
| Severity | Critical |
| Action | Add to Triggered Alerts |

---

### Alert 3 — High HTTP Error Rate

```spl
index=main sourcetype=access_combined status>=400
| stats count as errors
| where errors > 20
```

| Setting | Value |
|---|---|
| Alert type | Scheduled |
| Cron expression | `*/5 * * * *` |
| Time range | Last 15 minutes |
| Trigger when | Number of Results > 0 |
| Severity | Medium |
| Action | Add to Triggered Alerts |

---

### Alert 4 — Web Scanner Tool Detected

```spl
index=main sourcetype=access_combined
| rex field=_raw "\"(?<user_agent>[^\"]+)\"$"
| search user_agent IN ("*nikto*", "*sqlmap*", "*masscan*", "*nmap*", "*zgrab*", "*python-requests*", "*go-http*")
| stats count by clientip, user_agent
```

| Setting | Value |
|---|---|
| Alert type | Scheduled |
| Cron expression | `*/5 * * * *` |
| Time range | Last 15 minutes |
| Trigger when | Number of Results > 0 |
| Severity | High |
| Action | Add to Triggered Alerts |

---

**View triggered alerts:** Go to **Activity → Triggered Alerts** in the top Splunk navigation.

---

## 🔍 PHASE 7 — Penetration Testing & Validation

> ⚠️ **Legal disclaimer:** Only perform these tests against systems you own or have explicit written permission to test. These tests are performed against a personal DigitalOcean droplet for learning purposes only.

---

### 7.1 Install Penetration Testing Tools

```bash
# On your local laptop
sudo apt install nmap nikto curl sshpass -y
```

---

### 7.2 Attack 1 — Nmap Port Scan

```bash
# Basic scan
nmap YOUR_DROPLET_IP

# Service version detection
nmap -sV YOUR_DROPLET_IP

# Aggressive scan
nmap -A YOUR_DROPLET_IP
```

**Expected detection:** Port Scan Detected alert

---

### 7.3 Attack 2 — HTTP Directory Brute Force

```bash
for i in admin login wp-admin phpmyadmin .env config backup test shell uploads .git; do
  curl -s -o /dev/null -w "%{http_code} /$i\n" http://YOUR_DROPLET_IP/$i
done
```

**Expected detection:** Port Scan Detected alert (many unique URIs from one IP)

---

### 7.4 Attack 3 — Nikto Web Vulnerability Scan

```bash
nikto -h http://YOUR_DROPLET_IP
```

Nikto checks for outdated software, misconfigurations, and common vulnerabilities. Its user agent is automatically flagged by the Web Scanner Tool Detected alert.

**Expected detection:** Web Scanner Tool Detected alert

---

### 7.5 Attack 4 — SSH Brute Force Simulation

```bash
for i in {1..20}; do
  sshpass -p wrongpassword ssh -o StrictHostKeyChecking=no \
    -o ConnectTimeout=3 root@YOUR_DROPLET_IP 2>/dev/null
  echo "Attempt $i complete"
done
```

**Expected detection:** Brute Force SSH Detected alert

---

### 7.6 Attack 5 — HTTP Flood

```bash
for i in {1..100}; do
  curl -s -o /dev/null \
    http://YOUR_DROPLET_IP/$(cat /dev/urandom | tr -dc 'a-z' | head -c 8)
done
```

**Expected detection:** High HTTP Error Rate alert + Port Scan Detected alert

---

### 7.7 Validate Detections in Splunk

After running all attacks, verify with these SPL queries:

**See all attack traffic:**
```spl
index=main sourcetype=access_combined
| stats count as requests, dc(uri) as unique_urls by clientip
| sort -requests
```

**Confirm scanner detection:**
```spl
index=main sourcetype=access_combined
| bucket _time span=1m
| stats dc(uri) as unique_urls count as requests by _time, clientip
| where unique_urls > 10 OR requests > 50
| eval threat=case(
    unique_urls > 20, "Likely Scanner",
    unique_urls > 10, "Possible Scanner",
    requests > 50, "High Request Rate")
| table _time, clientip, requests, unique_urls, threat
```

**Confirm Nikto was detected:**
```spl
index=main sourcetype=access_combined
| rex field=_raw "\"(?<user_agent>[^\"]+)\"$"
| search user_agent="*nikto*" OR user_agent="*nmap*"
| table _time, clientip, uri, user_agent
```

**Confirm SSH brute force was detected:**
```spl
index=main sourcetype=linux_secure "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip
| sort -count
```

---

## 🛠️ Useful SPL Queries Reference

```spl
-- All web traffic
index=main sourcetype=access_combined
| table _time, clientip, uri, status, bytes

-- Traffic by country (requires GeoIP lookup)
index=main sourcetype=access_combined
| iplocation clientip
| stats count by Country
| sort -count

-- Slowest response times
index=main sourcetype=access_combined
| stats avg(time_taken) as avg_response by uri
| sort -avg_response
| head 10

-- Most common user agents
index=main sourcetype=access_combined
| top limit=10 useragent

-- Real-time event stream
index=main (sourcetype=access_combined OR sourcetype=linux_secure)
| table _time, clientip, uri, status, _raw
| sort -_time
```

---

## 🗂️ Quick Reference — Common Commands

| Task | Command |
|---|---|
| Start Splunk (laptop) | `sudo /opt/splunk/bin/splunk start --run-as-root` |
| Stop Splunk (laptop) | `sudo /opt/splunk/bin/splunk stop --run-as-root` |
| Restart Splunk (laptop) | `sudo /opt/splunk/bin/splunk restart --run-as-root` |
| Start forwarder (droplet) | `sudo /opt/splunkforwarder/bin/splunk start` |
| Stop forwarder (droplet) | `sudo /opt/splunkforwarder/bin/splunk stop` |
| Check tunnel status | `sudo systemctl status splunk-tunnel` |
| Restart tunnel | `sudo systemctl restart splunk-tunnel` |
| Check forwarder logs | `tail -f /opt/splunkforwarder/var/log/splunk/splunkd.log` |
| List monitored files | `sudo /opt/splunkforwarder/bin/splunk list monitor` |
| Verify port 9997 on droplet | `ss -tlnp \| grep 9997` |

---

## 🔧 Troubleshooting

### Logs not appearing in Splunk

1. Check tunnel is active: `sudo systemctl status splunk-tunnel`
2. Check port 9997 on droplet: `ss -tlnp | grep 9997`
3. Check forwarder logs: `tail -50 /opt/splunkforwarder/var/log/splunk/splunkd.log | grep -i "error\|connect"`
4. Verify Splunk is listening: `sudo /opt/splunk/bin/splunk list inputstatus --run-as-root`

### Fields not extracting (clientip, uri, status empty)

Make sure you used `sourcetype=access_combined` (not `apache_access`) when adding the Apache access log monitor. If you used the wrong sourcetype, remove and re-add:

```bash
sudo /opt/splunkforwarder/bin/splunk remove monitor /var/log/apache2/access.log \
  -auth admin:YOUR_PASSWORD

sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/apache2/access.log \
  -index main -sourcetype access_combined \
  -auth admin:YOUR_PASSWORD
```

### Tunnel keeps dropping

If your home IP changes (dynamic IP), restart the tunnel:
```bash
sudo systemctl restart splunk-tunnel
```

For a permanent fix, set up a free DDNS service like [DuckDNS](https://duckdns.org) so your laptop always has a consistent hostname.

### Forwarder quarantining connections

If you see `Applying quarantine to ip=127.0.0.1 port=9997` in the forwarder logs, it means Splunk is not listening on port 9997 yet. Run:

```bash
sudo /opt/splunk/bin/splunk enable listen 9997 -auth admin:YOUR_PASSWORD --run-as-root
sudo systemctl restart splunk-tunnel
```

---

## 🚀 Next Steps & Further Learning

Once this setup is complete, consider extending the project with:

- **GeoIP Dashboard** — Visualize attack origins on a world map using Splunk's `iplocation` command
- **Splunk Security Essentials App** — Free app with 100+ pre-built security detections
- **Threat Intelligence** — Correlate attacker IPs against known bad actor lists
- **Email Alerts** — Configure SMTP in Splunk to receive email notifications when alerts trigger
- **Log Retention Policy** — Set up index lifecycle management for long-term storage
- **Custom App Logs** — Forward logs from your own web application for deeper monitoring
- **MITRE ATT&CK Mapping** — Map detected behaviors to the MITRE ATT&CK framework

---

## 📚 Resources

- [Splunk Documentation](https://docs.splunk.com)
- [Splunk SPL Reference](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference)
- [Splunk Security Essentials](https://splunkbase.splunk.com/app/3435)
- [DigitalOcean Ubuntu Setup Guide](https://digitalocean.com/community/tutorials)
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [MITRE ATT&CK Framework](https://attack.mitre.org)

---

## 👤 Author

Built as a hands-on cybersecurity learning project.  
Feel free to fork, modify, and use this as a foundation for your own security monitoring setup.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

*"The best way to learn security is to practice it on your own infrastructure."*
