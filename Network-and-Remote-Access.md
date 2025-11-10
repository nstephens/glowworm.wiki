# Network & Remote Access

Configure network access patterns and enable remote management.

---

## Table of Contents

1. [Local Network Setup](#local-network-setup)
2. [Remote Access Options](#remote-access-options)
3. [Reverse Proxy Setup](#reverse-proxy-setup)
4. [VPN Access](#vpn-access)
5. [Port Forwarding](#port-forwarding-not-recommended)
6. [Security Best Practices](#security-best-practices)

---

## Local Network Setup

### Basic LAN Access

**Default configuration** allows access from any device on your local network.

**Server:**
```bash
# Find server IP
hostname -I
# Example output: 192.168.1.100
```

**Access Points:**
```
Admin Panel:  http://192.168.1.100:3003
Display URL:  http://192.168.1.100:3003/display
Backend API:  http://192.168.1.100:8001/api
```

---

### Static IP (Recommended)

**Why static IP?**
- URL doesn't change after router restart
- Easier for display device configuration
- Simplifies troubleshooting
- Required for reliable operation

---

#### Method 1: DHCP Reservation (Easiest)

**Configure in router:**
1. Access router admin panel (usually http://192.168.1.1)
2. Find DHCP settings
3. Look for "DHCP Reservations" or "Static Leases"
4. Add reservation:
   - MAC Address: Your server's MAC (from `ip addr`)
   - IP Address: Desired static IP (e.g., 192.168.1.100)
5. Save settings
6. Reboot server
7. Verify IP: `hostname -I`

**Advantages:**
- No server configuration needed
- Survives OS reinstalls
- Centrally managed

---

#### Method 2: Static IP on Server

**Ubuntu/Debian (Netplan):**

```bash
sudo nano /etc/netplan/01-netcfg.yaml
```

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:  # Or your interface name
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      routes:
        - to: default
          via: 192.168.1.1  # Your router IP
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```

**Apply:**
```bash
sudo netplan apply
```

**Verify:**
```bash
ip addr show
# Should show: 192.168.1.100
```

---

**Raspberry Pi OS (dhcpcd):**

```bash
sudo nano /etc/dhcpcd.conf
```

**Add:**
```bash
interface eth0
static ip_address=192.168.1.100/24
static routers=192.168.1.1
static domain_name_servers=8.8.8.8 1.1.1.1
```

**Restart:**
```bash
sudo systemctl restart dhcpcd
```

---

### Hostname Access (mDNS)

**Access by name instead of IP:**

**Enable Avahi (Linux/Raspberry Pi):**
```bash
sudo apt install avahi-daemon
sudo systemctl enable avahi-daemon
sudo systemctl start avahi-daemon
```

**Set hostname:**
```bash
sudo hostnamectl set-hostname glowworm
```

**Access:**
```
http://glowworm.local:3003
```

**Works on:**
- ✅ macOS (built-in)
- ✅ Linux (with avahi-daemon)
- ✅ Windows (with Bonjour/iTunes installed)
- ❌ Android (usually no mDNS support)

---

## Remote Access Options

### Comparison

| Method | Security | Ease of Setup | Performance | Cost |
|--------|----------|---------------|-------------|------|
| VPN (WireGuard) | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Free |
| Reverse Proxy (SSL) | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Free |
| Port Forwarding | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Free |
| Cloudflare Tunnel | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | Free |
| Tailscale | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Free |

**Recommendation:** VPN (WireGuard or Tailscale) for security + ease

---

## Reverse Proxy Setup

### Using Nginx Proxy Manager (Recommended)

**Why NPM?**
- ✅ Web-based GUI (no config files)
- ✅ Automatic SSL certificates
- ✅ Easy to manage
- ✅ WebSocket support built-in

---

#### Step 1: Install Nginx Proxy Manager

**Docker Compose:**

```bash
# Create separate directory
mkdir ~/nginx-proxy-manager && cd ~/nginx-proxy-manager

# Create docker-compose.yml
nano docker-compose.yml
```

**Content:**
```yaml
version: '3'
services:
  app:
    image: 'jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      - '80:80'      # HTTP
      - '443:443'    # HTTPS
      - '81:81'      # Admin UI
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
```

**Start:**
```bash
docker compose up -d
```

**Access NPM:**
```
http://YOUR_SERVER_IP:81
Default login: admin@example.com / changeme
```

---

#### Step 2: Connect to Glowworm Network

```bash
# Find NPM container name
docker ps | grep nginx-proxy-manager

# Connect to Glowworm network
docker network connect glowworm_glowworm-network <container-name>
```

---

#### Step 3: Create Proxy Host

**In NPM Web UI:**

1. **Hosts → Add Proxy Host**

2. **Details Tab:**
   - Domain Names: `photos.yourdomain.com`
   - Scheme: `http`
   - Forward Hostname/IP: `glowworm-frontend`
   - Forward Port: `3003`
   - Cache Assets: ✅ ON
   - Block Common Exploits: ✅ ON
   - Websockets Support: ✅ ON

3. **SSL Tab:**
   - SSL Certificate: Request New Let's Encrypt Certificate
   - Email: your@email.com
   - Force SSL: ✅ ON
   - HTTP/2 Support: ✅ ON

4. **Save**

**Done!** Access at: `https://photos.yourdomain.com`

---

#### Step 4: Update Glowworm Configuration

**Edit `.env`:**
```bash
SERVER_BASE_URL=https://photos.yourdomain.com
```

**Restart:**
```bash
cd ~/glowworm  # Or your Glowworm directory
docker compose down
docker compose up -d
```

---

### Using Caddy (Alternative)

**Caddy auto-SSL config:**

```caddyfile
photos.yourdomain.com {
    reverse_proxy glowworm-frontend:3003
}
```

**That's it!** Caddy handles SSL automatically.

---

### Using Standard Nginx

**Manual Nginx configuration:**

```bash
sudo nano /etc/nginx/sites-available/glowworm
```

```nginx
server {
    listen 80;
    server_name photos.yourdomain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name photos.yourdomain.com;
    
    # SSL (get certificates first via certbot)
    ssl_certificate /etc/letsencrypt/live/photos.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/photos.yourdomain.com/privkey.pem;
    
    # Security headers
    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    
    # Proxy to Glowworm
    location / {
        proxy_pass http://localhost:3003;
        proxy_http_version 1.1;
        
        # Headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # WebSocket support
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 86400;
    }
}
```

**Enable site:**
```bash
sudo ln -s /etc/nginx/sites-available/glowworm /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

**Get SSL certificate:**
```bash
sudo certbot --nginx -d photos.yourdomain.com
```

---

## VPN Access

### Option 1: WireGuard (Recommended)

**Why WireGuard?**
- ✅ Modern, fast, secure
- ✅ Simple configuration
- ✅ Cross-platform clients
- ✅ Low overhead
- ✅ Better than OpenVPN

---

#### Install WireGuard on Server

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install wireguard
```

**Generate keys:**
```bash
# Server keys
wg genkey | tee server_private.key | wg pubkey > server_public.key

# Client keys (for each device)
wg genkey | tee client_private.key | wg pubkey > client_public.key
```

---

#### Configure WireGuard Server

```bash
sudo nano /etc/wireguard/wg0.conf
```

```ini
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = <server_private_key>

# Enable IP forwarding
PostUp = sysctl -w net.ipv4.ip_forward=1
PostDown = sysctl -w net.ipv4.ip_forward=0

[Peer]
# Client 1 (your laptop)
PublicKey = <client1_public_key>
AllowedIPs = 10.0.0.2/32

[Peer]
# Client 2 (your phone)
PublicKey = <client2_public_key>
AllowedIPs = 10.0.0.3/32
```

**Start WireGuard:**
```bash
sudo wg-quick up wg0
sudo systemctl enable wg-quick@wg0
```

**Open firewall:**
```bash
sudo ufw allow 51820/udp
```

---

#### Configure WireGuard Client

**Client config:**
```ini
[Interface]
PrivateKey = <client_private_key>
Address = 10.0.0.2/24
DNS = 8.8.8.8

[Peer]
PublicKey = <server_public_key>
Endpoint = YOUR_PUBLIC_IP:51820
AllowedIPs = 10.0.0.0/24, 192.168.1.0/24  # VPN + LAN
PersistentKeepalive = 25
```

**Install client:**
- Windows: https://www.wireguard.com/install/
- macOS: App Store → WireGuard
- Linux: `sudo apt install wireguard`
- iOS/Android: WireGuard app from store

**Connect:**
1. Import client config
2. Activate VPN connection
3. Access Glowworm: `http://10.0.0.1:3003` or `http://192.168.1.100:3003`

---

### Option 2: Tailscale (Easiest VPN)

**Zero-configuration VPN:**

**Install on server:**
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

**Install on client:**
- Download Tailscale app for your platform
- Sign in with same account

**Access Glowworm:**
```
http://SERVER_TAILSCALE_IP:3003
# Find IP in Tailscale admin panel
```

**Benefits:**
- ✅ No port forwarding needed
- ✅ No firewall configuration
- ✅ Automatic NAT traversal
- ✅ Works from anywhere
- ✅ Free for personal use (up to 20 devices)

---

### Option 3: OpenVPN

**Older, but widely supported:**

**Install:**
```bash
# Use a script for easy setup
wget https://git.io/vpn -O openvpn-install.sh
bash openvpn-install.sh
```

**Follow prompts** to configure.

**Generate client config:**
```bash
bash openvpn-install.sh
# Choose "Add a new user"
```

**Client setup:**
- Install OpenVPN client
- Import .ovpn file
- Connect to VPN
- Access: `http://10.8.0.1:3003` (default OpenVPN network)

---

## Reverse Proxy Setup

### Benefits of Reverse Proxy

**Clean URLs:**
- ❌ Before: `http://192.168.1.100:3003`
- ✅ After: `https://photos.yourdomain.com`

**Additional Benefits:**
- ✅ HTTPS/SSL encryption (secure)
- ✅ No port numbers in URL
- ✅ Single entry point for multiple services
- ✅ Load balancing (future)
- ✅ Caching (performance boost)

---

### Prerequisites

**You need:**
- Domain name (e.g., `yourdomain.com`)
- DNS A record pointing to your server's public IP
- Port 80/443 accessible (or use Cloudflare)

---

### Nginx Proxy Manager Setup

**See: [Reverse Proxy Setup](#reverse-proxy-setup) section above for detailed NPM instructions**

**Quick version:**
1. Install NPM via Docker
2. Connect to Glowworm network
3. Create proxy host (yourdomain.com → glowworm-frontend:3003)
4. Request SSL certificate
5. Update `.env` SERVER_BASE_URL
6. Done!

---

### Cloudflare Tunnel (No Port Opening)

**Bypass port forwarding entirely!**

**Setup:**

```bash
# Install cloudflared
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -o cloudflared
sudo mv cloudflared /usr/local/bin/
sudo chmod +x /usr/local/bin/cloudflared

# Login to Cloudflare
cloudflared tunnel login

# Create tunnel
cloudflared tunnel create glowworm

# Configure tunnel
nano ~/.cloudflared/config.yml
```

**Config:**
```yaml
tunnel: <tunnel-id>
credentials-file: /home/user/.cloudflared/<tunnel-id>.json

ingress:
  - hostname: photos.yourdomain.com
    service: http://localhost:3003
  - service: http_status:404
```

**Start tunnel:**
```bash
cloudflared tunnel run glowworm
```

**Install as service:**
```bash
sudo cloudflared service install
sudo systemctl start cloudflared
sudo systemctl enable cloudflared
```

**Benefits:**
- ✅ No port forwarding needed
- ✅ No dynamic DNS needed
- ✅ Cloudflare CDN included
- ✅ DDoS protection
- ✅ Free tier available

---

## VPN Access

### Comparison of VPN Solutions

**WireGuard:**
- **Speed:** ⭐⭐⭐⭐⭐ (fastest)
- **Security:** ⭐⭐⭐⭐⭐ (modern crypto)
- **Setup:** ⭐⭐⭐ (moderate)
- **Compatibility:** ⭐⭐⭐⭐ (most platforms)

**Tailscale:**
- **Speed:** ⭐⭐⭐⭐⭐ (WireGuard-based)
- **Security:** ⭐⭐⭐⭐⭐
- **Setup:** ⭐⭐⭐⭐⭐ (easiest!)
- **Compatibility:** ⭐⭐⭐⭐⭐ (all platforms)
- **Limits:** Free for 20 devices

**OpenVPN:**
- **Speed:** ⭐⭐⭐ (slower than WireGuard)
- **Security:** ⭐⭐⭐⭐ (proven)
- **Setup:** ⭐⭐ (complex)
- **Compatibility:** ⭐⭐⭐⭐⭐ (universal)

**Recommendation:** Start with **Tailscale** (easiest), switch to **WireGuard** if you need more control.

---

### VPN Use Cases

**Work Remotely:**
- Manage Glowworm from office/travel
- Upload images from anywhere
- Monitor displays remotely

**Multiple Sites:**
- Central server in one location
- Displays in multiple locations
- VPN connects all sites

**Security:**
- Encrypted access to admin panel
- No exposure to public internet
- Protected from attacks

---

## Port Forwarding (Not Recommended)

> ⚠️ **Security Warning:** Port forwarding exposes your server to the internet. Only use if you understand the risks and implement proper security.

### Why Not Recommended?

- ❌ Exposes server to attacks
- ❌ No encryption (unless using HTTPS)
- ❌ Public IP changes (need dynamic DNS)
- ❌ ISP may block ports
- ❌ Difficult to secure properly

**Better alternatives:** VPN, Cloudflare Tunnel, Tailscale

---

### If You Must Use Port Forwarding

**Required security measures:**

1. **✅ MUST use HTTPS/SSL** (via reverse proxy)
2. **✅ MUST use strong passwords**
3. **✅ MUST configure fail2ban** (brute-force protection)
4. **✅ MUST monitor logs** for intrusions
5. **✅ MUST keep system updated**

**Configuration:**

**Router Port Forwarding:**
1. Access router admin panel
2. Find "Port Forwarding" or "Virtual Server"
3. Add rules:
   - External Port: 443 → Internal: 192.168.1.100:443 (HTTPS)
   - External Port: 80 → Internal: 192.168.1.100:80 (HTTP redirect)
4. Save and apply

**Dynamic DNS (if IP changes):**
- Use: No-IP, DuckDNS, Cloudflare
- Update A record when public IP changes
- Or use router's built-in DDNS

**Firewall Rules:**
```bash
# Only allow HTTPS
sudo ufw allow 443/tcp
sudo ufw deny 80/tcp  # Or redirect to 443
sudo ufw enable
```

---

## Security Best Practices

### SSL/TLS Configuration

**Minimum TLS version:**
```nginx
ssl_protocols TLSv1.2 TLSv1.3;
```

**Strong ciphers:**
```nginx
ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
ssl_prefer_server_ciphers on;
```

**HSTS header:**
```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

---

### Firewall Configuration

**Principle of least privilege:**

```bash
# Default deny
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow only what's needed
sudo ufw allow 22/tcp      # SSH (secure remote access)
sudo ufw allow 443/tcp     # HTTPS (if using reverse proxy)
sudo ufw allow 51820/udp   # WireGuard (if using VPN)

# Enable
sudo ufw enable
```

**Verify:**
```bash
sudo ufw status verbose
```

---

### Fail2Ban (Intrusion Prevention)

**Protect against brute-force attacks:**

```bash
# Install
sudo apt install fail2ban

# Configure
sudo nano /etc/fail2ban/jail.local
```

```ini
[DEFAULT]
bantime = 3600      # Ban for 1 hour
findtime = 600      # 10 minute window
maxretry = 5        # 5 failed attempts = ban

[nginx-http-auth]
enabled = true
port = http,https
logpath = /var/log/nginx/error.log
```

**Start:**
```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

**Check bans:**
```bash
sudo fail2ban-client status
```

---

### SSH Hardening

**Disable password authentication:**

```bash
sudo nano /etc/ssh/sshd_config
```

```bash
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
```

**Restart SSH:**
```bash
sudo systemctl restart sshd
```

**Use SSH keys only** for authentication.

---

### Regular Security Updates

**Ubuntu/Debian:**
```bash
# Update packages
sudo apt update && sudo apt upgrade -y

# Update Docker images
cd ~/glowworm
docker compose pull
docker compose up -d
```

**Enable automatic security updates:**
```bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

---

## Monitoring Network Access

### Check Active Connections

```bash
# See who's connected
docker compose exec backend netstat -tn | grep :8001

# Or use ss
ss -tn | grep :8001
```

---

### Monitor Logs

**Access logs:**
```bash
# Backend API access
docker compose logs backend | grep "GET\|POST"

# WebSocket connections
docker compose logs backend | grep "websocket"
```

**Failed login attempts:**
```bash
docker compose logs backend | grep "401\|403"
```

---

### Intrusion Detection

**Check for suspicious activity:**
```bash
# Unusual IP addresses
docker compose logs backend | grep "POST /api" | awk '{print $1}' | sort | uniq -c | sort -rn

# Failed authentication
docker compose logs backend | grep "Unauthorized\|Forbidden"

# Unusual user agents
docker compose logs backend | grep "User-Agent" | sort | uniq
```

---

## Network Troubleshooting

### "Cannot access from outside network"

**Check:**
1. **Router port forwarding** configured correctly
2. **Public IP** is correct (check: https://ifconfig.me)
3. **Dynamic DNS** updated (if IP changes)
4. **Firewall** allows port 443
5. **ISP blocking** port? (some ISPs block 80/443)

**Test from outside:**
```bash
# Use mobile hotspot (4G/5G, not WiFi)
curl -I https://photos.yourdomain.com
# Should return: HTTP 200 OK
```

---

### "WebSocket not working through reverse proxy"

**Check Nginx config:**
```nginx
# These headers are REQUIRED
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
proxy_read_timeout 86400;  # Long timeout for persistent connections
```

**Test WebSocket:**
```javascript
// Browser console
const ws = new WebSocket('wss://photos.yourdomain.com/api/ws/device');
ws.onopen = () => console.log('Connected!');
ws.onerror = (e) => console.error('Failed:', e);
```

---

### "Slow performance over internet"

**Expected:**
- LAN access: <10ms latency
- Internet access: 50-200ms latency
- Admin panel: Noticeable delay over internet

**Display devices should be on LAN:**
- Displays need low latency for smooth playback
- Cache system helps but initial load slow over internet

**Solutions:**
- Use VPN to make displays appear on LAN
- Or deploy server at display location
- Or use CDN for image serving (future feature)

---

## Best Practices Summary

### Do's ✅

✅ **Use static IP** for server  
✅ **Use VPN** for remote access  
✅ **Use HTTPS** if exposing to internet  
✅ **Use strong passwords** everywhere  
✅ **Keep systems updated** (security patches)  
✅ **Monitor access logs** regularly  
✅ **Use firewall** (block unused ports)  
✅ **Test backups** periodically  

---

### Don'ts ❌

❌ **Don't use port forwarding** without HTTPS  
❌ **Don't use default passwords**  
❌ **Don't expose raw ports** to internet  
❌ **Don't skip SSL certificates**  
❌ **Don't forget firewall rules**  
❌ **Don't use admin/admin** credentials  
❌ **Don't ignore security updates**  

---

## Example Network Topologies

### Topology 1: Simple Home Setup

```
┌─────────────────┐
│  Home Router    │
│  192.168.1.1    │
└────────┬────────┘
         │
    ┌────┴─────────────────┬──────────────────┐
    │                      │                  │
┌───┴────┐           ┌─────┴──────┐    ┌─────┴──────┐
│ Server │           │ Display 1  │    │ Display 2  │
│ Pi 5   │           │ Pi 4       │    │ Old Laptop │
│ .100   │           │ .101       │    │ .102       │
└────────┘           └────────────┘    └────────────┘

Access: http://192.168.1.100:3003 (from any device)
```

---

### Topology 2: Remote Access via VPN

```
                    ┌─────────────┐
                    │  Internet   │
                    └──────┬──────┘
                           │
                    ┌──────┴──────┐
                    │  WireGuard  │
                    │  VPN Server │
                    └──────┬──────┘
                           │
         ┌─────────────────┼─────────────────┐
         │                 │                 │
    ┌────┴────┐      ┌─────┴─────┐    ┌─────┴─────┐
    │ Server  │      │ Your      │    │ Your      │
    │ at Home │      │ Laptop    │    │ Phone     │
    │ LAN     │      │ Anywhere  │    │ Anywhere  │
    └─────────┘      └───────────┘    └───────────┘

VPN Network: 10.0.0.0/24
Access: http://10.0.0.1:3003 (appears local!)
```

---

### Topology 3: Production with Reverse Proxy

```
                    ┌─────────────┐
                    │  Internet   │
                    └──────┬──────┘
                           │
                    ┌──────┴──────┐
                    │   Nginx     │
                    │   Proxy     │
                    │   Port 443  │
                    └──────┬──────┘
                           │
                    ┌──────┴──────────────────┐
                    │  Glowworm Frontend     │
                    │  (Docker Network)       │
                    │  Port 3003 (internal)   │
                    └──────┬──────────────────┘
                           │
                    ┌──────┴──────────────────┐
                    │  Glowworm Backend      │
                    │  Port 8001 (internal)   │
                    └─────────────────────────┘

External: https://photos.yourdomain.com
Internal: http://glowworm-frontend:3003
```

---

## Next Steps

**Local Network:**
- **[Installation](Installation)** - Get started
- **[Configuration](Configuration)** - Set up static IP

**Remote Access:**
- **Choose method:** VPN (recommended) or Reverse Proxy
- **Follow setup guide** for chosen method
- **Test access** from outside network
- **Configure security** (SSL, firewall, fail2ban)

**Security:**
- **[Security & User Management](Security-and-User-Management)** - Hardening guide
- **Enable HTTPS** if internet-facing
- **Use VPN** for safest remote access

**Need help?**
- **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** - Common issues

