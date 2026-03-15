# Proxmox Lab Setup - Documentation

**Server:** 192.168.0.50 (pve)  
**Owner:** Tshephang | **Setup by:** Klaus 🔧  
**Date:** 2026-03-16

---

## 📋 What Was Done

### 1. Storage Expansion (Completed)
| Drive | Before | After | Status |
|-------|--------|-------|--------|
| sda | 465GB unused | Added to pve-data | ✅ Done |
| sdb | 464GB (system) | Unchanged | System drive |
| sdc | 465GB unused | Added to pve-data | ✅ Done |

**Total VM storage:** 1.26TB (was 337GB)

### 2. Security Hardening (Completed)
- ✅ UFW firewall active (ports 22, 8006, 80, 443 open)
- ✅ Fail2Ban running (SSH + Proxmox brute force protection)
- ✅ SSH key generated for remote access
- ✅ System packages updated

### 3. Remote Access
- ✅ Tailscale installed (run `tailscale up` to connect)
- ✅ SSH key: `/root/.ssh/id_ed25519.pub`

### 4. OS Templates (Completed)
✅ **VM Template 9000** (ubuntu-24.04-template) ready  
✅ **Test VM 101** (popia-test) — POPIA Guardian testing  
✅ **Test VM 102** (vulnscan-test) — VulnScan Africa testing  
✅ **Test VM 103** (cloud-storage) — Nextcloud + Immich (iCloud replacement)

| VM | ID | Status | Purpose | Specs |
|----|-----|--------|---------|-------|
| ubuntu-24.04-template | 9000 | Template | Base image | 2GB RAM, 2 cores |
| popia-test | 101 | 🟢 Running | POPIA Guardian | 4GB RAM, 2 cores |
| vulnscan-test | 102 | 🟢 Running | VulnScan Africa | 8GB RAM, 4 cores |
| cloud-storage | 103 | 🟢 Running | iCloud Replacement | 4GB RAM, 2 cores, 123GB |

**All VM Credentials:**
- User: `tshephang`
- Password: `TempPass123!`

---

## 🔧 Next Steps (After Downloads Complete)

### Create VM Template 9000
```bash
# Run these commands on the Proxmox host
qm create 9000 --name ubuntu-24.04-template --memory 2048 --cores 2 --cpu host --net0 virtio,bridge=vmbr0
qm importdisk 9000 /var/lib/vz/template/iso/ubuntu-24.04-server-cloudimg-amd64.img local-lvm
qm set 9000 --scsihw virtio-scsi-pci --scsi0 local-lvm:vm-9000-disk-0,discard=on
qm set 9000 --ide2 local-lvm:cloudinit
qm set 9000 --boot order=scsi0
qm set 9000 --serial0 socket --vga serial0
qm set 9000 --agent enabled=1
qm template 9000
```

### Clone Template for Testing
```bash
# Create a test VM from template
qm clone 9000 101 --name popia-test-vm --full
qm set 101 --ipconfig0 ip=192.168.0.101/24,gw=192.168.0.1
qm set 101 --ciuser tshephang --cipassword YourPasswordHere
qm start 101
```

---

## 🔐 Security Checklist

| Item | Status | Notes |
|------|--------|-------|
| Root password changed | ⬜ | Change from PeterTosh0618..Dread |
| SSH key-only auth | ⬜ | Disable password auth after key setup |
| Tailscale connected | ⬜ | Run `tailscale up` |
| Automatic updates | ⬜ | Configure unattended-upgrades |
| Backup configured | ⬜ | Set up Proxmox Backup Server or PBS |

---

## 📁 File Locations

| Path | Purpose |
|------|---------|
| `/var/lib/vz/template/iso/` | OS images for VMs |
| `/var/lib/vz/snippets/` | Cloud-init configs |
| `/etc/pve/` | Proxmox cluster config |
| `/root/.ssh/` | SSH keys |

---

## 🚨 Security Notes

1. **Change root password** after initial setup
2. **SSH key access** - Use the provided private key
3. **Fail2Ban** - Blocks IPs after 3 failed login attempts
4. **UFW** - Only necessary ports are open

---

## 💡 Quick Commands

