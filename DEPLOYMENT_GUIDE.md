# Military Air Traffic Operations Center - Deployment Guide

## Security Classification
**TOP SECRET** - For authorized Iran Air Force Command personnel only

## System Overview
This deployment guide covers the installation and configuration of the Military Air Traffic Operations Center, a real-time ADS-B monitoring system with military-grade security features.

## Prerequisites

### Hardware Requirements
- **Servers**: Military-grade servers with redundant power supplies
- **Storage**: High-performance SSD arrays (minimum 1TB)
- **Memory**: 32GB RAM minimum, 64GB recommended
- **Network**: Secure military network with air-gapped operation capability
- **Backup Systems**: Redundant storage and power systems

### Software Requirements
- **Operating System**: Linux 6.12.8+ (Ubuntu 22.04 LTS or CentOS 8+)
- **Web Server**: Nginx 1.20+ or Apache 2.4+
- **Database**: PostgreSQL 13+ (for logging and analytics)
- **SSL Certificates**: Military-grade certificates for HTTPS
- **Firewall**: UFW or iptables with strict security rules

### Network Requirements
- **Bandwidth**: Minimum 100Mbps dedicated connection
- **Latency**: <50ms to data sources
- **Security**: Military-grade firewall and intrusion detection
- **Redundancy**: Backup network connections

## Installation Process

### Step 1: System Preparation

#### 1.1 Update System
```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install essential packages
sudo apt install -y nginx postgresql postgresql-contrib ufw curl wget git

# Verify Linux version
uname -a
# Should show Linux 6.12.8+ or higher
```

#### 1.2 Security Hardening
```bash
# Configure firewall
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable

# Disable unnecessary services
sudo systemctl disable telnet
sudo systemctl disable ftp
sudo systemctl disable rsh
```

### Step 2: Web Server Configuration

#### 2.1 Nginx Installation and Configuration
```bash
# Create nginx configuration
sudo nano /etc/nginx/sites-available/military-atc

# Add the following configuration:
server {
    listen 80;
    server_name military-atc.local;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name military-atc.local;
    
    # SSL Configuration
    ssl_certificate /etc/ssl/certs/military-atc.crt;
    ssl_certificate_key /etc/ssl/private/military-atc.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512;
    ssl_prefer_server_ciphers off;
    
    # Security Headers
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload";
    
    # Document Root
    root /var/www/military-atc;
    index index.html;
    
    # Access Control
    location / {
        auth_basic "Military Air Traffic Control";
        auth_basic_user_file /etc/nginx/.htpasswd;
        
        # Prevent access to sensitive files
        location ~* \.(json|log|conf)$ {
            deny all;
        }
    }
    
    # API Endpoints
    location /api/ {
        proxy_pass http://localhost:3000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

#### 2.2 Enable Site and Test Configuration
```bash
# Enable the site
sudo ln -s /etc/nginx/sites-available/military-atc /etc/nginx/sites-enabled/

# Test configuration
sudo nginx -t

# Restart nginx
sudo systemctl restart nginx
sudo systemctl enable nginx
```

### Step 3: Application Deployment

#### 3.1 Create Application Directory
```bash
# Create application directory
sudo mkdir -p /var/www/military-atc
sudo chown -R www-data:www-data /var/www/military-atc
sudo chmod -R 755 /var/www/military-atc
```

#### 3.2 Deploy Application Files
```bash
# Copy application files
sudo cp index.html /var/www/military-atc/
sudo cp config.json /var/www/military-atc/
sudo cp favicon.ico /var/www/military-atc/

