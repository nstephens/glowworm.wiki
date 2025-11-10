# Security & User Management

Secure your Glowworm installation and manage users.

---

## Table of Contents

1. [User Roles](#user-roles)
2. [Creating Users](#creating-users)
3. [Display Device Security](#display-device-security)
4. [Security Best Practices](#security-best-practices)
5. [Hardening Guide](#hardening-guide)
6. [Security Checklist](#security-checklist)

---

## User Roles

### Available Roles

**Super Admin**
- **Permissions:** Full system access
- **Can do:**
  - Manage users (create, edit, delete)
  - Access all system settings
  - Manage database optimization
  - View performance metrics
  - All admin capabilities
- **Use for:** System administrators, owners

**Admin**
- **Permissions:** Content and device management
- **Can do:**
  - Upload and manage images
  - Create and edit playlists
  - Authorize display devices
  - Create schedules
  - View system status
- **Cannot:**
  - Create/delete users
  - Modify critical system settings
  - Access database tools
- **Use for:** Content managers, family members, staff

**User** _(Planned)_
- **Permissions:** View-only
- **Can do:**
  - View images and playlists
  - Monitor displays
- **Cannot:**
  - Upload images
  - Create playlists
  - Authorize devices
- **Use for:** Read-only access, monitoring

---

## Creating Users

### First Admin Account

**Created during initial setup:**

**Access:** `http://YOUR_SERVER_IP:3003`

**Setup wizard:**
1. Click **"Complete Setup"**
2. Enter username (e.g., "admin")
3. Enter password (8+ characters)
4. Click **"Create Admin Account"**
5. ✅ First super_admin created!

**This account:**
- Has full system access
- Cannot be deleted (while it's the only super_admin)
- Can create additional users

---

### Creating Additional Users

**Access:** Admin Panel → System → Users

**Step-by-step:**

1. **Click "Create User"**

2. **Enter User Details:**
   - **Username:** Unique identifier (no spaces)
   - **Password:** Strong password (8+ characters)
   - **Display Name:** Optional friendly name
   - **Email:** Optional email address
   - **Role:** Select `super_admin` or `admin`

3. **Click "Create"**
   - ✅ User created
   - ✅ Can log in immediately

---

### Password Requirements

**Minimum requirements:**
- 8 characters minimum
- No maximum length

**Recommended:**
- 12+ characters
- Mix of uppercase, lowercase, numbers
- Include special characters
- Use a password manager
- Unique password (not reused from other services)

**Strong password examples:**
- `MyPhotos2025!Secure`
- `GlowW0rm_Admin_Pass!`
- `FamilyFrame#2025`

---

### Managing Existing Users

**Change Password:**
1. System → Users → Find user
2. Click **"Change Password"**
3. Enter current password (if changing own password)
4. Enter new password
5. Confirm new password
6. Click **"Update"**

**Edit User:**
1. Click user row
2. Modify display name, email, or role
3. Click **"Save"**

**Delete User:**
1. Click trash icon next to user
2. Confirm deletion
3. **Note:** Cannot delete:
   - Yourself
   - Last super_admin (must have at least one)

---

### Password Reset (Lost Password)

**If admin forgets password:**

**Access backend container:**
```bash
docker compose exec backend bash
```

**Run password reset script:**
```bash
python scripts/reset_admin_password.py
```

**Follow prompts:**
```
Enter username: admin
Enter new password: ************
Confirm password: ************
✅ Password updated successfully
```

**Alternative (manual database update):**
```bash
# Access database
docker compose exec mysql mysql -u root -p glowworm

# Update password (requires password hash)
UPDATE users SET password_hash='<new-hash>' WHERE username='admin';
```

**Generate hash (Python):**
```python
from passlib.context import CryptContext
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
hash = pwd_context.hash("new-password")
print(hash)
```

---

## Display Device Security

### Authorization Workflow

**Secure by default:**

```
1. Display registers → Shows 4-char code
   ↓
2. Display status: "Pending" (cannot display)
   ↓
3. Admin reviews device info
   ↓
4. Admin decides: Authorize or Reject
   ↓
5. If authorized: Display can show slideshow
   If rejected: Display shows "Access Denied"
```

**Security features:**
- Unauthorized devices cannot display content
- Admin must explicitly authorize each device
- Codes expire after 24 hours (prevents stale registrations)
- Device info shown before authorization (user agent, resolution)

---

### Device Tokens

**How tokens work:**

**Generation:**
```
1. Display registers
2. System generates random 4-character token
3. Token stored in database and browser cookie
4. Token required for all display API calls
```

**Token format:**
```
Examples: 9P9P, K7M2, A3BC
Length: 4 characters
Characters: Alphanumeric (uppercase)
Unique: System ensures no duplicates
```

**Security:**
- Tokens are random (not sequential)
- Cannot be guessed
- Requires authorization before useful
- Can be revoked by deleting device

---

### Revoking Device Access

**Immediate revocation:**

**Method 1: Change Status to Pending**
1. Admin Panel → Displays → Find device
2. Click **"Edit"**
3. Change status to **"Pending"**
4. Save
5. ✅ Device immediately stops displaying (shows "Waiting for authorization")

**Method 2: Delete Device**
1. Click **"Delete"** button
2. Confirm deletion
3. ✅ Device loses access permanently
4. Must re-register if want to use again

**Token invalidation:**
- Deleted device's token no longer works
- API calls with old token return 401 Unauthorized
- Display shows "Invalid device" error

---

## Security Best Practices

### Passwords

✅ **Use strong passwords** (12+ characters, mixed case, numbers, symbols)  
✅ **Unique passwords** (don't reuse from other services)  
✅ **Password manager** (LastPass, 1Password, Bitwarden)  
✅ **Change regularly** (every 90 days for admin accounts)  
✅ **Don't share** (create separate accounts for each admin)  

❌ **Don't use defaults** (admin/admin, password, 12345678)  
❌ **Don't write down** (except in secure password manager)  
❌ **Don't send via email/chat** (insecure transmission)  

---

### HTTPS / SSL

**Required for production:**

**Without HTTPS:**
- ❌ Passwords sent in plain text
- ❌ Session cookies can be stolen
- ❌ Man-in-the-middle attacks possible
- ❌ Browser warnings for users

**With HTTPS:**
- ✅ All traffic encrypted
- ✅ Passwords protected
- ✅ Session cookies secure
- ✅ No browser warnings

**Setup HTTPS:**

See: [Network & Remote Access](Network-and-Remote-Access#reverse-proxy-setup)

**Quick version:**
1. Get domain name
2. Install Nginx Proxy Manager
3. Request Let's Encrypt certificate
4. Enable "Force SSL"
5. ✅ Done!

---

### Firewall Configuration

**Principle of least privilege:**

**Block everything by default:**
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

**Allow only what's needed:**
```bash
# SSH (remote access)
sudo ufw allow 22/tcp

# Glowworm frontend (web interface)
sudo ufw allow 3003/tcp

# Or HTTPS if using reverse proxy
sudo ufw allow 443/tcp

# WireGuard VPN (if using)
sudo ufw allow 51820/udp
```

**Enable:**
```bash
sudo ufw enable
```

**Verify:**
```bash
sudo ufw status verbose
```

---

### Intrusion Prevention (fail2ban)

**Protect against brute-force attacks:**

**Install:**
```bash
sudo apt install fail2ban
```

**Configure:**
```bash
sudo nano /etc/fail2ban/jail.local
```

**Add:**
```ini
[DEFAULT]
bantime = 3600       # Ban for 1 hour
findtime = 600       # 10 minute window
maxretry = 5         # 5 failed attempts = ban
ignoreip = 127.0.0.1 192.168.1.0/24  # Don't ban local network

[glowworm-auth]
enabled = true
port = http,https
filter = glowworm-auth
logpath = /path/to/glowworm/logs/backend.log
maxretry = 5
```

**Create filter:**
```bash
sudo nano /etc/fail2ban/filter.d/glowworm-auth.conf
```

```ini
[Definition]
failregex = ^.*"POST /api/auth/login.*401.*$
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

**Disable password authentication:**

```bash
sudo nano /etc/ssh/sshd_config
```

**Set:**
```bash
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
AllowUsers yourusername  # Whitelist specific users
```

**Restart SSH:**
```bash
sudo systemctl restart sshd
```

**Generate SSH key (on your local machine):**
```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
ssh-copy-id user@glowworm-server
```

**Test:**
```bash
ssh user@glowworm-server
# Should connect without password
```

---

### Session Security

**Session configuration:**

**Backend code** (`backend/api/auth.py`):

```python
# Session expiration
SESSION_EXPIRE_HOURS = 24  # Logout after 24 hours

# Secure cookies (HTTPS only)
SECURE_COOKIES = True  # Set False for HTTP development

# SameSite policy
COOKIE_SAMESITE = "Lax"  # Or "Strict" for tighter security

# HttpOnly flag (prevent JavaScript access)
COOKIE_HTTPONLY = True
```

**Force logout after timeout:**
- Users automatically logged out after SESSION_EXPIRE_HOURS
- Must re-login with credentials
- Prevents abandoned sessions

---

## Hardening Guide

### Environment Variables

**Secure your .env file:**

```bash
# Set restrictive permissions (owner read/write only)
chmod 600 .env

# Verify
ls -l .env
# Should show: -rw------- (600)
```

**Never commit to git:**
```bash
# Add to .gitignore (should already be there)
echo ".env" >> .gitignore
```

**Use strong secrets:**
```bash
# Generate strong SECRET_KEY
openssl rand -base64 32

# Generate strong database passwords
openssl rand -base64 32
```

---

### Docker Security

**Run containers as non-root:**

**Already configured in docker-compose.yml:**
```yaml
services:
  backend:
    user: "1000:1000"  # Non-root user
```

**Read-only filesystems where possible:**
```yaml
services:
  backend:
    volumes:
      - ./backend/alembic:/app/alembic:ro  # Read-only
```

**Resource limits:**
```yaml
services:
  backend:
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 2G
```

---

### Database Security

**Secure MySQL:**

**Strong passwords:**
```bash
# In .env
MYSQL_ROOT_PASSWORD=$(openssl rand -base64 32)
MYSQL_PASSWORD=$(openssl rand -base64 32)
```

**Network isolation:**
```yaml
# MySQL not exposed to host network (no ports section)
services:
  mysql:
    networks:
      - glowworm-network  # Internal only
```

**Backup regularly:**
- See: [Backup & Restore](Backup-and-Restore)
- Encrypted backups for sensitive data

---

### API Security

**Rate limiting:**
- Prevents abuse
- Configurable per endpoint
- Default: 1000 req/hour

**CORS policy:**
```bash
# Only allow specific origins
CORS_ORIGINS=http://localhost:3003,https://photos.yourdomain.com
```

**CSRF protection:**
- Enabled on state-changing operations
- Prevents cross-site attacks
- Automatic token validation

**Input validation:**
- All inputs validated
- SQL injection prevented (ORM)
- XSS prevented (sanitized output)

---

### File Upload Security

**Validation:**
- File type checking (MIME type validation)
- File size limits (default: 100MB max)
- Extension whitelist (only image formats)
- Content validation (actual image data)

**Storage:**
- Files stored outside web root
- Served via API endpoint (not direct file access)
- Prevents directory traversal attacks

**Duplicate detection:**
- MD5 hash checking
- Prevents storage abuse
- Detects malicious repeated uploads

---

## Hardening Guide

### Secure Deployment Checklist

**Before going to production:**

#### Network Security
- [ ] **HTTPS enabled** (via reverse proxy)
- [ ] **Strong SSL/TLS configuration** (TLS 1.2+ only)
- [ ] **Firewall configured** (only necessary ports open)
- [ ] **fail2ban installed** (intrusion prevention)
- [ ] **VPN configured** (for remote admin access)
- [ ] **No port forwarding** (or minimal with HTTPS)

#### Authentication
- [ ] **Strong admin passwords** (12+ characters)
- [ ] **Default passwords changed** (database, app)
- [ ] **Session timeout configured** (24 hours or less)
- [ ] **Password policy enforced**
- [ ] **SSH key authentication** (password auth disabled)

#### Application
- [ ] **SECRET_KEY changed** (from default/example)
- [ ] **.env file secured** (chmod 600)
- [ ] **Debug mode disabled** (no DEBUG=true in production)
- [ ] **Logging configured** (errors logged, not displayed)
- [ ] **CORS configured** (only allowed origins)

#### Data Protection
- [ ] **Automated backups** (daily database, weekly images)
- [ ] **Off-site backup** (cloud or different location)
- [ ] **Backup testing** (verify restore works)
- [ ] **Encrypted backups** (for sensitive content)

#### Monitoring
- [ ] **Log monitoring** (check logs weekly)
- [ ] **Disk space monitoring** (alert before full)
- [ ] **Update schedule** (apply security updates)
- [ ] **Intrusion detection** (fail2ban, log analysis)

---

### HTTPS Setup (Detailed)

**Using Let's Encrypt (Free):**

**Prerequisites:**
- Domain name pointing to your server
- Port 80/443 accessible (for certificate validation)

**Install Certbot:**
```bash
sudo apt install certbot python3-certbot-nginx
```

**Get certificate:**
```bash
sudo certbot --nginx -d photos.yourdomain.com
```

**Auto-renewal:**
```bash
# Test renewal
sudo certbot renew --dry-run

# Certbot installs cron job automatically for renewal
# Certificates auto-renew before expiration
```

---

**Nginx SSL configuration:**

```nginx
server {
    listen 443 ssl http2;
    server_name photos.yourdomain.com;
    
    # SSL certificates
    ssl_certificate /etc/letsencrypt/live/photos.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/photos.yourdomain.com/privkey.pem;
    
    # Modern SSL configuration
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
    ssl_prefer_server_ciphers on;
    
    # Security headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
    
    # Proxy configuration...
}
```

---

### Regular Security Updates

**Keep system updated:**

**Ubuntu/Debian:**
```bash
# Manual updates
sudo apt update
sudo apt upgrade -y

# Enable automatic security updates
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

**Docker images:**
```bash
# Pull latest images
docker compose pull

# Restart with new images
docker compose down
docker compose up -d

# Run migrations if needed
docker compose exec backend alembic upgrade head
```

**Update schedule recommendation:**
- **Security updates:** Immediately
- **Docker images:** Weekly
- **System packages:** Weekly
- **Major version upgrades:** Planned maintenance windows

---

### Monitoring for Security Issues

**Check logs regularly:**

**Failed login attempts:**
```bash
docker compose logs backend | grep "401\|Unauthorized\|Invalid credentials"
```

**Unusual activity:**
```bash
# Requests from unexpected IPs
docker compose logs backend | grep "POST\|PUT\|DELETE" | awk '{print $1}' | sort | uniq -c | sort -rn

# High-frequency requests (potential attack)
docker compose logs backend | tail -1000 | awk '{print $1}' | sort | uniq -c | sort -rn | head -10
```

**Database access:**
```bash
docker compose logs mysql | grep "Access denied"
```

---

## Security Checklist

### Initial Setup

- [ ] Change all default passwords
- [ ] Generate strong SECRET_KEY
- [ ] Secure .env file (chmod 600)
- [ ] Configure firewall (ufw or iptables)
- [ ] Enable HTTPS (if internet-facing)
- [ ] Create admin users (don't use single admin account for everything)

### Ongoing Maintenance

- [ ] Review users monthly (remove inactive)
- [ ] Check logs weekly (look for suspicious activity)
- [ ] Update Docker images weekly
- [ ] Update system packages weekly
- [ ] Test backups monthly
- [ ] Review authorized devices quarterly
- [ ] Audit display device list (remove old/unused)

### Production Deployment

- [ ] Use HTTPS (mandatory)
- [ ] Use VPN for remote access (not port forwarding)
- [ ] Install fail2ban
- [ ] Enable automatic security updates
- [ ] Monitor logs (set up alerts)
- [ ] Document security procedures
- [ ] Plan incident response (what to do if compromised)

---

## Common Security Scenarios

### Scenario 1: Compromised Admin Password

**Discovery:**
- Unusual admin panel activity
- Changes you didn't make
- Login from unexpected location

**Response:**
1. **Immediately change password**
2. **Review recent activity** (check logs)
3. **Revoke devices** (if any unauthorized devices registered)
4. **Check for backdoors** (unauthorized users created?)
5. **Review playlists** (unauthorized changes?)
6. **Enable fail2ban** (prevent future attempts)
7. **Consider re-deploy** (if severely compromised)

---

### Scenario 2: Unauthorized Device Access

**Discovery:**
- Unknown device in authorized list
- Device name doesn't match your devices

**Response:**
1. **Delete unauthorized device** (Displays → Delete)
2. **Review device logs** (when authorized, by whom)
3. **Change admin passwords** (if password compromise suspected)
4. **Enable stricter authorization** (review all pending devices carefully)

---

### Scenario 3: Database Exposed to Internet

**Discovery:**
- Port 3306 accessible from internet
- Security scanner detected MySQL

**Response:**
1. **Immediate:** Block port 3306 in firewall
   ```bash
   sudo ufw deny 3306/tcp
   ```
2. **Verify MySQL not exposed:**
   ```bash
   docker compose ps | grep mysql
   # Should NOT show 0.0.0.0:3306 (no host port mapping)
   ```
3. **Change database passwords** (assume compromised)
4. **Review logs** for unauthorized access
5. **Audit database** for unauthorized changes

---

### Scenario 4: Lost Device with Browser Logged In

**Situation:**
- Tablet used for admin access
- Tablet lost/stolen
- Still logged into Glowworm

**Response:**
1. **Change admin password immediately**
   - Invalidates all sessions including lost device
2. **Revoke device if it was a display device**
3. **Review recent activity** (check for unauthorized changes)
4. **Enable 2FA** (when feature available - planned)

---

## Advanced Security

### Reverse Proxy Security

**Additional security headers:**

```nginx
# Nginx configuration
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline';" always;
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
add_header X-Permitted-Cross-Domain-Policies "none" always;
```

**Rate limiting:**
```nginx
# Limit requests per IP
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

location /api/ {
    limit_req zone=api_limit burst=20;
    # ... rest of config
}
```

---

### Network Segmentation

**Isolate Glowworm network:**

```bash
# Create dedicated VLAN for displays
# Configure on managed switch
# VLAN 10: Display devices (untrusted)
# VLAN 20: Admin access (trusted)
# Server: Access both VLANs
```

**Benefits:**
- Display devices isolated from main network
- Compromised display cannot access other devices
- Admin access separate from displays

---

### Audit Logging

**Enable comprehensive logging:**

**Backend logging:**
```python
# Log all API requests
LOG_LEVEL=INFO

# Log user actions
# Automatically logs: login, logout, uploads, deletions
```

**Review logs:**
```bash
# All user actions
docker compose logs backend | grep "User:"

# All uploads
docker compose logs backend | grep "upload"

# All deletions
docker compose logs backend | grep "DELETE"
```

---

## Security Incident Response

### If You Suspect Compromise

**Immediate actions:**

1. **Assess scope**
   - What data exposed?
   - How did attacker gain access?
   - What damage done?

2. **Contain:**
   - Block attacker IP (firewall)
   - Change all passwords
   - Revoke suspicious devices
   - Take system offline if actively being attacked

3. **Investigate:**
   - Review logs thoroughly
   - Identify entry point
   - Assess damage

4. **Remediate:**
   - Fix vulnerability that allowed access
   - Restore from clean backup (if data modified)
   - Harden security (fail2ban, stronger passwords, etc.)

5. **Monitor:**
   - Watch for repeat attempts
   - Check logs daily for week after incident
   - Consider fresh install if severely compromised

---

### Prevention is Easier Than Recovery

**Security is not a one-time task:**
- Regular updates (weekly)
- Regular log reviews (weekly)
- Regular password changes (quarterly)
- Regular backup testing (monthly)
- Regular security audits (quarterly)

**Investment in security saves time and stress later!**

---

## Security Resources

### Security Testing Tools

**nmap (Port Scanning):**
```bash
# Scan your server from outside network
nmap -p- YOUR_PUBLIC_IP

# Should show only:
# 22/tcp (SSH) if enabled
# 443/tcp (HTTPS) if using reverse proxy
# 51820/udp (WireGuard) if using VPN
```

**SSL Labs Test:**
- https://www.ssllabs.com/ssltest/
- Tests SSL/TLS configuration
- Should achieve A or A+ rating

**Security Headers Check:**
- https://securityheaders.com/
- Tests HTTP security headers
- Should achieve B+ or better

---

### Security Documentation

**OWASP Resources:**
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- Common web application security risks
- Mitigation strategies

**Docker Security:**
- [Docker Security Best Practices](https://docs.docker.com/engine/security/)
- Official Docker security guide

**Nginx Security:**
- [Nginx Security Controls](https://docs.nginx.com/nginx/admin-guide/security-controls/)
- Hardening reverse proxy

---

## Summary

Secure your Glowworm installation:

**User Management:**
- ✅ Strong passwords (12+ characters)
- ✅ Unique accounts per admin
- ✅ Regular password changes
- ✅ Remove inactive users

**Network Security:**
- ✅ HTTPS enabled (production)
- ✅ Firewall configured (least privilege)
- ✅ VPN for remote access
- ✅ fail2ban for intrusion prevention

**Data Protection:**
- ✅ Regular backups (automated)
- ✅ Off-site storage (cloud)
- ✅ Encrypted backups (sensitive data)
- ✅ Tested restore procedures

**Monitoring:**
- ✅ Regular log reviews
- ✅ Security updates applied
- ✅ Audit device access
- ✅ Incident response plan

**Key Takeaway:**  
Security is ongoing. Set up strong foundation initially, then maintain through regular updates, monitoring, and reviews. 🔒

---

## Related Documentation

- **[Configuration](Configuration)** - Security settings
- **[Network & Remote Access](Network-and-Remote-Access)** - VPN, reverse proxy
- **[Backup & Restore](Backup-and-Restore)** - Data protection
- **[Troubleshooting](Troubleshooting-and-FAQ)** - Security issues

**Stay secure!** 🛡️

