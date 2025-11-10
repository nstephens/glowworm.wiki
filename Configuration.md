# Configuration Guide

Customize Glowworm's behavior and settings for your specific needs.

---

## Table of Contents

1. [Environment Variables](#environment-variables)
2. [Web Interface Settings](#web-interface-settings)
3. [Display Device Configuration](#display-device-configuration)
4. [Network Configuration](#network-configuration)
5. [Advanced Configuration](#advanced-configuration)

---

## Environment Variables

Configuration for Docker deployments via the `.env` file.

### Location

```
/home/nick/websites/glowworm/.env
```

**Edit:**
```bash
nano .env
```

**After changes:**
```bash
docker compose down
docker compose up -d
```

---

### Database Configuration

```bash
# MySQL Root Password (for database admin)
MYSQL_ROOT_PASSWORD=your-secure-password-here

# MySQL Application Password (for Glowworm backend)
MYSQL_PASSWORD=your-app-password-here

# Database Name
MYSQL_DATABASE=glowworm

# Database User
MYSQL_USER=glowworm

# Database Host (container name)
MYSQL_HOST=glowworm-mysql

# Database Port
MYSQL_PORT=3306
```

**Security:**
- Use strong passwords (32+ characters)
- Generate: `openssl rand -base64 32`
- Never commit `.env` to git
- Back up `.env` securely

---

### Application Configuration

```bash
# Secret Key (for JWT tokens and encryption)
SECRET_KEY=your-secret-key-here
# Generate: openssl rand -base64 32

# Server Base URL (IMPORTANT!)
# For local testing:
SERVER_BASE_URL=http://localhost:8001
# For network access (RECOMMENDED):
SERVER_BASE_URL=http://192.168.1.100:8001

# Backend Port
BACKEND_PORT=8001

# Frontend Port
FRONTEND_PORT=3003

# Default Display Time (seconds per image)
DEFAULT_DISPLAY_TIME_SECONDS=30

# Upload Directory (relative to backend container)
UPLOAD_DIRECTORY=uploads
```

**SERVER_BASE_URL Rules:**
- Use `localhost` only if all displays access from same machine
- Use **server's LAN IP** for network access (recommended)
- Use **domain name** if using reverse proxy
- Must be accessible from all display devices

---

### Network Configuration

```bash
# Network Interface IP (for Docker port binding)
# For local development:
DISPLAY_NETWORK_INTERFACE=localhost

# For network access (RECOMMENDED):
DISPLAY_NETWORK_INTERFACE=192.168.1.100

# For all interfaces (least secure):
DISPLAY_NETWORK_INTERFACE=0.0.0.0
```

**Finding Your IP:**
```bash
hostname -I
# Or
ip addr show
```

---

### Optional Configuration

```bash
# Debug Mode (development only)
DEBUG=true
LOG_LEVEL=DEBUG

# CORS Origins (for custom frontends)
CORS_ORIGINS=http://localhost:3000,http://192.168.1.50:3000

# Session Configuration
SESSION_EXPIRE_HOURS=24

# Image Processing
MAX_UPLOAD_SIZE_MB=100
THUMBNAIL_SIZE=400x400
VARIANT_QUALITY=85

# Celery Configuration (Redis for background tasks)
CELERY_BROKER_URL=redis://glowworm-redis:6379/0
CELERY_RESULT_BACKEND=redis://glowworm-redis:6379/0
```

---

## Web Interface Settings

Configure via: **Admin Panel → System**

### General Settings

**Access:** System → General

**Server Base URL:**
- Must match `.env` SERVER_BASE_URL
- Affects how displays connect
- Changes require backend restart

**Default Display Time:**
- How long each image shows (seconds)
- Default: 30 seconds
- Range: 5-300 seconds
- Can be overridden per-playlist

**Upload Directory:**
- Where images are stored on disk
- Default: `uploads/`
- **Warning:** Changing requires data migration

**Network Interface:**
- IP address for backend API
- Should match `.env` DISPLAY_NETWORK_INTERFACE

---

### Display Resolution Variants

**Access:** System → Displays

**Purpose:** Generate optimized playlists for different screen resolutions

**Available Variants:**
- **Portrait 2K** - 1080×1920 (most portrait displays)
- **Portrait 4K** - 2160×3840 (high-res portrait)
- **Landscape 1080p** - 1920×1080 (HD displays)
- **Landscape 2K** - 2560×1440 (QHD displays)
- **Custom** - Any other resolution

**Generate Variants:**
1. System auto-detects display resolutions
2. Shows prompt: "New resolution detected: 1080×1920"
3. Click **"Generate Variant"**
4. System creates optimized versions of all playlists
5. Future displays with same resolution use pre-generated variants

**Benefits:**
- Faster image loading (smaller files)
- Better image quality (resolution-matched)
- Reduced bandwidth usage (~70% for 1080p vs 4K)

---

### User Management

**Access:** System → Users

**Create User:**
1. Click **"Create User"**
2. Enter username
3. Enter password (8+ characters)
4. Select role:
   - **Super Admin** - Full access, can manage users
   - **Admin** - Manage images/playlists/displays
   - **User** - View-only (planned feature)
5. Click **"Save"**

**Change Password:**
1. Click user's row
2. Click **"Change Password"**
3. Enter current password
4. Enter new password
5. Confirm new password
6. Click **"Update"**

**Delete User:**
1. Click trash icon next to user
2. Confirm deletion
3. **Note:** Cannot delete yourself or last super_admin

---

### OAuth Configuration (Optional)

**Access:** System → OAuth

**Google OAuth Setup:**

1. **Create Google Cloud Project:**
   - Go to: https://console.cloud.google.com
   - Create new project

2. **Enable OAuth:**
   - APIs & Services → Credentials
   - Create OAuth 2.0 Client ID
   - Application type: Web application

3. **Configure Redirect URLs:**
   ```
   Authorized redirect URIs:
   http://YOUR_SERVER_IP:3003/auth/callback
   https://your-domain.com/auth/callback  (if using domain)
   ```

4. **Get Credentials:**
   - Client ID: `1234567890-abcdef.apps.googleusercontent.com`
   - Client Secret: `GOCSPX-abcdef123456`

5. **Add to Glowworm:**
   - System → OAuth
   - Paste Client ID
   - Paste Client Secret
   - Click **"Save"**
   - Enable OAuth toggle

6. **Test:**
   - Log out
   - Click "Sign in with Google" on login page
   - ✅ OAuth working!

---

## Display Device Configuration

### Registering Displays

**Method 1: Web Interface (Easiest)**

**On Display Device:**
1. Open browser to: `http://YOUR_SERVER_IP:3003/display`
2. Note 4-character code (e.g., "K7M2")

**In Admin Panel:**
1. Displays → Pending Devices
2. Find device by code
3. Click "Authorize"
4. Enter device name
5. Assign playlist
6. Save

---

### Display Settings

**Device Name:**
- Identifies display in admin panel
- Examples: "Living Room", "Office Lobby", "Kitchen Display"
- Can rename anytime

**Assigned Playlist:**
- Which playlist this display shows
- Can change anytime
- Updates immediately via WebSocket

**Status:**
- **Authorized** - Active, can display slideshow
- **Pending** - Waiting for authorization
- **Offline** - Not connected

**Actions:**
- **Refresh Browser** - Force browser reload
- **Clear Cache** - Clear IndexedDB, force re-download
- **Deauthorize** - Revoke access
- **Delete** - Remove device completely

---

### Display Resolution

**Auto-Detection:**
- System automatically detects display resolution on first load
- Shown in admin panel (e.g., "1080×1920")
- Used to select optimal playlist variant

**Manual Override:**
- Not currently supported
- System uses actual browser viewport size
- Accounts for device pixel ratio

---

### Display Modes per Device

**Global Setting:**
- Set on playlist level
- All displays using that playlist get same mode

**Future:** Per-device display mode override

---

## Network Configuration

### Port Configuration

**Change Ports:**

Edit `.env`:
```bash
FRONTEND_PORT=8080  # Change from 3003
BACKEND_PORT=8002   # Change from 8001
```

**Restart:**
```bash
docker compose down
docker compose up -d
```

**Update URLs:**
- Access frontend: `http://YOUR_IP:8080`
- Backend API: `http://YOUR_IP:8002`
- Update `SERVER_BASE_URL` to match new backend port

---

### Firewall Rules

**UFW (Ubuntu/Debian):**

```bash
# Allow frontend
sudo ufw allow 3003/tcp

# Allow backend (if accessed directly)
sudo ufw allow 8001/tcp

# Allow SSH (important!)
sudo ufw allow 22/tcp

# Enable firewall
sudo ufw enable
```

**Firewalld (RHEL/CentOS):**

```bash
sudo firewall-cmd --permanent --add-port=3003/tcp
sudo firewall-cmd --permanent --add-port=8001/tcp
sudo firewall-cmd --reload
```

---

### CORS Configuration

**For custom frontends or API access:**

Edit `.env`:
```bash
CORS_ORIGINS=http://localhost:3000,http://192.168.1.50:3000,https://mysite.com
```

**Multiple origins:** Comma-separated, no spaces

---

### WebSocket Configuration

**WebSocket URL Pattern:**
```
ws://YOUR_SERVER_IP:3003/api/ws/device  (for display devices)
ws://YOUR_SERVER_IP:3003/api/ws/admin   (for admin panel)
```

**Reverse Proxy WebSocket Support:**

Nginx example:
```nginx
location /api/ws/ {
    proxy_pass http://backend:8001;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_read_timeout 86400;  # 24 hour timeout
}
```

---

### HTTPS / SSL Configuration

**Using Nginx Reverse Proxy:**

```nginx
server {
    listen 443 ssl http2;
    server_name photos.yourdomain.com;
    
    ssl_certificate /etc/letsencrypt/live/photos.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/photos.yourdomain.com/privkey.pem;
    
    # Modern SSL configuration
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    
    # Proxy to Glowworm
    location / {
        proxy_pass http://localhost:3003;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # WebSocket support
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

**Update .env:**
```bash
SERVER_BASE_URL=https://photos.yourdomain.com
```

---

## Advanced Configuration

### Celery Background Tasks

**Redis Configuration:**

Default setup uses Redis for task queue. Usually no configuration needed.

**Custom Redis:**

Edit `docker-compose.yml`:
```yaml
services:
  celery:
    environment:
      - CELERY_BROKER_URL=redis://custom-redis:6379/0
```

---

### Database Tuning

**For large image libraries (50,000+ images):**

Edit `docker-compose.yml`:
```yaml
services:
  mysql:
    command: >
      --max_connections=200
      --innodb_buffer_pool_size=1G
      --query_cache_size=64M
      --query_cache_type=1
```

**Requires:** Restart MySQL container

---

### Image Processing Configuration

**Backend code configuration** (requires code changes):

`backend/services/image_processor.py`:

```python
# Thumbnail size
THUMBNAIL_SIZE = (400, 400)

# Variant quality
VARIANT_QUALITY = 85  # JPEG quality (0-100)

# Supported formats
SUPPORTED_FORMATS = ['jpg', 'jpeg', 'png', 'gif', 'webp', 'heic', 'mpo']

# Max upload size (MB)
MAX_UPLOAD_SIZE = 100
```

---

### Service Worker Configuration

**Frontend configuration:**

`frontend/public/service-worker.js`:

```javascript
// Cache name version
const CACHE_VERSION = 'v1';

// IndexedDB configuration
const IDB_NAME = 'glowworm_image_cache';
const IDB_VERSION = 1;

// Cache expiration (milliseconds)
const CACHE_EXPIRATION = 7 * 24 * 60 * 60 * 1000; // 7 days
```

**Changes require:** Frontend rebuild

---

### Logging Configuration

**Backend Logging:**

Edit `.env`:
```bash
LOG_LEVEL=INFO  # DEBUG, INFO, WARNING, ERROR
```

**View Logs:**
```bash
docker compose logs -f backend
```

**Log to File:**

Edit `docker-compose.yml`:
```yaml
services:
  backend:
    volumes:
      - ./logs:/app/logs
```

Then update backend to write to `/app/logs/backend.log`

---

### Storage Locations

**Docker Volumes:**

```yaml
volumes:
  - ./data/mysql:/var/lib/mysql          # Database
  - ./data/uploads:/app/uploads          # Images
  - ./backend/alembic:/app/alembic:ro    # Migrations
```

**Change upload location:**

Edit `.env`:
```bash
UPLOAD_DIRECTORY=/mnt/external-drive/glowworm-uploads
```

Edit `docker-compose.yml`:
```yaml
volumes:
  - /mnt/external-drive/glowworm-uploads:/app/uploads
```

---

### Timezone Configuration

**Set Server Timezone:**

```bash
# Check current timezone
docker compose exec backend date

# Set timezone (Docker)
# Edit docker-compose.yml:
services:
  backend:
    environment:
      - TZ=America/New_York
  celery:
    environment:
      - TZ=America/New_York
```

**Restart:**
```bash
docker compose down
docker compose up -d
```

**Verify:**
```bash
docker compose exec backend date
# Should show correct timezone
```

---

### Session Configuration

**Session Duration:**

Backend code (`backend/api/auth.py`):

```python
# Session expiration
SESSION_EXPIRE_HOURS = 24  # Hours until logout
```

**Cookie Settings:**

```python
# Secure cookies (HTTPS only)
SECURE_COOKIES = True  # Set False for HTTP

# SameSite policy
COOKIE_SAMESITE = "Lax"  # Or "Strict" for tighter security
```

---

## Web Interface Settings

Accessible from admin panel after login.

### System → General

**Default Display Time:**
- How long each image shows
- Default: 30 seconds
- Range: 5-300 seconds
- Applies to new playlists (existing playlists keep their settings)

**Server Base URL:**
- Backend API base URL
- Must match `.env` setting
- Used by frontend to make API calls
- **Don't change** unless you know what you're doing

**Upload Directory:**
- Path where images are stored
- Relative to backend container
- **Don't change** without migrating existing images

---

### System → Displays

**Target Resolutions:**
- View detected display resolutions
- Generate optimized playlist variants
- Manage resolution-specific settings

**Generate Variants:**
- Click button to create resolution-specific playlists
- Improves performance and quality
- Recommended for frequently-used resolutions

---

### System → Database (Native Only)

**MySQL Settings:**
- Host, port, username, password
- Connection pool settings
- Query timeout

**Not shown in Docker** (uses environment variables)

---

## Display Device Configuration

### Browser Settings

**Recommended Chromium Flags:**

```bash
# In Raspberry Pi autostart script:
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
  --disable-gpu-compositing \  # Add if performance issues
  "http://YOUR_SERVER_IP:3003/display"
```

---

### Performance Tuning

**Raspberry Pi GPU Memory:**

```bash
sudo nano /boot/firmware/config.txt
```

**Add:**
```bash
[all]
gpu_mem=128  # Or 256 for Pi 5
```

**Overclock Pi 5 (optional):**
```bash
arm_freq=2400
gpu_freq=800
over_voltage=2
```

---

### Auto-Start Configuration

**Openbox Autostart:**

```bash
nano ~/.config/openbox/autostart
```

**Content:**
```bash
#!/bin/bash

# Disable screen blanking
xset s off
xset -dpms
xset s noblank

# Hide cursor
unclutter -idle 5 &

# Start browser
chromium-browser --kiosk "http://YOUR_SERVER_IP:3003/display"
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

---

### Cache Configuration

**IndexedDB Settings:**

In display device browser console:

```javascript
// Check storage quota
navigator.storage.estimate().then(est => {
  console.log('Quota:', est.quota / (1024*1024*1024), 'GB');
  console.log('Usage:', est.usage / (1024*1024*1024), 'GB');
});

// Request persistent storage (prevents eviction)
navigator.storage.persist().then(persistent => {
  console.log('Persistent storage:', persistent);
});
```

**Preload Configuration:**

`frontend/src/services/PreloadManager.ts`:

```typescript
private config = {
  maxConcurrentDownloads: 3,     // Parallel downloads
  maxDownloadRate: 5,            // Images per second
  retryAttempts: 3,              // Failed download retries
  retryDelay: 1000,              // Initial retry delay (ms)
  maxRetryDelay: 10000,          // Max retry delay (ms)
  retryMultiplier: 2             // Exponential backoff
};
```

---

## Network Configuration

### Local Network Setup

**Static IP (Recommended):**

**Router Configuration:**
1. Access router admin panel
2. Find DHCP reservations / static IP settings
3. Assign static IP to server's MAC address
4. Example: 192.168.1.100

**Or Set Static IP on Server:**

```bash
# Ubuntu/Debian
sudo nano /etc/netplan/01-netcfg.yaml
```

```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

```bash
sudo netplan apply
```

---

### DNS Configuration

**Access by hostname instead of IP:**

**Option 1: Router DNS (Easiest)**
- Configure hostname in router settings
- Access: `http://glowworm.local:3003`

**Option 2: mDNS/Avahi (Raspberry Pi)**
```bash
sudo apt install avahi-daemon
sudo systemctl enable avahi-daemon
```

Access: `http://raspberrypi.local:3003`

**Option 3: /etc/hosts (Each Device)**
```bash
# Add to /etc/hosts on each device
192.168.1.100  glowworm.local
```

---

### Remote Access via VPN

**Recommended: WireGuard**

**Benefits:**
- Encrypted connection
- Access from anywhere
- No port forwarding needed
- Secure by default

**Setup:**
1. Install WireGuard on server
2. Configure VPN network (e.g., 10.0.0.0/24)
3. Install WireGuard client on phone/laptop
4. Connect to VPN
5. Access: `http://10.0.0.1:3003`

See: [Network & Remote Access](Network-and-Remote-Access) for detailed setup

---

### Reverse Proxy Setup

**Nginx Proxy Manager (GUI, Easiest):**

1. Install NPM via Docker
2. Connect to Glowworm network:
   ```bash
   docker network connect glowworm_glowworm-network <npm-container>
   ```
3. Create proxy host:
   - Domain: `photos.yourdomain.com`
   - Forward to: `glowworm-frontend:3003`
   - Enable WebSocket support
   - Request SSL certificate

4. Update `.env`:
   ```bash
   SERVER_BASE_URL=https://photos.yourdomain.com
   ```

**Benefits:**
- Clean URLs (no port numbers)
- HTTPS encryption
- Custom domain
- Automatic SSL renewal

---

## Advanced Configuration

### Rate Limiting

**API Rate Limits:**

Backend configuration:

```python
# backend/api/rate_limiting.py

# Device daemon polling
DAEMON_RATE_LIMIT = "20/minute"

# Image upload
UPLOAD_RATE_LIMIT = "100/hour"

# General API
API_RATE_LIMIT = "1000/hour"
```

---

### Image Optimization Settings

**JPEG Quality:**

```python
# backend/services/image_processor.py

THUMBNAIL_QUALITY = 85
VARIANT_QUALITY = 90
ORIGINAL_QUALITY = 95  # For serving originals
```

**Thumbnail Size:**

```python
THUMBNAIL_SIZE = (400, 400)  # pixels
```

**Variant Sizes:**

```python
VARIANT_CONFIGS = {
    'portrait_2k': (1080, 1920),
    'portrait_4k': (2160, 3840),
    'landscape_1080p': (1920, 1080),
    'landscape_2k': (2560, 1440),
}
```

---

### Background Task Scheduling

**Celery Beat Schedule:**

Configure periodic tasks:

```python
# backend/celery_worker.py

CELERYBEAT_SCHEDULE = {
    'evaluate-schedules': {
        'task': 'tasks.evaluate_schedules',
        'schedule': 60.0,  # Every 60 seconds
    },
    'cleanup-old-logs': {
        'task': 'tasks.cleanup_logs',
        'schedule': crontab(hour=3, minute=0),  # Daily at 3 AM
    },
}
```

---

### Database Connection Pool

**For high-traffic deployments:**

```python
# backend/models/database.py

engine = create_engine(
    DATABASE_URL,
    pool_size=20,        # Number of persistent connections
    max_overflow=10,     # Additional connections if needed
    pool_timeout=30,     # Wait time for available connection
    pool_recycle=3600    # Recycle connections every hour
)
```

---

## Configuration Best Practices

### Security

✅ **Use strong passwords** (32+ characters)  
✅ **Enable HTTPS** in production  
✅ **Use VPN** for remote access  
✅ **Change default SECRET_KEY**  
✅ **Regular security updates** (Docker images)  
✅ **Restrict network access** (firewall rules)  
✅ **Backup `.env` file** securely  

---

### Performance

✅ **Use static IP** for server  
✅ **Enable variant generation** for your display resolutions  
✅ **Set appropriate cache sizes** (monitor usage)  
✅ **Use SSD storage** for uploads (vs HDD)  
✅ **Monitor resource usage** (CPU, RAM, disk)  
✅ **Optimize images** before upload (resize large files)  

---

### Reliability

✅ **Regular backups** (database + images)  
✅ **Monitor disk space** (don't fill up)  
✅ **Check container health** weekly  
✅ **Update regularly** (security + features)  
✅ **Test restore procedures** (verify backups work)  
✅ **Document custom changes** (for future reference)  

---

## Configuration Checklist

After installation, configure these:

- [ ] Set strong passwords in `.env`
- [ ] Configure SERVER_BASE_URL correctly
- [ ] Set server timezone
- [ ] Configure firewall rules
- [ ] Set up reverse proxy (if production)
- [ ] Enable HTTPS (if production)
- [ ] Create backup strategy
- [ ] Set default display time
- [ ] Generate display variants
- [ ] Test from display device
- [ ] Verify WebSocket connection
- [ ] Test image upload
- [ ] Test playlist creation
- [ ] Monitor resource usage

---

## Troubleshooting Configuration

**Changes not taking effect:**
```bash
# Restart containers to apply .env changes
docker compose down
docker compose up -d
```

**Can't access after config change:**
```bash
# Check container logs
docker compose logs backend
docker compose logs frontend

# Verify containers are running
docker compose ps
```

**Database connection errors:**
```bash
# Verify MySQL password in .env matches docker-compose.yml
# Check MYSQL_PASSWORD and MYSQL_ROOT_PASSWORD

# Test database connection
docker compose exec backend python -c "from models.database import engine; print(engine.connect())"
```

---

## Next Steps

**Related Pages:**
- **[Installation](Installation)** - Initial setup
- **[Upgrading](Upgrading)** - Version updates
- **[Network & Remote Access](Network-and-Remote-Access)** - Advanced networking
- **[Performance & Optimization](Performance-and-Optimization)** - Tuning
- **[Security & User Management](Security-and-User-Management)** - Hardening

**Need help?** → **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)**