```bash
# Check VM status
qm list

# Start VM
qm start 101

# Stop VM
qm stop 101

# Clone template
qm clone 9000 102 --name new-vm

# Check storage
lvs
vgs

# Check fail2ban status
fail2ban-client status

# Update system
apt update && apt upgrade -y
```

---

## 🚀 POPIA Guardian - Morning Launch Guide

### Step 1: Access the VM
```bash
# From Proxmox host (192.168.0.50)
qm console 101

# Login with:
# User: tshephang
# Password: TempPass123!
```

### Step 2: Run One-Command Setup
```bash
# Copy-paste this entire block into the VM:
sudo bash << 'SETUP'
#!/bin/bash
exec > /var/log/popai-setup.log 2>&1
set -x
echo "=== POPIA Setup Starting ==="

export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get upgrade -y
apt-get install -y curl wget git vim htop fail2ban ufw

# Docker
curl -fsSL https://get.docker.com | sh
usermod -aG docker tshephang

# Node.js 20
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
apt-get install -y nodejs npm

# PM2
npm install -g pm2

# Create app structure
mkdir -p /opt/popiaguardian/{frontend,backend,scripts}
chown -R tshephang:tshephang /opt/popiaguardian

# Firewall
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 3000/tcp
echo "y" | ufw enable

# Fail2ban
systemctl enable fail2ban
systemctl start fail2ban

# Enable password auth for now
sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config
systemctl restart sshd

echo "=== Setup Complete ==="
echo "IP: $(ip -4 addr show eth0 | grep -oP '(?<=inet\s)\d+(\.\d+){3}')"
echo "Docker: $(docker --version)"
echo "Node: $(node --version)"
echo "npm: $(npm --version)"
SETUP
```

### Step 3: Check IP Address
```bash
ip addr show eth0 | grep "inet "
# Note the IP (e.g., 192.168.0.xxx)
```

### Step 4: Deploy POPIA (From Your Laptop)
```bash
# SSH into the VM
ssh tshephang@192.168.0.xxx

# Clone your POPIA repo
cd /opt/popiaguardian
git clone https://github.com/klausDREAD/popiaguardian.git .

# Or create new structure
mkdir -p frontend backend
cd backend && npm init -y
cd ../frontend && npm create vite@latest . -- --template react
```

### Step 5: Start Services
```bash
cd /opt/popiaguardian

# Backend
cd backend
npm install express cors dotenv
pm2 start app.js --name popia-backend

# Frontend (in new terminal)
cd ../frontend
npm install
npm run build
pm2 serve dist 80 --name popia-frontend

# Save PM2 config
pm2 save
pm2 startup
```

### Step 6: Test
- Frontend: http://192.168.0.xxx
- Backend API: http://192.168.0.xxx:3000

---

## 📋 POPIA Stack Summary

| Component | Version | Status |
|-----------|---------|--------|
| Ubuntu | 24.04 LTS | ✅ VM Ready |
| Docker | Latest | Install on first boot |
| Node.js | 20.x | Install on first boot |
| PM2 | Latest | Install on first boot |
| Fail2Ban | Latest | Install on first boot |
| UFW | Latest | Install on first boot |

---

## 🛡️ VulnScan Africa — VM 102 Launch Guide

### VulnScan Stack Requirements
| Component | Purpose |
|-----------|---------|
| Node.js 20 + TypeScript | Backend API |
| PostgreSQL 15 | Database |
| Redis 7 | Token blacklist, caching, queues |
| Docker | Scanner containers (Nuclei, OpenVAS, Prowler) |
| Nuclei | Web vulnerability scanner |

### Step 1: Access VM 102
```bash
# From Proxmox host (192.168.0.50)
qm console 102

# Login:
# User: tshephang
# Password: TempPass123!
```