# Set proper permissions
sudo chown -R www-data:www-data /var/www/military-atc
sudo chmod 644 /var/www/military-atc/*
```

#### 3.3 Create Authentication File
```bash
# Install htpasswd utility
sudo apt install -y apache2-utils

# Create user credentials
sudo htpasswd -c /etc/nginx/.htpasswd military_operator
# Enter secure password when prompted

# Set proper permissions
sudo chown www-data:www-data /etc/nginx/.htpasswd
sudo chmod 600 /etc/nginx/.htpasswd
```

### Step 4: Database Configuration

#### 4.1 PostgreSQL Setup
```bash
# Switch to postgres user
sudo -u postgres psql

# Create database and user
CREATE DATABASE military_atc;
CREATE USER atc_user WITH ENCRYPTED PASSWORD 'secure_password_here';
GRANT ALL PRIVILEGES ON DATABASE military_atc TO atc_user;
\q

# Test connection
psql -h localhost -U atc_user -d military_atc
```

#### 4.2 Create Database Schema
```sql
-- Connect to database
\c military_atc

-- Create tables for logging and analytics
CREATE TABLE aircraft_logs (
    id SERIAL PRIMARY KEY,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    aircraft_id VARCHAR(50),
    aircraft_type VARCHAR(20),
    latitude DECIMAL(10,8),
    longitude DECIMAL(11,8),
    altitude INTEGER,
    speed INTEGER,
    threat_level VARCHAR(20),
    source VARCHAR(20)
);

CREATE TABLE threat_events (
    id SERIAL PRIMARY KEY,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    event_type VARCHAR(50),
    threat_level VARCHAR(20),
    description TEXT,
    response_action VARCHAR(100)
);

CREATE TABLE system_metrics (
    id SERIAL PRIMARY KEY,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    data_source_status JSONB,
    threat_level VARCHAR(20),
    active_aircraft_count INTEGER,
    system_performance JSONB
);

-- Create indexes for performance
CREATE INDEX idx_aircraft_logs_timestamp ON aircraft_logs(timestamp);
CREATE INDEX idx_aircraft_logs_aircraft_id ON aircraft_logs(aircraft_id);
CREATE INDEX idx_threat_events_timestamp ON threat_events(timestamp);
```

### Step 5: Security Configuration

#### 5.1 SSL Certificate Generation
```bash
# Create SSL directory
sudo mkdir -p /etc/ssl/private

# Generate self-signed certificate (for testing)
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/ssl/private/military-atc.key \
    -out /etc/ssl/certs/military-atc.crt \
    -subj "/C=IR/ST=Tehran/L=Tehran/O=Iran Air Force/CN=military-atc.local"

# Set proper permissions
sudo chmod 600 /etc/ssl/private/military-atc.key
sudo chmod 644 /etc/ssl/certs/military-atc.crt
```

#### 5.2 Security Hardening
```bash
# Configure system security
sudo nano /etc/security/limits.conf

# Add the following lines:
www-data soft nofile 65536
www-data hard nofile 65536
root soft nofile 65536
root hard nofile 65536

# Configure kernel parameters
sudo nano /etc/sysctl.conf

# Add the following lines:
net.core.somaxconn = 65536
net.ipv4.tcp_max_syn_backlog = 65536
net.ipv4.tcp_fin_timeout = 30
net.ipv4.tcp_keepalive_time = 300
net.ipv4.tcp_max_tw_buckets = 400000
net.ipv4.tcp_tw_reuse = 1

# Apply changes
sudo sysctl -p
```

### Step 6: Performance Optimization

#### 6.1 Nginx Performance Tuning
```bash
# Edit nginx configuration
sudo nano /etc/nginx/nginx.conf

# Add to http block:
http {
    # Performance settings
    worker_processes auto;
    worker_connections 1024;
    multi_accept on;
    use epoll;
    
    # Buffer settings
    client_body_buffer_size 128k;
    client_max_body_size 10m;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 4k;
    
    # Timeout settings
    client_body_timeout 12;
    client_header_timeout 12;
    keepalive_timeout 15;
    send_timeout 10;
    
    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/javascript application/xml+rss application/json;
}
```

#### 6.2 System Resource Optimization
```bash
# Create systemd service file
sudo nano /etc/systemd/system/military-atc.service

# Add the following content:
[Unit]
Description=Military Air Traffic Control System
After=network.target

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=/var/www/military-atc
ExecStart=/usr/bin/node server.js
Restart=always
RestartSec=10
Environment=NODE_ENV=production
Environment=PORT=3000

[Install]
WantedBy=multi-user.target

# Enable and start service
sudo systemctl daemon-reload
sudo systemctl enable military-atc
sudo systemctl start military-atc
```

### Step 7: Monitoring and Logging

#### 7.1 Log Configuration
```bash
# Create log directory
sudo mkdir -p /var/log/military-atc
sudo chown www-data:www-data /var/log/military-atc

# Configure log rotation
sudo nano /etc/logrotate.d/military-atc

# Add the following content:
/var/log/military-atc/*.log {
    daily
    missingok
    rotate 52
    compress
    delaycompress
    notifempty
    create 644 www-data www-data
    postrotate
        systemctl reload nginx
    endscript
}
```

#### 7.2 Monitoring Setup
```bash
# Install monitoring tools
sudo apt install -y htop iotop nethogs

# Create monitoring script
sudo nano /usr/local/bin/monitor-atc.sh

# Add the following content:
#!/bin/bash
echo "=== Military ATC System Status ==="
echo "Time: $(date)"
echo "Nginx Status: $(systemctl is-active nginx)"
echo "PostgreSQL Status: $(systemctl is-active postgresql)"
echo "System Load: $(uptime | awk -F'load average:' '{print $2}')"
echo "Memory Usage: $(free -h | awk 'NR==2{printf "%.2f%%", $3*100/$2}')"
echo "Disk Usage: $(df -h / | awk 'NR==2{print $5}')"
echo "Active Connections: $(netstat -an | grep :443 | wc -l)"

# Make executable
sudo chmod +x /usr/local/bin/monitor-atc.sh

# Add to crontab for regular monitoring
sudo crontab -e

# Add the following line:
*/5 * * * * /usr/local/bin/monitor-atc.sh >> /var/log/military-atc/monitoring.log
```

### Step 8: Testing and Validation

#### 8.1 System Testing
```bash
# Test web server
curl -k https://localhost/
# Should return authentication required

