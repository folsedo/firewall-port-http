# firewall-port-http
apache-8001-config-lab/

├── README.md
├── commands/
│   └── setup_commands.sh
├── notes/
│   └── troubleshooting.md
└── screenshots/
    └── apache-8001-working.png


==================== README.md ====================

# Apache Web Server on Port 8001

## Overview
This project demonstrates configuring an Apache HTTP server to run on a non-standard port (8001) on a RHEL-based system. It includes service setup, SELinux configuration, firewall rules, and troubleshooting steps.

## Objective
Configure a web server to listen on port 8001 and ensure it is accessible through the browser.

## Technologies Used
- RHEL / CentOS Linux
- Apache (httpd)
- SELinux
- firewalld

## Setup Process

Install Apache:
dnf install httpd -y

Enable and start service:
systemctl enable --now httpd

Configure Apache port:
Edit /etc/httpd/conf/httpd.conf

Change:
Listen 80

To:
Listen 8001

Restart service:
systemctl restart httpd

Configure SELinux:
semanage port -a -t http_port_t -p tcp 8001

Configure Firewall:
firewall-cmd --add-port=8001/tcp --permanent
firewall-cmd --reload

## Verification

Check listening port:
ss -tulnp | grep httpd

Test locally:
curl http://localhost:8001

Access in browser:
http://10.1.30.54:8001

## Outcome
Apache successfully runs on port 8001 and is accessible via browser.

## Troubleshooting

- Apache initially continued listening on port 80
- Missing httpd installation caused service errors
- Incorrect semanage syntax (missing protocol flag)
- Used grep to identify conflicting Listen directives:
  grep -r Listen /etc/httpd/
- Verified service and port binding using:
  systemctl status httpd
  ss -tulnp | grep httpd

## Author
Farrell L. Shelton


==================== commands/setup_commands.sh ====================

#!/bin/bash

# Install Apache
dnf install httpd -y

# Enable and start service
systemctl enable --now httpd

# Configure SELinux for port 8001
semanage port -a -t http_port_t -p tcp 8001

# Open firewall port
firewall-cmd --add-port=8001/tcp --permanent
firewall-cmd --reload

# Restart Apache
systemctl restart httpd


==================== notes/troubleshooting.md ====================

# Troubleshooting Notes

## Issue: Connection Refused
Cause:
- Apache not listening on port 8001

Fix:
- Updated Listen directive in /etc/httpd/conf/httpd.conf

## Issue: Service not found
Cause:
- Apache not installed

Fix:
- dnf install httpd -y

## Issue: Still listening on port 80
Cause:
- Configuration not saved or conflicting config

Fix:
- Verified using:
  grep -r Listen /etc/httpd/
- Updated all instances to port 8001

## Issue: SELinux blocking port
Cause:
- Port not allowed for httpd

Fix:
- semanage port -a -t http_port_t -p tcp 8001

## Issue: Syntax errors
Cause:
- Incorrect command usage

Fix:
- Corrected commands and verified with system outputs


==================== GIT COMMANDS ====================

git init
git add .
git commit -m "Configured Apache on port 8001 with SELinux and firewall"
git branch -M main
git remote add origin <your-repo-link>
git push -u origin main