### Step 2: One-Command VulnScan Setup
```bash
sudo bash << 'VULNSETUP'
#!/bin/bash
exec > /var/log/vulnscan-setup.log 2>&1
set -x
echo "=== VulnScan Setup Starting ==="

export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get upgrade -y
apt-get install -y curl wget git vim htop fail2ban ufw postgresql postgresql-contrib redis-server docker.io

# Start services
systemctl enable postgresql redis-server docker
systemctl start postgresql redis-server docker

# Setup PostgreSQL
sudo -u postgres psql -c "CREATE USER vulnscan WITH PASSWORD 'vulnscan123';"
sudo -u postgres psql -c "CREATE DATABASE vulnscan OWNER vulnscan;"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE vulnscan TO vulnscan;"

# Node.js 20
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
apt-get install -y nodejs

# Global npm packages
npm install -g pm2 typescript ts-node

# Install Nuclei
curl -s https://api.github.com/repos/projectdiscovery/nuclei/releases/latest | grep browser_download_url | grep linux_amd64.zip | cut -d '"' -f 4 | wget -qi -
unzip nuclei*.zip -d /usr/local/bin/
rm nuclei*.zip
nuclei -update-templates

# Create app structure
mkdir -p /opt/vulnscan/{backend,frontend,workers,scripts}
chown -R tshephang:tshephang /opt/vulnscan

# Firewall
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 3000/tcp
ufw allow 3001/tcp
echo "y" | ufw enable

# Fail2ban
systemctl enable fail2ban
systemctl start fail2ban

# Enable password auth
sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config
systemctl restart sshd

echo "=== VulnScan Setup Complete ==="
echo "IP: $(ip -4 addr show eth0 | grep -oP '(?<=inet\s)\d+(\.\.\d+){3}')"
echo "PostgreSQL: postgres://vulnscan:vulnscan123@localhost:5432/vulnscan"
echo "Redis: localhost:6379"
echo "Node: $(node --version)"
echo "Nuclei: $(nuclei -version 2>&1 | head -1)"
VULNSETUP
```

### Step 3: Deploy VulnScan Code
```bash
# SSH into VM 102
ssh tshephang@192.168.0.xxx

# Clone the repo
cd /opt/vulnscan
git clone https://github.com/klausDREAD/vulnscan-africa.git .

# Backend setup
cd backend
cp .env.example .env
# Edit .env with database credentials
npm install
npm run migrate
npm run build

# Start with PM2
pm2 start dist/server.js --name vulnscan-api
pm2 start src/worker-entrypoint.ts --name vulnscan-workers
```

### Step 4: Environment Variables (.env)
```bash
# Database
DATABASE_URL=postgresql://vulnscan:vulnscan123@localhost:5432/vulnscan

# Redis
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_REFRESH_SECRET=your-refresh-secret-change-in-production
JWT_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d

# PayFast (test credentials)
PAYFAST_MERCHANT_ID=10000100
PAYFAST_MERCHANT_KEY=46f0cd694581a
PAYFAST_PASSPHRASE=optional-passphrase
PAYFAST_SANDBOX=true

# App
PORT=3000
NODE_ENV=development
FRONTEND_URL=http://localhost:80
```

---

## 📋 Complete Lab Summary

| VM | Product | Stack | DB | Status |
|----|---------|-------|-----|--------|
| 101 | POPIA Guardian | Node.js, Docker | None | 🟢 Ready |
| 102 | VulnScan Africa | Node.js, PostgreSQL, Redis, Docker | PostgreSQL + Redis | 🟢 Ready |
| 103 | Cloud Storage | Docker, Nextcloud, Immich | PostgreSQL | 🟢 Ready |

---

## ☁️ Cloud Storage — VM 103 Launch Guide

**Purpose:** Replace iCloud with self-hosted Nextcloud + Immich  
**Storage:** 123GB disk (expandable from 1.26TB pool)

### What You Get
| App | Purpose | Mobile App | Best For |
|-----|---------|------------|----------|
| **Nextcloud** | File sync, documents, any file type | ✅ Yes | PDFs, docs, general storage |
| **Immich** | Photo/video backup with AI search | ✅ Yes | Photos, videos (better UI than Nextcloud) |

### Step 1: Access VM 103
```bash
# From Proxmox host (192.168.0.50)
qm console 103

# Login:
# User: tshephang
# Password: TempPass123!
```