# Test with credentials
curl -k -u military_operator:password https://localhost/

# Test database connection
sudo -u www-data psql -h localhost -U atc_user -d military_atc -c "SELECT version();"
```

#### 8.2 Performance Testing
```bash
# Install Apache Bench
sudo apt install -y apache2-utils

# Test system performance
ab -n 1000 -c 10 -A military_operator:password https://localhost/

# Monitor system resources during test
htop
```

### Step 9: Backup and Recovery

#### 9.1 Backup Configuration
```bash
# Create backup directory
sudo mkdir -p /backup/military-atc
sudo chown www-data:www-data /backup/military-atc

# Create backup script
sudo nano /usr/local/bin/backup-atc.sh

# Add the following content:
#!/bin/bash
BACKUP_DIR="/backup/military-atc"
DATE=$(date +%Y%m%d_%H%M%S)

# Backup application files
tar -czf $BACKUP_DIR/app_$DATE.tar.gz /var/www/military-atc

# Backup database
sudo -u postgres pg_dump military_atc > $BACKUP_DIR/db_$DATE.sql

# Backup configuration files
tar -czf $BACKUP_DIR/config_$DATE.tar.gz /etc/nginx/sites-available/military-atc /etc/nginx/.htpasswd

# Cleanup old backups (keep last 7 days)
find $BACKUP_DIR -name "*.tar.gz" -mtime +7 -delete
find $BACKUP_DIR -name "*.sql" -mtime +7 -delete

echo "Backup completed: $DATE"

# Make executable
sudo chmod +x /usr/local/bin/backup-atc.sh

# Add to crontab for daily backups
sudo crontab -e

# Add the following line:
0 2 * * * /usr/local/bin/backup-atc.sh >> /var/log/military-atc/backup.log
```

#### 9.2 Recovery Procedures
```bash
# Create recovery script
sudo nano /usr/local/bin/recover-atc.sh

