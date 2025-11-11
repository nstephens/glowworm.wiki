# Security & User Management

Secure your Glowworm installation and manage user access.

---

## Table of Contents

1. [Security Overview](#security-overview)
2. [User Roles & Permissions](#user-roles--permissions)
3. [Creating Users](#creating-users)
4. [Display Device Security](#display-device-security)
5. [Network Security](#network-security)
6. [Hardening Guide](#hardening-guide)
7. [Security Checklist](#security-checklist)

---

## Security Overview

### Threat Model

**Potential risks:**
- Unauthorized access to admin panel
- Unauthorized display device registration
- Data breach (image privacy)
- Network attacks (DDoS, brute-force)
- Man-in-the-middle (if using HTTP)

**Protection layers:**
1. **Authentication** - Login required for admin functions
2. **Authorization** - Display devices must be approved
3. **Encryption** - HTTPS for production
4. **Firewall** - Block unused ports
5. **Rate Limiting** - Prevent brute-force attacks
6. **Regular Updates** - Security patches

---

### Security Levels

**Home Network (Low Risk):**
- HTTP acceptable (LAN-only access)
- Basic password security
- Firewall recommended but optional
- Regular backups important

**Public Internet (High Risk):**
- **HTTPS required** (encrypt credentials)
- **Strong passwords mandatory**
- **Firewall critical**
- **Fail2Ban recommended** (brute-force protection)
- **VPN preferred** over port forwarding
- **Regular security audits**

---

## User Roles & Permissions

### Available Roles

**Super Admin**
- **Full system access**
- Can create/delete users
- Can modify system settings
- Can access all features
- Cannot be deleted if last super_admin

**Admin**
- **Content management**
- Upload/manage images
- Create/edit playlists
- Manage display devices
- Create schedules
- **Cannot:** Create users, modify system settings

**User (Planned Feature)**
- **View-only access**
- Browse images
- View playlists
- See display status
- **Cannot:** Modify anything

---

### Role Assignment

**Default first user:**
- Created during setup wizard
- Automatically assigned super_admin role
- Cannot be deleted (system protection)

**Additional users:**
- Created by super_admin only
- Role selected during creation
- Can be promoted/demoted later

---

## Creating Users

### Via Admin Panel

**Super Admin Only**

**Steps:**

1. **Navigate to:** System → Users

2. **Click:** "Create User" button

3. **Enter details:**
   - Username (unique, 3-32 characters)
   - Email (optional but recommended)
   - Password (8+ characters, see requirements below)
   - Confirm password
   - Display name (optional, shown in UI)

4. **Select Role:**
   - Super Admin (full access)
   - Admin (content management)

5. **Click:** "Create User"

6. **✅ User can now log in**

---

### Password Requirements

**Minimum:**
- 8 characters length
- At least one letter
- At least one number

**Recommended:**
- 16+ characters
- Mix of uppercase and lowercase
- Numbers and special characters
- Not a dictionary word
- Not reused from other services
- Use a password manager!

**Example strong password:**
```
Glowworm2025!Photos#Secure  (27 characters, mixed)
```

**Don't use:**
```
admin (too simple)
password123 (too common)
glowworm (related to service)
```

---

### Changing Passwords

**Your own password:**

1. System → Users
2. Find your user
3. Click "Change Password"
4. Enter current password
5. Enter new password
6. Confirm new password
7. Click "Update"
8. ✅ Logged out, login with new password

**Other user's password (super_admin only):**

1. System → Users
2. Find target user
3. Click "Reset Password"
4. Enter new password
5. Give new password to user securely (not via email!)

---

### Deleting Users

**Super Admin Only**

**Steps:**

1. System → Users
2. Find user to delete
3. Click trash icon
4. Confirm deletion
5. ✅ User deleted, cannot login

**Restrictions:**
- Cannot delete yourself
- Cannot delete last super_admin
- User's created content (playlists, schedules) preserved

---

## Display Device Security

### Authorization Workflow

**Security model:**

```
1. Display opens /display endpoint
   ↓
2. System generates random 4-char code
   ↓
3. Code displayed on screen
   ↓
4. Admin must manually authorize
   ↓
5. Device receives token via WebSocket
   ↓
6. Token stored in browser cookie
   ↓
7. Device authenticated for future requests
```

**Security features:**
- Codes expire after 24 hours
- Must be manually authorized (no auto-accept)
- Token unique per device
- Admin can revoke access anytime

---

### Device Token Security

**Token characteristics:**
- 4 characters (alphanumeric)
- Random generation (high entropy)
- Stored in HTTP-only cookie (XSS protection)
- Validated on every API request

**Revoking access:**

1. Displays → Find device
2. Click "Deauthorize" or "Delete"
3. Device loses access immediately
4. Must re-register if access needed again

---

### Display Device Best Practices

✅ **Review pending devices regularly** (don't let unknown devices sit)  
✅ **Use descriptive names** (know which device is which)  
✅ **Deauthorize unused devices** (remove old displays)  
✅ **Monitor connection status** (green = good, red = investigate)  
❌ **Don't authorize unknown devices** (could be attacker)  
❌ **Don't share device tokens** (each device should have unique token)  

---

## Network Security

### HTTPS/SSL Configuration

**For production with internet access: HTTPS is REQUIRED**

**Using Nginx Proxy Manager:**

See: [Network & Remote Access](Network-and-Remote-Access#reverse-proxy-setup)

**Quick version:**
1. Set up reverse proxy
2. Request Let's Encrypt certificate
3. Enable "Force SSL"
4. Update `.env` to use https://

**Benefits:**
- ✅ Encrypted credentials (passwords protected)
- ✅ Encrypted image uploads
- ✅ Man-in-the-middle protection
- ✅ Browser security features enabled

---

### Firewall Configuration

**Principle of least privilege:**

**Only open required ports:**

```bash
# Default deny
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH (for remote management)
sudo ufw allow 22/tcp

# Allow Glowworm frontend (if accessed remotely)
sudo ufw allow 3003/tcp

# Allow HTTPS (if using reverse proxy)
sudo ufw allow 443/tcp

# Enable firewall
sudo ufw enable

# Verify
sudo ufw status verbose
```

**For VPN-only access:**
```bash
# Only allow VPN port
sudo ufw allow 51820/udp  # WireGuard

# Don't allow 3003/8001 directly
# Access via VPN instead
```

---

### Fail2Ban Protection

**Protect against brute-force attacks:**

**Install:**
```bash
sudo apt install fail2ban
```

**Configure for Glowworm:**

```bash
sudo nano /etc/fail2ban/jail.local
```

**Content:**
```ini
[DEFAULT]
bantime = 3600      # Ban for 1 hour
findtime = 600      # 10 minute window
maxretry = 5        # 5 failed attempts = ban

[glowworm-auth]
enabled = true
port = http,https
filter = glowworm-auth
logpath = /var/log/glowworm/access.log
maxretry = 5
```

**Create filter:**

```bash
sudo nano /etc/fail2ban/filter.d/glowworm-auth.conf
```

**Content:**
```ini
[Definition]
failregex = ^<HOST> .* "POST /api/auth/login HTTP.*" 401
ignoreregex =
```

**Start:**
```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

**Check bans:**
```bash
sudo fail2ban-client status glowworm-auth
```

---

### SSH Hardening

**Disable password auth (use keys only):**

```bash
sudo nano /etc/ssh/sshd_config
```

**Configure:**
```bash
# Disable password authentication
PasswordAuthentication no

# Enable key authentication
PubkeyAuthentication yes

# Disable root login
PermitRootLogin no

# Change default port (optional obscurity)
Port 2222
```

**Restart SSH:**
```bash
sudo systemctl restart sshd
```

**Before doing this:** Ensure you have SSH keys set up!

---

## Hardening Guide

### Application Security

**1. Change Default Credentials**

**Immediate after install:**
```bash
# Change admin password
# Admin Panel → System → Users → Change Password

# Change MySQL root password
docker compose exec mysql mysql -u root -p
ALTER USER 'root'@'%' IDENTIFIED BY 'new-secure-password';
FLUSH PRIVILEGES;
exit;

# Update .env with new password
nano .env
# MYSQL_ROOT_PASSWORD=new-secure-password
```

---

**2. Generate Strong SECRET_KEY**

```bash
# Generate new key
openssl rand -base64 64

# Update .env
nano .env
# SECRET_KEY=<new-generated-key>

# Restart containers
docker compose down && docker compose up -d
```

**Note:** Changing SECRET_KEY logs out all users!

---

**3. Restrict Network Access**

```bash
# Edit docker-compose.yml
# Don't expose backend port publicly
services:
  backend:
    ports:
      # - "8001:8001"  # Remove this line
      - "127.0.0.1:8001:8001"  # Localhost only
```

**Frontend proxies API requests** - backend doesn't need public port.

---

**4. Enable HTTPS**

See: [Network & Remote Access](Network-and-Remote-Access#reverse-proxy-setup)

**Required for:**
- Internet-facing deployments
- Production use
- Protecting credentials
- IndexedDB persistent storage (browsers require HTTPS for some features)

---

**5. Configure CORS Properly**

```bash
# .env - Only allow your domains
CORS_ORIGINS=https://photos.yourdomain.com

# Don't use:
CORS_ORIGINS=*  # Allows anyone!
```

---

**6. Regular Updates**

```bash
# Update Docker images (monthly)
docker compose pull
docker compose up -d

# Update OS (weekly)
sudo apt update && sudo apt upgrade -y

# Update daemon (if installed)
sudo /opt/glowworm-daemon/venv/bin/pip install --upgrade glowworm-daemon
sudo systemctl restart glowworm-daemon
```

---

### Database Security

**1. Strong MySQL Passwords**

Use `.env` generated passwords (32+ characters):
```bash
openssl rand -base64 32
```

**2. Restrict MySQL Access**

```yaml
# docker-compose.yml
services:
  mysql:
    # Don't expose port externally
    # ports:
    #   - "3306:3306"  # Remove this
    
    # Internal access only via Docker network
```

**3. Regular Backups**

See: [Backup & Restore](Backup-and-Restore)

Backups are a security measure! Protects against:
- Ransomware
- Accidental deletion
- Database corruption

---

### File System Security

**1. Proper Permissions**

```bash
# Uploads directory (container user UID 1000)
sudo chown -R 1000:1000 data/uploads
sudo chmod 755 data/uploads

# Configuration (your user only)
chmod 600 .env
chmod 644 docker-compose.yml
```

**2. Restrict .env Access**

```bash
# Only owner can read
chmod 600 .env

# Add to .gitignore
echo ".env" >> .gitignore
```

**Never commit `.env` to git!**

---

## Security Best Practices

### Password Management

✅ **Use password manager** (1Password, Bitwarden, KeePass)  
✅ **Unique passwords** for each service  
✅ **16+ character passwords**  
✅ **Enable 2FA** where available (GitHub, cloud storage)  
❌ **Don't reuse passwords**  
❌ **Don't share passwords via email/Slack**  
❌ **Don't write passwords in notes** (plaintext)  

---

### Access Control

✅ **Principle of least privilege** (minimum necessary access)  
✅ **Separate accounts** for different purposes  
✅ **API-specific accounts** (for automation)  
✅ **Regular access reviews** (remove unused accounts)  
❌ **Don't use shared accounts** (one account per person)  
❌ **Don't give super_admin** unless necessary  

---

### Network Security

✅ **Use VPN** for remote access  
✅ **Enable HTTPS** if internet-facing  
✅ **Configure firewall** (UFW, firewalld)  
✅ **Use strong WiFi password** (WPA3 if available)  
❌ **Don't port forward** without HTTPS  
❌ **Don't disable firewall** for "easier" access  
❌ **Don't use default router password**  

---

### Application Security

✅ **Keep software updated** (Docker images, OS packages)  
✅ **Monitor logs** for suspicious activity  
✅ **Use HTTPS** in production  
✅ **Enable rate limiting** (built into Glowworm)  
✅ **Backup regularly** (security measure!)  
❌ **Don't expose backend port** publicly  
❌ **Don't disable authentication** ("easier testing")  
❌ **Don't ignore security warnings**  

---

## Network Security

### Securing Remote Access

**Best: VPN (WireGuard, Tailscale)**
- ✅ Encrypted tunnel
- ✅ No port forwarding needed
- ✅ Access control (only authorized devices)
- ✅ Simple to set up (Tailscale)

**Good: Reverse Proxy + HTTPS**
- ✅ Encrypted connection
- ✅ Clean URLs
- ⚠️ Exposes server to internet
- ⚠️ Requires domain + SSL

**Bad: Port Forwarding + HTTP**
- ❌ Credentials sent in plain text
- ❌ No encryption
- ❌ Vulnerable to attacks
- **DON'T DO THIS**

See: [Network & Remote Access](Network-and-Remote-Access) for setup guides

---

### Monitoring Access

**Check who's accessing:**

```bash
# Backend access logs
docker compose logs backend | grep "POST /api/auth/login"

# Failed login attempts
docker compose logs backend | grep "401" | grep "login"

# Unusual IP addresses
docker compose logs backend | awk '{print $1}' | sort | uniq -c | sort -rn
```

**Set up alerts:**

```bash
# Email on failed login (requires mail configured)
docker compose logs backend | grep "401.*login" | \
  mail -s "Glowworm Failed Login" admin@example.com
```

---

### IP Whitelisting (Advanced)

**Restrict access to known IPs:**

**Nginx:**
```nginx
server {
  # ... other config ...
  
  # Allow only specific IPs
  allow 192.168.1.0/24;  # Local network
  allow 10.0.0.0/24;     # VPN network
  deny all;               # Deny everyone else
  
  location / {
    proxy_pass http://localhost:3003;
  }
}
```

**Docker network restriction:**
```yaml
# docker-compose.yml
services:
  frontend:
    ports:
      - "192.168.1.100:3003:3003"  # Only bind to LAN IP
```

---

## Hardening Guide

### Minimal Attack Surface

**1. Disable Unused Features**

```yaml
# If not using daemon:
# Don't expose daemon endpoints
# Disable daemon-related schedules

# If not using OAuth:
# Don't configure OAuth credentials
```

---

**2. Container Security**

```yaml
# docker-compose.yml
services:
  backend:
    # Run as non-root user
    user: "1000:1000"
    
    # Read-only root filesystem (where possible)
    read_only: true
    
    # Drop unnecessary capabilities
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
    
    # No new privileges
    security_opt:
      - no-new-privileges:true
```

---

**3. Resource Limits**

```yaml
# Prevent resource exhaustion attacks
services:
  backend:
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 2G
        reservations:
          cpus: '0.5'
          memory: 512M
```

---

**4. Secrets Management**

**Don't hardcode secrets:**

```yaml
# ❌ Bad
services:
  backend:
    environment:
      - MYSQL_PASSWORD=my-password

# ✅ Good
services:
  backend:
    env_file:
      - .env  # Loaded from file (add to .gitignore)
```

**Or use Docker secrets (Swarm):**
```yaml
secrets:
  mysql_password:
    file: ./secrets/mysql_password.txt

services:
  backend:
    secrets:
      - mysql_password
```

---

### Security Headers

**If using custom reverse proxy:**

```nginx
# Nginx security headers
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

# Content Security Policy
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';" always;
```

---

### Database Hardening

**1. Separate Database User**

```sql
-- Create limited user (instead of using root)
CREATE USER 'glowworm_app'@'%' IDENTIFIED BY 'secure-password';
GRANT SELECT, INSERT, UPDATE, DELETE ON glowworm.* TO 'glowworm_app'@'%';
FLUSH PRIVILEGES;
```

**Update .env:**
```bash
MYSQL_USER=glowworm_app
MYSQL_PASSWORD=secure-password
```

**2. Regular Backups**

Backups are security! Protect against:
- Ransomware (restore from backup)
- Malicious deletion
- Data corruption

---

## Security Auditing

### Log Monitoring

**What to monitor:**

**Failed logins:**
```bash
docker compose logs backend | grep "401" | grep "login" | wc -l
# High count = potential attack
```

**Unusual activity:**
```bash
# Logins at odd hours
docker compose logs backend | grep "login" | grep "successful"

# Large file uploads
docker compose logs backend | grep "POST /api/images" | grep "large"

# Database queries
docker compose logs backend | grep "ERROR.*database"
```

---

### Regular Security Reviews

**Monthly checklist:**

- [ ] Review user accounts (remove unused)
- [ ] Check failed login attempts (monitor for attacks)
- [ ] Verify firewall rules (no unnecessary open ports)
- [ ] Check for software updates (Docker images, OS)
- [ ] Review authorized display devices (remove old)
- [ ] Verify backups working (test restore)
- [ ] Check SSL certificate expiration (if using HTTPS)
- [ ] Review access logs for suspicious activity

---

### Vulnerability Scanning

**Check for known vulnerabilities:**

```bash
# Docker image scanning
docker scout cves glowworm-backend
docker scout cves glowworm-frontend

# Or Trivy
trivy image glowworm-backend
```

**Update if vulnerabilities found.**

---

## Incident Response

### If Breach Suspected

**1. Immediate Actions:**

```bash
# Change all passwords immediately
# 1. Admin passwords
# 2. MySQL passwords
# 3. SECRET_KEY in .env

# Revoke all display devices
# Admin Panel → Displays → Deauthorize all

# Check logs for unauthorized access
docker compose logs backend | grep -i "unauthorized\|forbidden"
```

---

**2. Investigation:**

```bash
# Check who accessed what
docker compose logs backend > incident-logs.txt

# Check database for unauthorized changes
docker compose exec mysql mysql -u root -p glowworm
SELECT * FROM user_logs ORDER BY timestamp DESC LIMIT 100;

# Check file system for modifications
find data/uploads -mtime -1  # Files modified in last 24 hours
```

---

**3. Recovery:**

```bash
# Restore from backup (before breach)
docker compose exec -T mysql mysql -u root -p glowworm < backup-before-breach.sql

# Verify integrity
# Check images
# Check playlists
# Check users

# Re-authorize legitimate displays
```

---

**4. Prevention:**

- Enable HTTPS immediately
- Enable Fail2Ban
- Review access controls
- Change all passwords
- Implement stricter firewall rules
- Consider VPN-only access

---

## Security Checklist

### Initial Setup

- [ ] Change default admin password
- [ ] Generate strong SECRET_KEY
- [ ] Generate strong MySQL passwords
- [ ] Restrict .env permissions (chmod 600)
- [ ] Add .env to .gitignore
- [ ] Configure firewall (ufw or firewalld)
- [ ] Enable HTTPS (if internet-facing)
- [ ] Set up regular backups

---

### Production Deployment

- [ ] HTTPS enabled with valid certificate
- [ ] Firewall configured (only necessary ports)
- [ ] Fail2Ban installed and configured
- [ ] SSH hardened (key auth, no root login)
- [ ] VPN set up for remote access
- [ ] Backup tested and verified
- [ ] Monitoring configured
- [ ] Incident response plan documented

---

### Ongoing Maintenance

- [ ] Monthly password rotation (for sensitive deployments)
- [ ] Weekly log reviews
- [ ] Monthly security updates
- [ ] Quarterly user access reviews
- [ ] Annual security audit
- [ ] Regular backup testing

---

## Common Security Mistakes

### Mistakes to Avoid

❌ **Using default passwords** (admin/admin, root/root)  
❌ **Exposing backend port** publicly (use frontend proxy)  
❌ **HTTP without HTTPS** (passwords sent in plain text)  
❌ **No firewall** (all ports open)  
❌ **No backups** (data loss is a security incident!)  
❌ **Committing .env to git** (credentials exposed)  
❌ **Port forwarding without SSL** (asking for trouble)  
❌ **Ignoring updates** (missing security patches)  

---

### What Good Security Looks Like

✅ **HTTPS enabled** (Let's Encrypt certificate)  
✅ **VPN for remote access** (WireGuard/Tailscale)  
✅ **Firewall configured** (only necessary ports)  
✅ **Strong passwords** (16+ characters, password manager)  
✅ **Regular backups** (daily database, weekly images)  
✅ **SSH key auth** (no password logins)  
✅ **Fail2Ban enabled** (brute-force protection)  
✅ **Logs monitored** (weekly reviews)  
✅ **Up to date** (monthly updates)  

---

## For Different Deployment Types

### Home Network Only

**Risk Level:** Low

**Minimum security:**
- ✅ Change default passwords
- ✅ Basic firewall (UFW)
- ✅ Regular backups

**Optional but recommended:**
- HTTPS (via reverse proxy)
- Fail2Ban
- VPN for remote access

---

### Small Business

**Risk Level:** Medium

**Required security:**
- ✅ HTTPS with valid certificate
- ✅ Strong passwords (all accounts)
- ✅ Firewall configured
- ✅ Regular backups (automated)
- ✅ VPN for remote management
- ✅ Fail2Ban enabled
- ✅ Monthly security reviews

---

### Public Internet Facing

**Risk Level:** High

**Required security:**
- ✅ HTTPS (mandatory)
- ✅ VPN for admin access (don't expose admin panel publicly)
- ✅ Fail2Ban (critical)
- ✅ Rate limiting (verify enabled)
- ✅ DDoS protection (Cloudflare, etc.)
- ✅ WAF (Web Application Firewall)
- ✅ Regular security audits
- ✅ Intrusion detection (OSSEC, Wazuh)
- ✅ Daily backups (automated, tested)

**Or better: Don't expose publicly!** Use VPN or Cloudflare Tunnel instead.

---

## Compliance & Privacy

### Data Privacy

**What data Glowworm stores:**
- User credentials (hashed passwords)
- Image files (your photos)
- Image metadata (EXIF including GPS)
- Display device info (browser, IP, resolution)
- Access logs (IP addresses, timestamps)

**Where data is stored:**
- Locally on your server (NOT in cloud)
- Display device cache (IndexedDB, local browser storage)

**Data retention:**
- Images: Until you delete them
- Logs: Rotates automatically (30 days typical)
- Cookies: Session duration (24 hours)

---

### GDPR Considerations

**If deploying in EU or handling EU users:**

**Rights to implement:**
- Right to access (provide user data export)
- Right to deletion (delete user accounts and data)
- Right to portability (export in standard format)

**Current implementation:**
- Users can delete their own accounts
- Admins can delete images
- No automatic data export (manual SQL export)

**Future features:**
- User data export tool
- Automated GDPR compliance
- Data retention policies

---

## Summary

Secure your Glowworm installation:

**🔒 Essential Security:**
- Strong passwords (16+ characters)
- HTTPS for production
- Firewall configuration
- Regular backups
- Regular updates

**🛡️ Advanced Security:**
- VPN for remote access
- Fail2Ban (brute-force protection)
- SSH hardening
- Security monitoring
- Incident response plan

**💡 Key Takeaway:**
Security is not optional! Even home deployments benefit from basic security practices. Protect your photos and your privacy! 🔐

---

## Related Documentation

- **[Configuration](Configuration)** - Security settings
- **[Network & Remote Access](Network-and-Remote-Access)** - VPN, reverse proxy
- **[Backup & Restore](Backup-and-Restore)** - Data protection
- **[Troubleshooting](Troubleshooting-and-FAQ)** - Security issues

**Stay secure!** 🔐✅