### Step 2: One-Command Cloud Setup
```bash
sudo bash << 'CLOUDSETUP'
#!/bin/bash
exec > /var/log/cloud-setup.log 2>&1
set -x
echo "=== Cloud Storage Setup Starting ==="

export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get upgrade -y
apt-get install -y curl wget git vim htop fail2ban ufw docker.io docker-compose

# Start Docker
systemctl enable docker
systemctl start docker

# Create directories
mkdir -p /opt/cloud/{nextcloud,immich}
chown -R tshephang:tshephang /opt/cloud

# Nextcloud + PostgreSQL setup
cd /opt/cloud/nextcloud
cat > docker-compose.yml << 'NEXTCLOUD'
version: '3.8'
services:
  db:
    image: postgres:15-alpine
    restart: always
    environment:
      POSTGRES_DB: nextcloud
      POSTGRES_USER: nextcloud
      POSTGRES_PASSWORD: nextcloud123
    volumes:
      - ./db:/var/lib/postgresql/data

  app:
    image: nextcloud:latest
    restart: always
    ports:
      - "8080:80"
    links:
      - db
    volumes:
      - ./data:/var/www/html
    environment:
      POSTGRES_DB: nextcloud
      POSTGRES_USER: nextcloud
      POSTGRES_PASSWORD: nextcloud123
      POSTGRES_HOST: db
NEXTCLOUD

# Immich setup
cd /opt/cloud/immich
curl -o docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
curl -o .env https://github.com/immich-app/immich/releases/latest/download/example.env

# Update Immich .env
sed -i 's/DB_PASSWORD=.*/DB_PASSWORD=immich123/' .env
sed -i 's/UPLOAD_LOCATION=.*/UPLOAD_LOCATION=./uploads/' .env

# Firewall
ufw allow 22/tcp
ufw allow 8080/tcp   # Nextcloud
ufw allow 2283/tcp   # Immich
echo "y" | ufw enable

# Fail2ban
systemctl enable fail2ban
systemctl start fail2ban

# Enable password auth
sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config
systemctl restart sshd

echo "=== Cloud Storage Setup Complete ==="
echo "IP: $(ip -4 addr show eth0 | grep -oP '(?<=inet\s)\d+(\.\d+){3}')"
echo ""
echo "Nextcloud: http://$(ip -4 addr show eth0 | grep -oP '(?<=inet\s)\d+(\.\d+){3}'):8080"
echo "Immich: http://$(ip -4 addr show eth0 | grep -oP '(?<=inet\s)\d+(\.\d+){3}'):2283"
echo ""
echo "Start services:"
echo "  cd /opt/cloud/nextcloud && docker-compose up -d"
echo "  cd /opt/cloud/immich && docker-compose up -d"
CLOUDSETUP
```

### Step 3: Start Services
```bash
# Start Nextcloud
cd /opt/cloud/nextcloud
docker-compose up -d

# Start Immich
cd /opt/cloud/immich
docker-compose up -d

# Check status
docker ps
```

### Step 4: Mobile Setup

**Nextcloud App:**
1. Download Nextcloud app (iOS/Android)
2. Server: `http://192.168.0.xxx:8080`
3. Login: Create admin account on first web visit
4. Enable auto-upload for files

**Immich App:**
1. Download Immich app
2. Server: `http://192.168.0.xxx:2283`
3. Login: Create account in web UI first
4. Enable auto-backup for photos/videos

### Access URLs (after setup)
- **Nextcloud:** http://192.168.0.xxx:8080
- **Immich:** http://192.168.0.xxx:2283

### Usage Flow
1. **Auto-upload** enabled on phone → deletes local copies
2. **Browse app** anytime → tap file → downloads on demand
3. **Share** directly from app to Instagram/WhatsApp
4. **Delete locally** after share → file stays on server

---

## 📋 Complete Lab Summary

| VM | Product | Stack | DB | Status |
|----|---------|-------|-----|--------|
| 101 | POPIA Guardian | Node.js, Docker | None | 🟢 Ready |
| 102 | VulnScan Africa | Node.js, PostgreSQL, Redis, Docker | PostgreSQL + Redis | 🟢 Ready |
| 103 | Cloud Storage | Docker, Nextcloud, Immich | PostgreSQL | 🟢 Ready |

---

*Document everything. Security first. Scale smart.* 🔧
