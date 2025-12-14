# Complete Guide: Deploy Next.js on VPS with CapRover

A comprehensive step-by-step guide for deploying Next.js applications on a VPS using CapRover.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [VPS Setup](#vps-setup)
- [Initial Server Configuration](#initial-server-configuration)
- [Install Docker](#install-docker)
- [Configure Firewall](#configure-firewall)
- [Domain Setup (Optional)](#domain-setup-optional)
- [Install CapRover](#install-caprover)
- [CapRover Initial Setup](#caprover-initial-setup)
- [Deploy Next.js Applications](#deploy-nextjs-applications)
- [Environment Variables](#environment-variables)
- [Troubleshooting](#troubleshooting)
- [Production Best Practices](#production-best-practices)

---

## Prerequisites

### VPS Requirements:
- **RAM:** 1 GB minimum (2 GB recommended)
- **CPU:** 1 core minimum
- **Storage:** 20 GB minimum
- **OS:** Ubuntu 20.04 or 22.04 LTS
- **Network:** Public IP address
- **Access:** Root or sudo privileges

### Local Machine Requirements:
- SSH client
- Git installed
- Domain name (optional but recommended)

---

## VPS Setup

### Step 1: Choose and Create VPS

Popular VPS providers:
- **DigitalOcean** - $6/month droplets
- **Hetzner** - €4.5/month (best value)
- **Linode** - $5/month
- **Vultr** - $6/month
- **AWS EC2** - Free tier available

### Step 2: Select OS During VPS Creation

1. Choose **Ubuntu 22.04 LTS** (recommended)
2. Set up SSH key or root password
3. Note your server's IP address
4. Wait for VPS to be provisioned

---

## Initial Server Configuration

### Connect to Your VPS

```bash
# Using password
ssh root@your-vps-ip

# Using SSH key
ssh -i /path/to/your/key.pem root@your-vps-ip

# Example
ssh root@123.456.789.10
```

### Update System

```bash
# Update package lists
sudo apt update

# Upgrade installed packages
sudo apt upgrade -y

# Install essential tools
sudo apt install -y curl git wget ufw nano
```

### Create Non-Root User (Recommended)

```bash
# Create new user
adduser deploy

# Add to sudo group
usermod -aG sudo deploy

# Switch to new user
su - deploy
```

---

## Install Docker

Docker is required for CapRover.

```bash
# Download Docker installation script
curl -fsSL https://get.docker.com -o get-docker.sh

# Run installation script
sh get-docker.sh

# Add current user to docker group (if not root)
sudo usermod -aG docker $USER

# Apply group changes (or logout/login)
newgrp docker

# Verify installation
docker --version
docker ps

# Enable Docker to start on boot
sudo systemctl enable docker
sudo systemctl start docker

# Test Docker
docker run hello-world
```

**Expected output:** "Hello from Docker!"

---

## Configure Firewall

### Using UFW (Uncomplicated Firewall)

```bash
# Check UFW status
sudo ufw status

# Allow SSH (CRITICAL - Don't lock yourself out!)
sudo ufw allow 22/tcp
sudo ufw allow ssh

# Allow HTTP
sudo ufw allow 80/tcp

# Allow HTTPS
sudo ufw allow 443/tcp

# Allow CapRover dashboard
sudo ufw allow 3000/tcp

# Enable firewall
sudo ufw enable

# Verify rules
sudo ufw status verbose
```

**Expected output:**
```
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere
80/tcp                     ALLOW       Anywhere
443/tcp                    ALLOW       Anywhere
3000/tcp                   ALLOW       Anywhere
```

---

## Domain Setup (Optional)

### Why Use a Domain?

- Professional appearance
- Easier to remember than IP addresses
- Required for SSL certificates
- Subdomain support for multiple apps

### DNS Configuration

Point your domain to your VPS IP address:

#### A Records:
```
Type: A
Name: @
Value: your-vps-ip
TTL: 300 (or default)

Type: A
Name: captain
Value: your-vps-ip
TTL: 300

Type: A
Name: *
Value: your-vps-ip
TTL: 300
```

#### Example Setup:
```
yourdomain.com           -> 123.456.789.10
captain.yourdomain.com   -> 123.456.789.10
*.yourdomain.com         -> 123.456.789.10
```

**Wait 5-10 minutes for DNS propagation**

#### Verify DNS:
```bash
# Check if domain resolves
nslookup yourdomain.com
dig yourdomain.com
```

---

## Install CapRover

### Single Command Installation

```bash
docker run -p 80:80 -p 443:443 -p 3000:3000 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /captain:/captain \
  caprover/caprover
```

### Wait for Installation

- Installation takes about **60 seconds**
- CapRover will start automatically
- Container will restart automatically on reboot

### Verify Installation

```bash
# Check if CapRover is running
docker ps

# Expected: You should see caprover/caprover container
```

### Access CapRover Dashboard

**With domain:**
```
http://captain.yourdomain.com:3000
```

**Without domain:**
```
http://your-vps-ip:3000
```

---

## CapRover Initial Setup

### 1. First Login

- **Default Password:** `captain42`
- **⚠️ CHANGE THIS IMMEDIATELY!**

### 2. Initial Configuration Steps

1. **Login** with default password
2. **Settings** → **Change Password**
3. **Settings** → **CapRover Root Domain**
   - Enter: `yourdomain.com`
   - Skip if no domain
4. **Enable HTTPS**
   - Settings → Force HTTPS
   - Requires domain setup
5. **Enable NetData** (optional monitoring)

### 3. Configure CapRover CLI (Optional)

```bash
# Install CapRover CLI globally
npm install -g caprover

# Login to your CapRover instance
caprover login

# Follow prompts:
# - CapRover URL: http://captain.yourdomain.com
# - Password: your-new-password
# - Name: production (or any name)
```

---

## Deploy Next.js Applications

### Method 1: Using Captain Definition (Recommended)

#### Step 1: Prepare Your Next.js Project

**Add to `next.config.ts`:**
```typescript
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  output: 'standalone', // Required for Docker deployment
  // ... rest of your config
}

export default nextConfig
```

#### Step 2: Create Dockerfile

**Create `Dockerfile` in project root:**

```dockerfile
# Base image
FROM node:20-alpine AS base

# Install dependencies only when needed
FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

# Copy package files
COPY package.json package-lock.json* ./
RUN npm ci

# Rebuild the source code only when needed
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Build Next.js app
RUN npm run build

# Production image
FROM base AS runner
WORKDIR /app

ENV NODE_ENV=production

# Create non-root user
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

# Copy built files
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000
ENV HOSTNAME "0.0.0.0"

CMD ["node", "server.js"]
```

#### Step 3: Create Captain Definition

**Create `captain-definition` file (no extension) in project root:**

```json
{
  "schemaVersion": 2,
  "dockerfilePath": "./Dockerfile"
}
```

#### Step 4: Deploy

**Option A: Using CapRover CLI**
```bash
# In your project directory
caprover deploy

# Follow prompts:
# - Select your CapRover instance
# - Enter app name
```

**Option B: Using Git**
```bash
# Add CapRover remote
git remote add caprover ssh://captain@your-domain

# Push to deploy
git push caprover main
```

**Option C: Using Web Interface**
1. Go to CapRover dashboard
2. Click **Apps** → **Create New App**
3. Enter app name: `car-rental-frontend`
4. Enable **Has Persistent Data** if needed
5. Go to **Deployment** tab
6. Upload tarball or connect GitHub

---

### Method 2: Using Docker Compose

**Create `docker-compose.yml`:**

```yaml
version: '3.8'

services:
  frontend:
    build:
      context: ./car-rental-client
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=https://api.yourdomain.com/api/public
    restart: unless-stopped

  backend:
    build:
      context: ./car-rental-backend
      dockerfile: Dockerfile
    ports:
      - "3001:3001"
    environment:
      - DATABASE_URI=${DATABASE_URI}
      - PAYLOAD_SECRET=${PAYLOAD_SECRET}
      - PAYLOAD_PUBLIC_SERVER_URL=https://api.yourdomain.com
    restart: unless-stopped
```

---

## Environment Variables

### Add Environment Variables in CapRover

1. Go to your app in CapRover dashboard
2. Click **App Configs** tab
3. Scroll to **Environment Variables**
4. Add variables:

#### Frontend Environment Variables:
```
NEXT_PUBLIC_API_URL=https://api.yourdomain.com/api/public
```

#### Backend Environment Variables:
```
DATABASE_URI=postgresql://user:pass@host/db?sslmode=require
PAYLOAD_SECRET=your-secret-key-here
PAYLOAD_PUBLIC_SERVER_URL=https://api.yourdomain.com
RESEND_API_KEY=re_your_api_key_here
```

### Bulk Add Environment Variables

Click **Bulk Edit** and paste:
```
NEXT_PUBLIC_API_URL=https://api.yourdomain.com/api/public
NODE_ENV=production
```

---

## Configure Custom Domains

### For Each App:

1. Go to app in CapRover
2. Click **HTTP Settings**
3. Enable **HTTPS**
4. Add domain: `yourdomain.com`
5. Add subdomain: `www.yourdomain.com`
6. Click **Connect New Domain**
7. Enable **Force HTTPS**

### Example Setup:
```
Frontend: yourdomain.com, www.yourdomain.com
Backend:  api.yourdomain.com
```

---

## Troubleshooting

### Can't Access CapRover Dashboard (port 3000)

```bash
# Check if CapRover is running
docker ps | grep caprover

# Check firewall
sudo ufw status

# Check CapRover logs
docker logs $(docker ps -q --filter ancestor=caprover/caprover)

# Restart CapRover
docker restart $(docker ps -q --filter ancestor=caprover/caprover)
```

### DNS Not Resolving

```bash
# Check DNS propagation
nslookup yourdomain.com
dig yourdomain.com

# Flush DNS cache (on local machine)
# Mac: sudo dscacheutil -flushcache
# Windows: ipconfig /flushdns
# Linux: sudo systemd-resolve --flush-caches
```

### SSL Certificate Issues

```bash
# In CapRover dashboard:
# Settings → Force HTTPS → Enable
# HTTP Settings → Enable HTTPS → Force HTTPS

# Check certificate expiry
echo | openssl s_client -servername yourdomain.com -connect yourdomain.com:443 2>/dev/null | openssl x509 -noout -dates
```

### App Not Building

```bash
# Check build logs in CapRover dashboard
# Apps → Your App → Deployment → View Logs

# Common issues:
# 1. Missing dependencies
# 2. Build errors in code
# 3. Insufficient memory

# Increase app memory:
# Apps → Your App → App Configs → Instance Count/Memory
```

### Out of Memory

```bash
# Check memory usage
free -h

# Add swap space (if low on RAM)
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Make swap permanent
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### Docker Issues

```bash
# Restart Docker
sudo systemctl restart docker

# Clean up Docker
docker system prune -a

# Check Docker disk usage
docker system df
```

### Port Already in Use

```bash
# Check what's using port
sudo lsof -i :3000
sudo netstat -tulpn | grep :3000

# Kill process
sudo kill -9 <PID>
```

---

## Production Best Practices

### Security

#### 1. Change Default Passwords
```bash
# CapRover password
# SSH password/keys
# Database passwords
```

#### 2. Setup SSH Key Authentication

```bash
# On local machine, generate SSH key
ssh-keygen -t ed25519 -C "your_email@example.com"

# Copy to server
ssh-copy-id root@your-vps-ip

# Disable password authentication
sudo nano /etc/ssh/sshd_config
# Set: PasswordAuthentication no
sudo systemctl restart sshd
```

#### 3. Install Fail2Ban

```bash
# Install fail2ban
sudo apt install fail2ban -y

# Configure
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

#### 4. Keep System Updated

```bash
# Enable automatic security updates
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure -plow unattended-upgrades
```

### Monitoring

#### Enable NetData in CapRover
- Settings → Monitoring → Enable NetData
- Access at `http://captain.yourdomain.com:9999`

#### Setup Uptime Monitoring
- Use UptimeRobot (free)
- Use BetterUptime
- Use Pingdom

### Backups

#### Backup Database
```bash
# PostgreSQL backup
pg_dump -h host -U user database > backup.sql

# Restore
psql -h host -U user database < backup.sql
```

#### Backup CapRover Data
```bash
# Backup CapRover data directory
sudo tar -czf caprover-backup.tar.gz /captain

# Restore
sudo tar -xzf caprover-backup.tar.gz -C /
```

### Performance

#### 1. Enable HTTP/2
- Automatic with HTTPS in CapRover

#### 2. Enable Gzip Compression
- Built into CapRover nginx

#### 3. Setup CDN
- Cloudflare (free tier)
- BunnyCDN
- AWS CloudFront

#### 4. Database Optimization
- Use connection pooling
- Add indexes
- Regular VACUUM (PostgreSQL)

---

## Useful Commands

### CapRover CLI Commands

```bash
# Login to CapRover
caprover login

# Deploy app
caprover deploy

# List apps
caprover list

# App logs
caprover logs --appName=myapp

# Backup
caprover backup
```

### Docker Commands

```bash
# List containers
docker ps

# Container logs
docker logs <container-id>

# Restart container
docker restart <container-id>

# Remove unused containers/images
docker system prune -a

# Check disk usage
docker system df
```

### Server Commands

```bash
# Check disk space
df -h

# Check memory
free -h

# Check CPU
top
htop

# Check network
netstat -tulpn
ss -tulpn

# Check logs
tail -f /var/log/syslog
journalctl -u docker -f
```

---

## Additional Resources

### Official Documentation
- CapRover: https://caprover.com/docs
- Next.js: https://nextjs.org/docs/deployment
- Docker: https://docs.docker.com

### Community
- CapRover GitHub: https://github.com/caprover/caprover
- CapRover Discord: https://discord.gg/caprover

### Alternatives to CapRover
- **Coolify:** https://coolify.io
- **Dokku:** https://dokku.com
- **Easypanel:** https://easypanel.io
- **Portainer:** https://portainer.io

---

## Checklist

Use this checklist for each deployment:

- [ ] VPS created with Ubuntu 22.04
- [ ] SSH access configured
- [ ] System updated and upgraded
- [ ] Docker installed and running
- [ ] Firewall configured (ports 22, 80, 443, 3000)
- [ ] Domain DNS configured (if applicable)
- [ ] CapRover installed
- [ ] CapRover dashboard accessible
- [ ] Default password changed
- [ ] Root domain configured
- [ ] HTTPS enabled
- [ ] Apps created in CapRover
- [ ] Environment variables added
- [ ] Apps deployed successfully
- [ ] Custom domains configured
- [ ] SSL certificates working
- [ ] Monitoring enabled
- [ ] Backups configured
- [ ] Security hardened

---

## Example: Deploy Car Rental Project

### Quick Deployment

```bash
# 1. Install CapRover on VPS
ssh root@your-vps-ip
docker run -p 80:80 -p 443:443 -p 3000:3000 -v /var/run/docker.sock:/var/run/docker.sock -v /captain:/captain caprover/caprover

# 2. Access dashboard at http://your-vps-ip:3000
# Login: captain42

# 3. Configure CapRover
# - Change password
# - Set root domain
# - Enable HTTPS

# 4. Deploy Frontend
cd car-rental-client
# Add Dockerfile and captain-definition
caprover deploy

# 5. Deploy Backend
cd ../car-rental-backend
# Add Dockerfile and captain-definition
caprover deploy

# 6. Configure domains
# Frontend: yourdomain.com
# Backend: api.yourdomain.com

# 7. Add environment variables in dashboard

# 8. Done! 🎉
```

---

**Last Updated:** December 2025
**Version:** 1.0
**Author:** Deploy Guide for Next.js + CapRover

---

## License

This guide is free to use and modify for your projects.
