# SPOF Counter-Drone Operations System - Deployment Guide

## Overview

This guide provides comprehensive instructions for deploying the SPOF Counter-Drone Operations System in various environments, from development to production military installations.

## System Requirements

### Hardware Requirements

#### Minimum Configuration
- **CPU**: Intel Xeon E5-2680 v4 or AMD EPYC 7251 (8 cores, 2.4 GHz)
- **RAM**: 32 GB DDR4 ECC
- **Storage**: 1 TB NVMe SSD
- **Network**: 10 Gbps Ethernet
- **Power**: 750W redundant power supply

#### Recommended Configuration
- **CPU**: Intel Xeon Gold 6248 or AMD EPYC 7302 (16 cores, 2.5 GHz)
- **RAM**: 64 GB DDR4 ECC
- **Storage**: 2 TB NVMe SSD + 10 TB HDD for logs
- **Network**: 25 Gbps Ethernet
- **Power**: 1000W redundant power supply

#### Production Configuration
- **CPU**: Intel Xeon Platinum 8280 or AMD EPYC 7742 (32 cores, 2.7 GHz)
- **RAM**: 128 GB DDR4 ECC
- **Storage**: 4 TB NVMe SSD + 20 TB HDD for logs + 50 TB backup
- **Network**: 100 Gbps Ethernet
- **Power**: 1500W redundant power supply

### Software Requirements

#### Operating System
- **Primary**: Ubuntu Server 22.04 LTS (Military hardened)
- **Alternative**: Red Hat Enterprise Linux 9 (Military certified)
- **Kernel**: Linux 5.15+ with real-time patches

#### Dependencies
- **Python**: 3.10+
- **Node.js**: 18.0+
- **Database**: PostgreSQL 15+ or MySQL 8.0+
- **Web Server**: Nginx 1.20+ or Apache 2.4+
- **Container Runtime**: Docker 20.10+ or Podman 4.0+

### Network Requirements

#### Bandwidth
- **Minimum**: 100 Mbps dedicated
- **Recommended**: 1 Gbps dedicated
- **Production**: 10 Gbps dedicated

#### Latency
- **Local Operations**: < 10ms
- **Regional Operations**: < 50ms
- **Global Operations**: < 200ms

#### Security
- **Firewall**: Military-grade hardware firewall
- **VPN**: IPsec or OpenVPN with strong encryption
- **IDS/IPS**: Intrusion detection/prevention systems
- **Network Segmentation**: VLANs for different security levels

## Deployment Options

### 1. Local Development Environment

#### Prerequisites
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install essential packages
sudo apt install -y git curl wget build-essential python3 python3-pip nodejs npm

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
```

#### Quick Start
```bash
# Clone repository
git clone https://github.com/spof/counterdrone-system.git
cd counterdrone-system

# Start with Docker Compose
docker-compose up -d

# Access system
open http://localhost:8080
```

#### Development Configuration
```yaml
# docker-compose.dev.yml
version: '3.8'
services:
  counterdrone-web:
    build: .
    ports:
      - "8080:80"
    environment:
      - NODE_ENV=development
      - DEBUG=true
    volumes:
      - ./src:/app/src
      - ./logs:/app/logs
```

### 2. Staging Environment

#### Deployment Script
```bash
#!/bin/bash
# deploy-staging.sh

set -e

echo "Deploying to staging environment..."

# Environment variables
export ENVIRONMENT=staging
export DOMAIN=staging.spof-counterdrone.mil
export DB_HOST=staging-db.internal
export REDIS_HOST=staging-redis.internal

# Build and deploy
docker-compose -f docker-compose.staging.yml build
docker-compose -f docker-compose.staging.yml up -d

# Health check
./scripts/health-check.sh staging

echo "Staging deployment completed successfully!"
```

#### Staging Configuration
```yaml
# docker-compose.staging.yml
version: '3.8'
services:
  counterdrone-web:
    build: .
    ports:
      - "80:80"
      - "443:443"
    environment:
      - NODE_ENV=staging
      - DOMAIN=${DOMAIN}
    volumes:
      - ./ssl:/etc/ssl
      - ./logs:/app/logs
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: counterdrone_staging
      POSTGRES_USER: spof_user
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
```

### 3. Production Military Installation

#### Pre-deployment Checklist
- [ ] Security clearance verified
- [ ] Network infrastructure prepared
- [ ] Hardware inventory completed
- [ ] Backup systems configured
- [ ] Monitoring systems ready
- [ ] Emergency procedures documented
- [ ] Personnel trained
- [ ] Legal compliance verified

#### Production Deployment
```bash
#!/bin/bash
# deploy-production.sh

set -e

echo "Starting production deployment..."

# Verify environment
if [ "$ENVIRONMENT" != "production" ]; then
    echo "ERROR: Production deployment requires ENVIRONMENT=production"
    exit 1
