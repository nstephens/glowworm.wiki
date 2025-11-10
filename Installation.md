# Installation Guide

Complete installation instructions for Docker (recommended) and native deployments.

---

## Table of Contents

1. [Docker Installation (Recommended)](#docker-installation-recommended)
2. [Raspberry Pi Display Setup](#raspberry-pi-display-setup)
3. [Production Deployment](#production-deployment)
4. [Native Installation (Unsupported)](#native-installation-unsupported)
5. [Post-Installation](#post-installation)
6. [Verification](#verification)

---

## Docker Installation (Recommended)

> **✅ This is the officially supported installation method**

### Prerequisites

**Required:**
- Docker 20.10+ installed ([Get Docker](https://docs.docker.com/get-docker/))
- Docker Compose 2.0+ (included with Docker Desktop)
- 2GB+ free disk space (more for images)
- Network connectivity

**Recommended:**
- Linux host (Ubuntu, Debian, Raspberry Pi OS)
- 4GB+ RAM
- SSD storage for better performance

---

### Method 1: Quick Start Script (Easiest)

**One command to rule them all:**

```bash
curl -sS https://raw.githubusercontent.com/nstephens/glowworm/main/quick-start.sh | bash
```

**What this does:**
1. Checks Docker/Docker Compose installation
2. Downloads required configuration files
3. Generates secure passwords automatically
4. Creates data directories with proper permissions
5. Launches all containers
6. Initializes database schema

**Time:** 3-5 minutes (+ Docker image download time)

---

### Method 2: Manual Docker Setup

**For users who prefer explicit control:**

#### 1. Create Directory and Download Files

```bash
mkdir glowworm && cd glowworm

# Download Docker Compose configuration
curl -O https://raw.githubusercontent.com/nstephens/glowworm/main/docker-compose.yml

# Create directories
mkdir -p docker/{mysql,scripts}
mkdir -p data/{mysql,uploads}

# Download required files
curl -o docker/mysql/init.sql https://raw.githubusercontent.com/nstephens/glowworm/main/docker/mysql/init.sql
curl -o docker/scripts/wait-for-mysql.sh https://raw.githubusercontent.com/nstephens/glowworm/main/docker/scripts/wait-for-mysql.sh
curl -o docker/scripts/start-backend.sh https://raw.githubusercontent.com/nstephens/glowworm/main/docker/scripts/start-backend.sh

# Make scripts executable
chmod +x docker/scripts/*.sh
```

#### 2. Configure Environment

```bash
# Download example environment file
curl -o .env https://raw.githubusercontent.com/nstephens/glowworm/main/docker/env.example

# Edit configuration
nano .env
```

**Required Settings:**

```bash
# Generate secure passwords first:
openssl rand -base64 32  # Run 3 times for 3 passwords

# Then set in .env:
MYSQL_ROOT_PASSWORD=<generated-password-1>
MYSQL_PASSWORD=<generated-password-2>
SECRET_KEY=<generated-password-3>

# Server URL - IMPORTANT!
# For local testing:
SERVER_BASE_URL=http://localhost:8001

# For remote access (Raspberry Pi displays, etc.):
SERVER_BASE_URL=http://YOUR_SERVER_IP:8001
# Example: SERVER_BASE_URL=http://192.168.1.100:8001
```

**Find your server IP:**
```bash
hostname -I
# Or
ip addr show
```

#### 3. Set Directory Permissions

```bash
# Uploads directory needs to be writable by container user (UID 1000)
sudo chown -R 1000:1000 data/uploads

# MySQL directory will be handled by MySQL container (UID 999)
```

#### 4. Launch Containers

```bash
docker compose up -d
```

**Monitor startup:**
```bash
docker compose logs -f
```

**Wait for:** "Application startup complete" message (~2 minutes)

Press `Ctrl+C` to exit logs (containers keep running)

---

### Port Configuration

Glowworm uses these ports by default:

| Service | Port | Purpose | Accessible From |
|---------|------|---------|-----------------|
| Frontend | 3003 | Web interface | All devices on network |
| Backend | 8001 | API server | Internal + frontend proxy |
| MySQL | 3306 | Database | Internal only |
| WebSocket | 3003 | Real-time updates | Via frontend |

**Changing Ports:**

Edit `.env` file:
```bash
FRONTEND_PORT=8080  # Change frontend port
BACKEND_PORT=8002   # Change backend port
```

Then restart:
```bash
docker compose down
docker compose up -d
```

---

### Network Configuration

**For local-only access:**
```bash
# .env
SERVER_BASE_URL=http://localhost:8001
DISPLAY_NETWORK_INTERFACE=localhost
```

**For network access (recommended):**
```bash
# .env
SERVER_BASE_URL=http://192.168.1.100:8001  # Your server's LAN IP
DISPLAY_NETWORK_INTERFACE=192.168.1.100
```

**For headless servers (SSH-only access):**
- Must set SERVER_BASE_URL to server's IP address
- Access web interface from another computer
- Display devices need network path to backend

---

## Raspberry Pi Display Setup

Setting up a Raspberry Pi as a dedicated display device.

### Recommended Hardware

- **Raspberry Pi 4** (4GB RAM) or **Pi 5** - Best performance
- **Raspberry Pi 3B+** (1GB RAM) - Budget option, lower quality animations
- **MicroSD Card** - 8GB minimum, 16GB+ recommended
- **Power Supply** - Official Pi power supply
- **HDMI Cable** - Connect to display/TV
- **Case** (optional) - For protection

---

### Operating System

**Recommended: Raspberry Pi OS Lite (64-bit)**

**Download:**
- [Raspberry Pi OS Lite](https://www.raspberrypi.com/software/operating-systems/)
- Use Raspberry Pi Imager for easy installation

**Install Steps:**
1. Download Raspberry Pi Imager
2. Select "Raspberry Pi OS Lite (64-bit)"
3. Configure settings:
   - Set hostname (e.g., "glowworm-display")
   - Enable SSH
   - Set username/password
   - Configure WiFi (if using wireless)
4. Write to SD card
5. Boot Raspberry Pi

---

### Display Configuration

**Install Desktop Environment:**

```bash
# SSH into your Pi
ssh pi@YOUR_PI_IP

# Update system
sudo apt update && sudo apt upgrade -y

# Install minimal desktop environment
sudo apt install --no-install-recommends xserver-xorg x11-xserver-utils xinit openbox chromium-browser -y
```

**Configure Auto-Start:**

```bash
# Create autostart directory
mkdir -p ~/.config/openbox

# Create autostart script
nano ~/.config/openbox/autostart
```

**Add this content:**

```bash
#!/bin/bash

# Disable screen blanking
xset s off
xset -dpms
xset s noblank

# Hide cursor after 5 seconds of inactivity
unclutter -idle 5 &

# Start Chromium in kiosk mode
chromium-browser \
  --kiosk \
  --noerrdialogs \
  --disable-infobars \
  --no-first-run \
  --disable-features=TranslateUI \
  --disable-save-password-bubble \
  --disable-session-crashed-bubble \
  --disable-component-update \
  --check-for-update-interval=31536000 \
  --start-fullscreen \
  "http://YOUR_SERVER_IP:3003/display"
```

**Replace:** `YOUR_SERVER_IP` with your Glowworm server's IP address

**Make executable:**
```bash
chmod +x ~/.config/openbox/autostart
```

**Auto-start X on boot:**

```bash
nano ~/.bash_profile
```

**Add:**
```bash
if [ -z "$DISPLAY" ] && [ "$(tty)" = "/dev/tty1" ]; then
  startx
fi
```

**Reboot:**
```bash
sudo reboot
```

**Result:** Pi boots directly into fullscreen slideshow! 🎉

---

### Raspberry Pi Performance Optimization

**Increase GPU Memory:**

```bash
sudo nano /boot/firmware/config.txt
```

**Add/modify:**
```bash
[all]
gpu_mem=128
dtoverlay=vc4-kms-v3d-pi5  # Or vc4-kms-v3d for Pi 4
arm_freq=2400               # Overclock (Pi 5)
gpu_freq=800                # GPU overclock
```

**Disable Unused Services:**

```bash
sudo systemctl disable bluetooth ModemManager
```

**Set Display Resolution (1080p recommended):**

```bash
sudo raspi-config
# Display Options → Resolution → 1920x1080
```

---

## Production Deployment

For production use with HTTPS, custom domains, and enhanced security.

### Using Nginx Reverse Proxy

**Example Nginx Configuration:**

```nginx
server {
    listen 80;
    server_name photos.yourdomain.com;
    
    # Redirect to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name photos.yourdomain.com;
    
    # SSL Configuration (use Let's Encrypt)
    ssl_certificate /etc/letsencrypt/live/photos.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/photos.yourdomain.com/privkey.pem;
    
    # Proxy to Glowworm frontend
    location / {
        proxy_pass http://localhost:3003;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # WebSocket support
        proxy_read_timeout 86400;
    }
}
```

**Let's Encrypt SSL:**

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d photos.yourdomain.com
```

---

### Using Nginx Proxy Manager (Easiest)

**1. Install Nginx Proxy Manager:**

```bash
docker compose up -d
# (NPM has its own docker-compose.yml)
```

**2. Connect to Glowworm Network:**

```bash
# Find NPM container name
docker ps | grep nginx

# Connect it to Glowworm
docker network connect glowworm_glowworm-network <npm-container-name>
```

**3. Create Proxy Host in NPM UI:**
- **Domain:** `photos.yourdomain.com`
- **Scheme:** `http`
- **Forward Hostname/IP:** `glowworm-frontend`
- **Forward Port:** `3003`
- **WebSockets:** ✅ Enable
- **SSL:** Request Let's Encrypt certificate

**Done!** Access at `https://photos.yourdomain.com`

---

### Firewall Configuration

**Allow required ports:**

```bash
# UFW (Ubuntu/Debian)
sudo ufw allow 3003/tcp  # Frontend
sudo ufw allow 8001/tcp  # Backend (if accessed directly)
sudo ufw allow 443/tcp   # HTTPS (if using reverse proxy)
```

**Docker firewall bypass:**

Docker bypasses UFW by default. To control this, configure Docker networking or use firewalld instead.

---

## Native Installation (Unsupported)

> ⚠️ **Warning:** Native installation is **not officially supported**. Use Docker unless you have specific requirements.
>
> **Community support only** - we cannot help troubleshoot native installations.

### Why Not Recommended?

- Complex dependency management
- Manual database setup required
- OS-specific quirks and issues
- Difficult to upgrade
- No guaranteed compatibility

---

### If You Must...

**Prerequisites:**
- Python 3.10+
- Node.js 20+
- MySQL 8.0+
- Redis (for Celery)
- Git

**Basic Steps:**

```bash
# Clone repository
git clone https://github.com/nstephens/glowworm.git
cd glowworm

# Backend setup
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Database setup (manual)
mysql -u root -p
CREATE DATABASE glowworm;
CREATE USER 'glowworm'@'localhost' IDENTIFIED BY 'your-password';
GRANT ALL PRIVILEGES ON glowworm.* TO 'glowworm'@'localhost';
FLUSH PRIVILEGES;

# Run migrations
alembic upgrade head

# Frontend setup
cd ../frontend
npm install
npm run build

# Start services (requires multiple terminals)
# Terminal 1: Backend
cd backend
source venv/bin/activate
uvicorn main:app --host 0.0.0.0 --port 8001

# Terminal 2: Celery
cd backend
source venv/bin/activate
celery -A celery_worker.celery worker --loglevel=info

# Terminal 3: Frontend
cd frontend
npm run preview -- --host 0.0.0.0 --port 3003
```

**Configure Environment:**
- Copy `backend/.env.example` to `backend/.env`
- Set database credentials
- Set SECRET_KEY
- Set SERVER_BASE_URL

**Good luck!** You're on your own for troubleshooting. 😅

---

## Post-Installation

After installation completes (Docker or native):

### 1. Access Web Interface

**Navigate to:**
```
http://localhost:3003
```

**Or from network:**
```
http://YOUR_SERVER_IP:3003
```

---

### 2. Complete Setup Wizard

You'll see a **"Complete Setup"** screen.

**Create Admin Account:**
1. Enter admin username (e.g., "admin")
2. Enter secure password
3. Click **"Create Admin Account"**
4. ✅ Redirected to dashboard

> **💡 Password Requirements:**
> - Minimum 8 characters recommended
> - Use a password manager for security

---

### 3. Configure System Settings (Optional)

Navigate to: **Admin → System → General**

**Important Settings:**
- **Default Display Time:** How long each image shows (default: 30 seconds)
- **Server Base URL:** Should match your .env setting
- **Upload Directory:** Where images are stored (default: `uploads/`)

---

## Verification

### Check Container Health

```bash
docker compose ps
```

**Expected output:**
```
NAME                   STATUS    PORTS
glowworm-backend       Up        0.0.0.0:8001->8001/tcp
glowworm-frontend      Up        0.0.0.0:3003->3003/tcp
glowworm-mysql         Up        3306/tcp
glowworm-celery        Up
```

All should show **"Up"** status.

---

### Check Container Logs

**Backend:**
```bash
docker compose logs backend
```

**Look for:** "Application startup complete"

**Frontend:**
```bash
docker compose logs frontend
```

**Look for:** "Local: http://0.0.0.0:3003"

**Celery:**
```bash
docker compose logs celery
```

**Look for:** "celery@... ready"

---

### Test Web Interface

1. **Access:** `http://localhost:3003`
2. **Should see:** Glowworm setup screen or login
3. **Test login:** Use admin credentials
4. **Should see:** Dashboard with menu

---

### Test Image Upload

1. Navigate to **Images** page
2. Click **"Upload Images"**
3. Select a test image
4. **Should see:** Upload progress, then image in library
5. ✅ Upload working!

---

### Test Display Device

1. **Open new browser tab:** `http://localhost:3003/display`
2. **Should see:** 4-character code (e.g., "A7B3")
3. **In admin panel:** Navigate to **Displays**
4. **Should see:** Device in "Pending Devices" list
5. **Authorize device** and assign playlist
6. **Display tab should:** Start playing slideshow
7. ✅ Display working!

---

## Common Installation Issues

### "Docker Compose not found"

**Solution:**
```bash
# Install Docker Compose V2
sudo apt update
sudo apt install docker-compose-plugin

# Or use docker-compose V1
sudo apt install docker-compose
```

---

### "Permission denied" errors

**Solution:**
```bash
# Add your user to docker group
sudo usermod -aG docker $USER

# Log out and back in, then test
docker ps
```

---

### "Cannot connect to MySQL"

**Check:**
```bash
docker compose logs mysql
```

**Common fixes:**
1. Wait 30 seconds for MySQL to initialize (first time only)
2. Check `.env` passwords match between services
3. Verify `data/mysql` directory permissions

---

### "Frontend shows blank page"

**Check:**
1. Browser console (F12) for errors
2. Backend is running: `docker compose ps`
3. Backend logs: `docker compose logs backend`
4. Try different browser
5. Clear browser cache

---

### "Backend returns 500 errors"

**Check:**
```bash
docker compose logs backend
```

**Common causes:**
1. Database not initialized (run migrations)
2. Database connection failed (check .env)
3. Missing environment variables

**Fix:**
```bash
# Re-run database migrations
docker compose exec backend alembic upgrade head
```

---

## Upgrading Docker Installation

See: **[Upgrading Guide](Upgrading)** for detailed upgrade instructions.

**Quick upgrade:**
```bash
docker compose pull
docker compose up -d
docker compose exec backend alembic upgrade head
```

---

## Uninstalling

### Remove Containers (Keep Data)

```bash
docker compose down
```

**Data preserved in:** `data/mysql` and `data/uploads`

---

### Complete Removal

```bash
# Stop and remove containers
docker compose down -v

# Delete data (WARNING: Cannot be undone!)
sudo rm -rf data/

# Delete configuration
rm .env docker-compose.yml

# Delete directory
cd .. && rm -rf glowworm/
```

---

## Next Steps

Now that Glowworm is installed:

1. **[Quick Start Guide](Quick-Start-Guide)** - Get your first slideshow running
2. **[User Guide](User-Guide)** - Learn day-to-day operations
3. **[Configuration](Configuration)** - Customize your setup
4. **[Troubleshooting](Troubleshooting-and-FAQ)** - If something goes wrong

**Ready to start?** → **[Quick Start Guide](Quick-Start-Guide)**