# Add the following content:
#!/bin/bash
if [ -z "$1" ]; then
    echo "Usage: $0 <backup_date>"
    echo "Example: $0 20241219_143000"
    exit 1
fi

BACKUP_DATE=$1
BACKUP_DIR="/backup/military-atc"

echo "Recovering system from backup: $BACKUP_DATE"

# Stop services
sudo systemctl stop nginx
sudo systemctl stop postgresql

# Restore application files
sudo tar -xzf $BACKUP_DIR/app_$BACKUP_DATE.tar.gz -C /

# Restore database
sudo -u postgres psql military_atc < $BACKUP_DIR/db_$BACKUP_DATE.sql

# Restore configuration
sudo tar -xzf $BACKUP_DIR/config_$BACKUP_DATE.tar.gz -C /

# Start services
sudo systemctl start postgresql
sudo systemctl start nginx

echo "Recovery completed. Please verify system functionality."

# Make executable
sudo chmod +x /usr/local/bin/recover-atc.sh
```

## Post-Installation Verification

### 1. System Health Check
```bash
# Run comprehensive health check
sudo /usr/local/bin/monitor-atc.sh

# Check all services
sudo systemctl status nginx
sudo systemctl status postgresql
sudo systemctl status military-atc
```

### 2. Security Verification
```bash
# Test SSL configuration
openssl s_client -connect localhost:443 -servername military-atc.local

# Check firewall rules
sudo ufw status verbose

# Verify file permissions
ls -la /var/www/military-atc/
ls -la /etc/nginx/.htpasswd
```

### 3. Performance Verification
```bash
# Test response times
curl -w "@-" -o /dev/null -s "https://localhost/" <<'EOF'
     time_namelookup:  %{time_namelookup}\n
        time_connect:  %{time_connect}\n
     time_appconnect:  %{time_appconnect}\n
    time_pretransfer:  %{time_pretransfer}\n
       time_redirect:  %{time_redirect}\n
  time_starttransfer:  %{time_starttransfer}\n
                     ----------\n
          time_total:  %{time_total}\n
EOF
```

## Troubleshooting

### Common Issues

#### 1. Nginx Authentication Issues
```bash
# Check htpasswd file
sudo cat /etc/nginx/.htpasswd

# Verify file permissions
ls -la /etc/nginx/.htpasswd

# Test password
htpasswd -vb /etc/nginx/.htpasswd military_operator password
```

#### 2. Database Connection Issues
```bash
# Check PostgreSQL status
sudo systemctl status postgresql

# Test connection
sudo -u postgres psql -c "\l"

# Check logs
sudo tail -f /var/log/postgresql/postgresql-*.log
```

#### 3. Performance Issues
```bash
# Check system resources
htop
iostat -x 1
netstat -i

# Check nginx error logs
sudo tail -f /var/log/nginx/error.log
```

## Security Considerations

### 1. Access Control
- Use strong, unique passwords for all accounts
- Implement IP whitelisting for administrative access
- Regular password rotation and account review
- Multi-factor authentication where possible

### 2. Network Security
- Maintain strict firewall rules
- Regular security updates and patches
- Network monitoring and intrusion detection
- Secure communication channels

### 3. Data Protection
- Encrypt sensitive data at rest and in transit
- Regular security audits and penetration testing
- Incident response procedures
- Data backup and recovery testing

## Maintenance Schedule

### Daily Tasks
- System health monitoring
- Log review and analysis
- Performance metrics review

### Weekly Tasks
- Security updates and patches
- Performance optimization
- Backup verification

### Monthly Tasks
- Comprehensive security audit
- System performance analysis
- Disaster recovery testing

---

**IMPORTANT**: This deployment guide is classified as TOP SECRET and contains sensitive information about military systems. All procedures must be followed exactly as specified to maintain system security and operational effectiveness.

**Version**: 3.0.0  
**Last Updated**: December 19, 2024  
**Classification**: TOP_SECRET