fi

# Security checks
./scripts/security-verify.sh
./scripts/compliance-check.sh

# Backup existing system
./scripts/backup-system.sh

# Deploy new version
docker-compose -f docker-compose.production.yml build
docker-compose -f docker-compose.production.yml up -d

# Verify deployment
./scripts/health-check.sh production
./scripts/security-test.sh
./scripts/performance-test.sh

echo "Production deployment completed successfully!"
```

#### Production Configuration
```yaml
# docker-compose.production.yml
version: '3.8'
services:
  counterdrone-web:
    build: .
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    environment:
      - NODE_ENV=production
      - DOMAIN=${DOMAIN}
      - SECURITY_LEVEL=MILITARY_GRADE
    volumes:
      - ./ssl:/etc/ssl:ro
      - ./logs:/app/logs
      - ./config:/app/config:ro
    depends_on:
      - postgres
      - redis
      - monitoring

  postgres:
    image: postgres:15
    restart: unless-stopped
    environment:
      POSTGRES_DB: counterdrone_production
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./backups:/backups
    command: >
      postgres
      -c ssl=on
      -c ssl_cert_file=/etc/ssl/certs/server.crt
      -c ssl_key_file=/etc/ssl/private/server.key

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --requirepass ${REDIS_PASSWORD}
    volumes:
      - redis_data:/data
      - ./redis.conf:/usr/local/etc/redis/redis.conf:ro

  monitoring:
    image: prom/prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring:/etc/prometheus:ro
      - prometheus_data:/prometheus
```

## Security Configuration

### 1. SSL/TLS Configuration

#### Generate Certificates
```bash
# Generate private key
openssl genrsa -out private.key 4096

# Generate certificate signing request
openssl req -new -key private.key -out certificate.csr

# Generate self-signed certificate (for testing)
openssl x509 -req -days 365 -in certificate.csr -signkey private.key -out certificate.crt

