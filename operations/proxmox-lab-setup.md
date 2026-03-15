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
✅ **Test VM 101** (popia-test) running

| VM | ID | Status | Purpose |
|----|-----|--------|---------|
| ubuntu-24.04-template | 9000 | Template | Base image for cloning |
| popia-test | 101 | 🟢 Running | POPIA Guardian testing |

**VM 101 Credentials:**
- User: `tshephang`
- Password: `TempPass123!`
- IP: DHCP (check in VM console)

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

*Document everything. Security first. Scale smart.* 🔧
