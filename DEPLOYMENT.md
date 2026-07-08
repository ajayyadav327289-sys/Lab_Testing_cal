# HYPHEN QA LAB - Deployment Guide

## Production Deployment Guide

This document provides comprehensive instructions for deploying HYPHEN QA LAB to production environments.

---

## 📋 Table of Contents

1. [Pre-Deployment Checklist](#pre-deployment-checklist)
2. [Environment Setup](#environment-setup)
3. [Database Setup](#database-setup)
4. [Application Deployment](#application-deployment)
5. [SSL/TLS Configuration](#ssltls-configuration)
6. [Performance Optimization](#performance-optimization)
7. [Monitoring & Logging](#monitoring--logging)
8. [Backup Strategy](#backup-strategy)
9. [Troubleshooting](#troubleshooting)

---

## Pre-Deployment Checklist

### Requirements
- [ ] Production server (Linux recommended)
- [ ] Node.js 18.x or later
- [ ] PostgreSQL 14.x or later
- [ ] Nginx or Apache web server
- [ ] SSL certificate
- [ ] Domain name configured
- [ ] Firewall configured
- [ ] Backup solution in place

### Access Required
- [ ] SSH access to server
- [ ] Database admin credentials
- [ ] Domain DNS control
- [ ] SSL certificate files
- [ ] Git repository access

---

## Environment Setup

### 1. Server Preparation

#### Ubuntu/Debian
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Verify installation
node --version
npm --version

# Install PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Install Nginx
sudo apt install -y nginx

# Install Git
sudo apt install -y git

# Install PM2 (Process Manager)
sudo npm install -g pm2
```

#### CentOS/RHEL
```bash
# Update system
sudo yum update -y

# Install Node.js
curl -fsSL https://rpm.nodesource.com/setup_18.x | sudo bash -
sudo yum install -y nodejs

# Install PostgreSQL
sudo yum install -y postgresql-server postgresql-contrib
sudo postgresql-setup initdb
sudo systemctl start postgresql
sudo systemctl enable postgresql

# Install Nginx
sudo yum install -y nginx

# Install Git
sudo yum install -y git

# Install PM2
sudo npm install -g pm2
```

### 2. Create Application User

```bash
# Create dedicated user
sudo useradd -m -s /bin/bash hyphen
sudo usermod -aG sudo hyphen

# Switch to user
sudo su - hyphen
```

### 3. Clone Repository

```bash
# Navigate to home directory
cd ~

# Clone application
git clone https://github.com/hyphen-cable/qa-lab.git hyphen-qa-lab

# Navigate to project
cd hyphen-qa-lab

# Install dependencies
npm install --production
```

---

## Database Setup

### 1. Create Database

```bash
# Switch to postgres user
sudo -u postgres psql

# In PostgreSQL prompt
CREATE DATABASE hyphen_qa_lab;
CREATE USER hyphen_user WITH ENCRYPTED PASSWORD 'secure_password_here';
GRANT ALL PRIVILEGES ON DATABASE hyphen_qa_lab TO hyphen_user;
\q
```

### 2. Configure Database Access

Edit PostgreSQL configuration:
```bash
sudo nano /etc/postgresql/14/main/pg_hba.conf
```

Add line:
```
host    hyphen_qa_lab    hyphen_user    127.0.0.1/32    md5
```

Restart PostgreSQL:
```bash
sudo systemctl restart postgresql
```

### 3. Run Migrations

```bash
# In project directory
cd ~/hyphen-qa-lab

# Set environment variable
export DATABASE_URL="postgresql://hyphen_user:secure_password_here@localhost:5432/hyphen_qa_lab"

# Run migrations
npx drizzle-kit push

# Verify tables
psql -U hyphen_user -d hyphen_qa_lab -c "\dt"
```

---

## Application Deployment

### 1. Environment Configuration

Create production environment file:
```bash
cd ~/hyphen-qa-lab
nano .env.production
```

Add configuration:
```env
# Database
DATABASE_URL=postgresql://hyphen_user:secure_password_here@localhost:5432/hyphen_qa_lab

# Application
NODE_ENV=production
NEXT_PUBLIC_APP_URL=https://qalab.hyphencable.com
PORT=3000

# Security
SESSION_SECRET=generate_random_secret_here
```

### 2. Build Application

```bash
# Install dependencies
npm ci --production

# Build Next.js application
npm run build

# Verify build
ls -la .next/
```

### 3. Start with PM2

```bash
# Start application
pm2 start npm --name "hyphen-qa-lab" -- start

# Save PM2 configuration
pm2 save

# Setup PM2 startup script
pm2 startup

# Monitor application
pm2 monit

# View logs
pm2 logs hyphen-qa-lab
```

### 4. PM2 Ecosystem File (Optional)

Create `ecosystem.config.js`:
```javascript
module.exports = {
  apps: [{
    name: 'hyphen-qa-lab',
    script: 'npm',
    args: 'start',
    cwd: '/home/hyphen/hyphen-qa-lab',
    instances: 'max',
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production',
      PORT: 3000
    },
    error_file: '/var/log/hyphen-qa-lab/error.log',
    out_file: '/var/log/hyphen-qa-lab/out.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
    merge_logs: true,
    autorestart: true,
    max_restarts: 10,
    min_uptime: '10s',
    max_memory_restart: '1G'
  }]
};
```

Start with ecosystem:
```bash
pm2 start ecosystem.config.js
pm2 save
```

---

## SSL/TLS Configuration

### 1. Install Certbot (Let's Encrypt)

```bash
# Ubuntu/Debian
sudo apt install -y certbot python3-certbot-nginx

# CentOS/RHEL
sudo yum install -y certbot python3-certbot-nginx
```

### 2. Obtain SSL Certificate

```bash
sudo certbot --nginx -d qalab.hyphencable.com
```

### 3. Configure Nginx

Create Nginx configuration:
```bash
sudo nano /etc/nginx/sites-available/hyphen-qa-lab
```

Add configuration:
```nginx
# HTTP - Redirect to HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name qalab.hyphencable.com;
    return 301 https://$server_name$request_uri;
}

# HTTPS
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name qalab.hyphencable.com;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/qalab.hyphencable.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/qalab.hyphencable.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    # Security Headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Logging
    access_log /var/log/nginx/hyphen-qa-lab-access.log;
    error_log /var/log/nginx/hyphen-qa-lab-error.log;

    # Gzip Compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript 
               application/x-javascript application/xml+rss 
               application/javascript application/json;

    # Proxy to Next.js
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        proxy_read_timeout 300s;
        proxy_connect_timeout 75s;
    }

    # Static files caching
    location /_next/static {
        proxy_pass http://localhost:3000;
        proxy_cache_valid 60m;
        add_header Cache-Control "public, max-age=3600, immutable";
    }

    # Service Worker
    location /sw.js {
        proxy_pass http://localhost:3000;
        add_header Cache-Control "no-cache";
        proxy_cache_bypass $http_pragma;
    }

    # Manifest
    location /manifest.json {
        proxy_pass http://localhost:3000;
        add_header Cache-Control "public, max-age=86400";
    }

    # Client max body size
    client_max_body_size 10M;
}
```

Enable site:
```bash
sudo ln -s /etc/nginx/sites-available/hyphen-qa-lab /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

## Performance Optimization

### 1. Node.js Optimization

```bash
# Increase memory limit
export NODE_OPTIONS="--max-old-space-size=2048"
```

### 2. PostgreSQL Tuning

Edit PostgreSQL config:
```bash
sudo nano /etc/postgresql/14/main/postgresql.conf
```

Recommended settings:
```conf
# Memory
shared_buffers = 256MB
effective_cache_size = 1GB
work_mem = 16MB
maintenance_work_mem = 128MB

# Connections
max_connections = 100

# Write performance
wal_buffers = 16MB
checkpoint_completion_target = 0.9

# Query planner
random_page_cost = 1.1
effective_io_concurrency = 200
```

Restart PostgreSQL:
```bash
sudo systemctl restart postgresql
```

### 3. Nginx Caching

Add to Nginx config:
```nginx
# Cache configuration
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=hyphen_cache:10m 
                 max_size=100m inactive=60m use_temp_path=off;

# In server block
location / {
    proxy_cache hyphen_cache;
    proxy_cache_bypass $http_cache_control;
    add_header X-Cache-Status $upstream_cache_status;
    # ... other proxy settings
}
```

---

## Monitoring & Logging

### 1. PM2 Monitoring

```bash
# Install PM2 monitoring
pm2 install pm2-logrotate

# Configure log rotation
pm2 set pm2-logrotate:max_size 10M
pm2 set pm2-logrotate:retain 7
pm2 set pm2-logrotate:compress true

# Monitor in real-time
pm2 monit
```

### 2. Application Logs

Create log directory:
```bash
sudo mkdir -p /var/log/hyphen-qa-lab
sudo chown hyphen:hyphen /var/log/hyphen-qa-lab
```

### 3. System Monitoring

Install monitoring tools:
```bash
# Install htop
sudo apt install htop

# Install netdata (optional)
bash <(curl -Ss https://my-netdata.io/kickstart.sh)
```

---

## Backup Strategy

### 1. Database Backup

Create backup script:
```bash
nano ~/backup-db.sh
```

Add:
```bash
#!/bin/bash
BACKUP_DIR="/home/hyphen/backups"
DATE=$(date +%Y%m%d_%H%M%S)
mkdir -p $BACKUP_DIR

# Dump database
pg_dump -U hyphen_user hyphen_qa_lab > $BACKUP_DIR/db_backup_$DATE.sql

# Compress
gzip $BACKUP_DIR/db_backup_$DATE.sql

# Delete backups older than 30 days
find $BACKUP_DIR -name "db_backup_*.sql.gz" -mtime +30 -delete

echo "Backup completed: $DATE"
```

Make executable:
```bash
chmod +x ~/backup-db.sh
```

Schedule with cron:
```bash
crontab -e

# Add line (daily at 2 AM)
0 2 * * * /home/hyphen/backup-db.sh >> /var/log/hyphen-qa-lab/backup.log 2>&1
```

### 2. Application Backup

```bash
# Backup application files
tar -czf ~/backups/app_backup_$(date +%Y%m%d).tar.gz ~/hyphen-qa-lab
```

### 3. Restore from Backup

```bash
# Restore database
gunzip < db_backup_20260115_020000.sql.gz | psql -U hyphen_user hyphen_qa_lab

# Restore application
tar -xzf app_backup_20260115.tar.gz -C ~/
```

---

## Troubleshooting

### Common Issues

#### Application won't start
```bash
# Check logs
pm2 logs hyphen-qa-lab --lines 100

# Check port
sudo netstat -tlnp | grep 3000

# Restart
pm2 restart hyphen-qa-lab
```

#### Database connection error
```bash
# Test connection
psql -U hyphen_user -d hyphen_qa_lab -h localhost

# Check PostgreSQL status
sudo systemctl status postgresql

# View PostgreSQL logs
sudo tail -f /var/log/postgresql/postgresql-14-main.log
```

#### Nginx errors
```bash
# Test configuration
sudo nginx -t

# Check error logs
sudo tail -f /var/log/nginx/hyphen-qa-lab-error.log

# Restart Nginx
sudo systemctl restart nginx
```

#### Out of memory
```bash
# Check memory
free -h

# Restart application
pm2 restart hyphen-qa-lab

# Increase memory limit
export NODE_OPTIONS="--max-old-space-size=4096"
```

---

## Post-Deployment Verification

### Checklist

- [ ] Application accessible via HTTPS
- [ ] SSL certificate valid
- [ ] Dark mode works
- [ ] Sample creation works
- [ ] Reports generate correctly
- [ ] Calculators function properly
- [ ] Offline mode works
- [ ] Database connections stable
- [ ] PM2 monitoring active
- [ ] Backups scheduled
- [ ] Logs rotating properly
- [ ] Performance acceptable

### Testing

```bash
# Test HTTPS
curl -I https://qalab.hyphencable.com

# Test health endpoint
curl https://qalab.hyphencable.com/api/health

# Test SSL
openssl s_client -connect qalab.hyphencable.com:443
```

---

## Maintenance

### Regular Tasks

**Daily**:
- Monitor application logs
- Check system resources
- Verify backups completed

**Weekly**:
- Review error logs
- Check disk space
- Test restore procedure

**Monthly**:
- Update dependencies
- Review security patches
- Performance audit
- Update SSL certificate (auto with Let's Encrypt)

**Quarterly**:
- Full system audit
- Disaster recovery drill
- Security assessment
- Performance optimization

---

## Support

For deployment assistance:
- **Email**: devops@hyphencable.com
- **Phone**: +91-XXXX-XXXXXX
- **Emergency**: +91-XXXX-XXXXXX

---

**HYPHEN CABLE INDUSTRIES PVT. LTD.**

© 2026 All Rights Reserved