# For production, use military-grade CA
```

#### Nginx SSL Configuration
```nginx
# /etc/nginx/sites-available/counterdrone
server {
    listen 80;
    server_name spof-counterdrone.mil;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name spof-counterdrone.mil;

    ssl_certificate /etc/ssl/certs/certificate.crt;
    ssl_certificate_key /etc/ssl/private/private.key;
    
    # Military-grade SSL configuration
    ssl_protocols TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    
    # Security headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options DENY always;
    add_header X-Content-Type-Options nosniff always;
    add_header X-XSS-Protection "1; mode=block" always;
    
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 2. Firewall Configuration

#### UFW Configuration
```bash
# Enable UFW
sudo ufw enable

# Default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH
sudo ufw allow ssh

# Allow HTTP/HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Allow internal services
sudo ufw allow from 10.0.0.0/8 to any port 5432  # PostgreSQL
sudo ufw allow from 10.0.0.0/8 to any port 6379  # Redis
sudo ufw allow from 10.0.0.0/8 to any port 9090  # Prometheus

# Status
sudo ufw status verbose
```

#### iptables Configuration (Advanced)
```bash
# Create custom chain for counter-drone system
iptables -N COUNTERDRONE

# Allow established connections
iptables -A COUNTERDRONE -m state --state ESTABLISHED,RELATED -j ACCEPT

# Allow specific ports
iptables -A COUNTERDRONE -p tcp --dport 80 -j ACCEPT
iptables -A COUNTERDRONE -p tcp --dport 443 -j ACCEPT
iptables -A COUNTERDRONE -p tcp --dport 22 -j ACCEPT

# Log and drop everything else
iptables -A COUNTERDRONE -j LOG --log-prefix "COUNTERDRONE: "
iptables -A COUNTERDRONE -j DROP

# Apply to INPUT chain
iptables -A INPUT -j COUNTERDRONE
```

### 3. Database Security

#### PostgreSQL Security
```sql
-- Create secure user
CREATE USER spof_user WITH PASSWORD 'strong_password_here';

-- Grant minimal privileges
GRANT CONNECT ON DATABASE counterdrone_production TO spof_user;
GRANT USAGE ON SCHEMA public TO spof_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO spof_user;

-- Enable SSL
ALTER SYSTEM SET ssl = on;
ALTER SYSTEM SET ssl_ciphers = 'HIGH:MEDIUM:+3DES:!aNULL';

-- Restart PostgreSQL
SELECT pg_reload_conf();
```

#### Redis Security
```conf
# /etc/redis/redis.conf
requirepass strong_redis_password_here
bind 127.0.0.1
protected-mode yes
port 6379
tcp-backlog 511
timeout 0
tcp-keepalive 300
daemonize yes
supervised systemd
pidfile /var/run/redis/redis-server.pid
loglevel notice
logfile /var/log/redis/redis-server.log
databases 16
save 900 1
save 300 10
save 60 10000
stop-writes-on-bgsave-error yes
rdbcompression yes
rdbchecksum yes
dbfilename dump.rdb
dir /var/lib/redis
maxmemory 2gb
maxmemory-policy allkeys-lru
```

## Monitoring and Logging

### 1. System Monitoring

#### Prometheus Configuration
```yaml
# /etc/prometheus/prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alert_rules.yml"

scrape_configs:
  - job_name: 'counterdrone-system'
    static_configs:
      - targets: ['localhost:3000']
    metrics_path: '/metrics'
    scrape_interval: 5s

  - job_name: 'postgres'
    static_configs:
      - targets: ['localhost:9187']

  - job_name: 'redis'
    static_configs:
      - targets: ['localhost:9121']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['localhost:9100']
```

#### Alert Rules
```yaml
# /etc/prometheus/alert_rules.yml
groups:
  - name: counterdrone-alerts
    rules:
      - alert: HighCPUUsage
        expr: 100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage detected"
          description: "CPU usage is above 80% for 5 minutes"

      - alert: HighMemoryUsage
        expr: (node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100 > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage detected"
          description: "Memory usage is above 85% for 5 minutes"

      - alert: SystemDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "System is down"
          description: "Counter-drone system is not responding"
```

### 2. Logging Configuration

#### Log Rotation
```bash
# /etc/logrotate.d/counterdrone
/var/log/counterdrone/*.log {
    daily
    missingok
    rotate 52
    compress
    delaycompress
    notifempty
    create 644 spof spof
    postrotate
        systemctl reload counterdrone
    endscript
}
```

#### Log Aggregation
```yaml
# /etc/filebeat/filebeat.yml
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /var/log/counterdrone/*.log
    fields:
      service: counterdrone
      environment: production

output.elasticsearch:
  hosts: ["elasticsearch.internal:9200"]
  index: "counterdrone-%{+yyyy.MM.dd}"

setup.kibana:
  host: "kibana.internal:5601"
```

## Backup and Recovery

### 1. Database Backup

#### Automated Backup Script
```bash
#!/bin/bash
# backup-database.sh

BACKUP_DIR="/backups/database"
DATE=$(date +%Y%m%d_%H%M%S)
DB_NAME="counterdrone_production"
DB_USER="spof_user"

# Create backup directory
mkdir -p $BACKUP_DIR

# Create database backup
pg_dump -U $DB_USER -h localhost $DB_NAME | gzip > $BACKUP_DIR/backup_$DATE.sql.gz

# Keep only last 30 days of backups
find $BACKUP_DIR -name "backup_*.sql.gz" -mtime +30 -delete

echo "Database backup completed: backup_$DATE.sql.gz"
```

#### Backup Verification
```bash
#!/bin/bash
# verify-backup.sh

BACKUP_FILE=$1
DB_NAME="counterdrone_production"
DB_USER="spof_user"

if [ -z "$BACKUP_FILE" ]; then
    echo "Usage: $0 <backup_file>"
    exit 1
fi

# Create temporary database
createdb -U $DB_USER temp_verify

# Restore backup to temporary database
gunzip -c $BACKUP_FILE | psql -U $DB_USER -d temp_verify

# Verify critical tables
TABLE_COUNT=$(psql -U $DB_USER -d temp_verify -t -c "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema = 'public';")

if [ $TABLE_COUNT -gt 0 ]; then
    echo "Backup verification successful: $TABLE_COUNT tables found"
    # Drop temporary database
    dropdb -U $DB_USER temp_verify
else
    echo "Backup verification failed: No tables found"
    exit 1
fi
```

### 2. System Recovery

#### Disaster Recovery Plan
```bash
#!/bin/bash
# disaster-recovery.sh

set -e

echo "Starting disaster recovery process..."

# 1. Verify hardware status
./scripts/hardware-check.sh

# 2. Restore from latest backup
LATEST_BACKUP=$(ls -t /backups/database/backup_*.sql.gz | head -1)
./scripts/restore-database.sh $LATEST_BACKUP

# 3. Restore configuration files
./scripts/restore-config.sh

# 4. Restart services
systemctl restart counterdrone
systemctl restart postgresql
systemctl restart redis

# 5. Verify system health
./scripts/health-check.sh production

echo "Disaster recovery completed successfully!"
```

## Performance Optimization

### 1. System Tuning

#### Kernel Parameters
```bash
# /etc/sysctl.conf
# Network optimization
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 87380 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216

# File system optimization
vm.swappiness = 10
vm.dirty_ratio = 15
vm.dirty_background_ratio = 5

# Apply changes
sysctl -p
```

#### Application Optimization
```javascript
// Node.js optimization
const cluster = require('cluster');
const numCPUs = require('os').cpus().length;

if (cluster.isMaster) {
    // Fork workers
    for (let i = 0; i < numCPUs; i++) {
        cluster.fork();
    }

    cluster.on('exit', (worker, code, signal) => {
        console.log(`Worker ${worker.process.pid} died`);
        cluster.fork();
    });
} else {
    // Worker process
    require('./app.js');
}
```

### 2. Database Optimization

#### PostgreSQL Tuning
```sql
-- Memory configuration
ALTER SYSTEM SET shared_buffers = '2GB';
ALTER SYSTEM SET effective_cache_size = '6GB';
ALTER SYSTEM SET work_mem = '16MB';
ALTER SYSTEM SET maintenance_work_mem = '512MB';

-- Connection configuration
ALTER SYSTEM SET max_connections = 200;
ALTER SYSTEM SET shared_preload_libraries = 'pg_stat_statements';

-- Restart PostgreSQL
SELECT pg_reload_conf();
```

## Testing and Validation

### 1. Security Testing

#### Penetration Testing
```bash
#!/bin/bash
# security-test.sh

echo "Starting security tests..."

# Port scanning
nmap -sS -p- localhost

# SSL/TLS testing
openssl s_client -connect localhost:443 -servername spof-counterdrone.mil

# Vulnerability scanning
nikto -h https://spof-counterdrone.mil

# SQL injection testing
sqlmap -u "https://spof-counterdrone.mil/api/detection/threats" --batch

echo "Security tests completed!"
```

#### Compliance Testing
```bash
#!/bin/bash
# compliance-check.sh

echo "Starting compliance checks..."

# Check SSL configuration
./scripts/ssl-check.sh

# Verify firewall rules
./scripts/firewall-check.sh

# Check file permissions
./scripts/permissions-check.sh

# Verify logging configuration
./scripts/logging-check.sh

echo "Compliance checks completed!"
```

### 2. Performance Testing

#### Load Testing
```bash
#!/bin/bash
# load-test.sh

echo "Starting load tests..."

# Basic load test
ab -n 10000 -c 100 https://spof-counterdrone.mil/

# Stress test
ab -n 50000 -c 500 https://spof-counterdrone.mil/

# Endurance test
ab -n 100000 -c 100 https://spof-counterdrone.mil/

echo "Load tests completed!"
```

## Maintenance Procedures

### 1. Regular Maintenance

#### Daily Tasks
```bash
#!/bin/bash
# daily-maintenance.sh

echo "Starting daily maintenance..."

# Check system health
./scripts/health-check.sh production

# Verify backups
./scripts/verify-backups.sh

# Check disk space
df -h

# Check log files
./scripts/log-analysis.sh

echo "Daily maintenance completed!"
```

#### Weekly Tasks
```bash
#!/bin/bash
# weekly-maintenance.sh

echo "Starting weekly maintenance..."

# Update system packages
apt update && apt upgrade -y

# Clean old log files
./scripts/clean-logs.sh

# Verify SSL certificates
./scripts/ssl-check.sh

# Performance analysis
./scripts/performance-analysis.sh

echo "Weekly maintenance completed!"
```

### 2. Emergency Procedures

#### Emergency Response
```bash
#!/bin/bash
# emergency-response.sh

echo "EMERGENCY RESPONSE ACTIVATED!"

# 1. Isolate affected systems
./scripts/isolate-systems.sh

# 2. Activate backup systems
./scripts/activate-backups.sh

# 3. Notify command center
./scripts/notify-command.sh

# 4. Begin incident response
./scripts/incident-response.sh

echo "Emergency response procedures completed!"
```

## Troubleshooting

### Common Issues

#### System Won't Start
```bash
# Check service status
systemctl status counterdrone

# Check logs
journalctl -u counterdrone -f

# Check dependencies
systemctl status postgresql
systemctl status redis

# Check configuration
./scripts/validate-config.sh
```

#### Performance Issues
```bash
# Check system resources
htop
iostat -x 1
netstat -i

# Check database performance
./scripts/db-performance.sh

# Check application logs
tail -f /var/log/counterdrone/application.log
```

#### Network Issues
```bash
# Check network connectivity
ping -c 4 8.8.8.8
traceroute google.com

# Check firewall rules
ufw status verbose
iptables -L -n

# Check DNS resolution
nslookup spof-counterdrone.mil
```

## Support and Documentation

### Contact Information

- **Technical Support**: tech-support@spof-counterdrone.mil
- **Emergency Support**: +1-XXX-XXX-XXXX (24/7)
- **Documentation**: https://docs.spof-counterdrone.mil
- **Training Portal**: https://training.spof-counterdrone.mil

### Escalation Procedures

1. **Level 1**: System operators and administrators
2. **Level 2**: Technical support team
3. **Level 3**: Development team and architects
4. **Level 4**: Military command and external vendors

---

**Important**: This deployment guide is for authorized personnel only. All procedures must be followed in accordance with military protocols and security requirements.