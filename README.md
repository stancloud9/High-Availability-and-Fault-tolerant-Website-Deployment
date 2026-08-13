# High-Availability-and-Fault-tolerant-Website-Deployment in AWS

The purpose is to build a website that remains reliable, accessible, and operational even when individual servers or infrastructure components fail.

# Architecture

┌──────────────────────────┐
                     │           AWS            │
                     └────────────┬─────────────┘
                                  │
                                  ▼
                ┌──────────────────────────────┐
                │ 1. HIGH AVAILABILITY VPC     │
                │                              │
                │ • VPC                        │
                │ • Public Subnets (2 AZs)     │
                │ • Private Subnets (2 AZs)    │
                │ • Internet Gateway           │
                │ • NAT Gateway                │
                │ • Route Tables               │
                │ • Security Groups            │
                └──────────────┬───────────────┘
                               │
                ┌──────────────┴──────────────┐
                ▼                             ▼
     ┌─────────────────────┐        ┌────────────────────┐
     │ 2. JUMPER SERVER    │        │ 3. AMAZON EFS      │
     │ (BASTION HOST)      │        │                    │
     │                     │        │ Shared file storage│
     │ SSH access to       │        │ across EC2 servers │
     │ private servers     │        │                    │
     └──────────┬──────────┘        └─────────┬──────────┘
                │                             │
                └──────────────┬──────────────┘
                               ▼
                ┌──────────────────────────────┐
                │ 4. LAUNCH TEMPLATE           │
                │                              │
                │ webserver-launch-template    │
                │ • EC2 configuration          │
                │ • t2.micro                   │
                │ • User Data                  │
                │ • Security Group             │
                │ • IAM Role                   │
                └──────────────┬───────────────┘
                               │
                               ▼
                ┌──────────────────────────────┐
                │ 5. AUTO SCALING GROUP        │
                │                              │
                │ webserver-asg                │
                │                              │
                │ 3 instances                  │
                │ Private Subnets              │
                └──────────────┬───────────────┘
                               │
                     ┌─────────┼─────────┐
                     ▼         ▼         ▼
                  ┌──────┐ ┌──────┐ ┌──────┐
                  │ EC2  │ │ EC2  │ │ EC2  │
                  │ Web1 │ │ Web2 │ │ Web3 │
                  └───┬──┘ └───┬──┘ └───┬──┘
                      │         │         │
                      └─────────┼─────────┘
                                │
                                ▼
                ┌──────────────────────────────┐
                │ 6. TARGET GROUP              │
                │                              │
                │ webserver-target-group       │
                │ HTTP :80                     │
                │ Health checks                │
                └──────────────┬───────────────┘
                               │
                               ▼
                ┌──────────────────────────────┐
                │ 7. APPLICATION LOAD BALANCER │
                │                              │
                │ project-alb                  │
                │ Internet-facing              │
                │ HTTP/HTTPS                   │
                └──────────────┬───────────────┘
                               │
                               ▼
                     🌐 APPLICATION
                               │
                               ▼
                ┌──────────────────────────────┐
                │ 8. ROUTE 53                  │
                │                              │
                │ Public Hosted Zone            │
                │ DNS records                   │
                └──────────────┬───────────────┘
                               │
                               ▼
                ┌──────────────────────────────┐
                │ 9. NAMECHEAP                 │
                │                              │
                │ Domain → AWS Name Servers     │
                │ Domain → Route 53             │
                └──────────────┬───────────────┘
                               │
                               ▼
                ┌──────────────────────────────┐
                │ 10. AWS CERTIFICATE MANAGER  │
                │                              │
                │ Public SSL Certificate        │
                │ DNS Validation                │
                └──────────────┬───────────────┘
                               │
                               ▼
                ┌─────────────────────────────────────┐
                │ 11. HTTPS APPLICATION               │
                │                                     │
                │ <https://org.stanleyunue.online>    │
                │                                     │
                │ 🔒 SSL Enabled                      │
                └─────────────────────────────────────┘
                                 │
                                 ▼

               ┌───────────────────────────────────────┐
               │       MONITORING & ALERTING           │
               │                                       │
               │      EC2 → CloudWatch → Datadog       │
               │                    ↓                  │
               │               CPU Monitor             │
               │                    ↓                  │
               │              🔴 Alert                │
               │                    ↓                  │
               │           Slack #server-monitor       │
               └───────────────────────────────────────┘

# Infrastructure setup/guide steps

1. High Availability VPC
2. EFS
3. Application Load Balancer
4. Bastion Host
5. Auto-Scaler Three (3) web servers will be created using AWS Auto Scaling infrastructure.
6.  Launch Template
7.  Auto Scaling Group
8.  Target Group
9.  Route 53 & Custom Domain configurations
10.  HTTPS & SSL Certificate for deployed website
11.  Datadog Monitoring
12.  Slack alerting for Datadog
======================================================================


# Installation Script Documentation

#!/bin/bash set -e

# Change hostname 
sudo hostnamectl set-hostname WebServer-`hostname -I`

# Update package information 
sudo apt update -y 

# Upgrade installed packages 
sudo apt upgrade -y 

# Install Nginx sudo apt install -y nginx 

# Enable Nginx to start automatically 
sudo systemctl enable nginx 

# Start Nginx 
sudo systemctl start nginx 

# Remove default Nginx web content 
sudo rm -rf /var/www/html/* 

# Install required packages 
sudo apt -y install nfs-common stunnel4 git binutils 

# Configure EFS mount
# CREATE EFS MOUNT DIRECTORY
sudo mkdir -p /mnt/efs

# Mount EFS

sudo mount -t efs -o tls YOUR-EFS-ID:/ /mnt/efs

# EFS mount configuration is added to /etc/fstab

# VERIFY EFS MOUNT
df -h /mnt/efs

# 13. INSTALL DATADOG AGENT (Note the italicised and replace with your Datadog API Key)
DD_API_KEY="_YOUR_DATADOG_API_KEY_"
DD_SITE="datadoghq.com"
DD_AGENT_MAJOR_VERSION=7
DD_API_KEY="$DD_API_KEY" \
DD_SITE="$DD_SITE" \
DD_AGENT_MAJOR_VERSION="$DD_AGENT_MAJOR_VERSION" \
bash -c "$(curl -L https://install.datadoghq.com/scripts/install_script_agent7.sh)"

# ENABLE DATADOG AGENT
sudo systemctl enable datadog-agent

# START DATADOG AGENT
sudo systemctl start datadog-agent

# CHECK DATADOG AGENT STATUS
sudo systemctl status datadog-agent --no-pager
=========================================================



## Final Deliverables

The completed project contains:

✅ **High Availability VPC Architecture**

✅ **Public and Private Subnets**

✅ **Internet Gateway**

✅ **NAT Gateway**

✅ **Amazon EFS**

✅ **Three Web Servers**

✅ **Jumper Server / Bastion Host**

✅ **Launch Template**

✅ **Auto Scaling Group**

✅ **Target Group**

✅ **Application Load Balancer**

✅ **Route 53 Hosted Zone**

✅ **Namecheap Domain Integration**

✅ **AWS Certificate Manager (ACM)**

✅ **HTTPS / SSL-enabled Application**

✅ **Datadog Monitoring**

✅ **Slack Alert Integration**

✅ **CPU Utilization Alerting**

✅ **High CPU Alert Test**

✅ **Slack Notification Verification**

✅ **Complete Documentation**


               
