# Backup & Restore Guide

Protect your Glowworm data with proper backup procedures.

---

## Table of Contents

1. [What to Backup](#what-to-backup)
2. [Backup Methods](#backup-methods)
3. [Automated Backups](#automated-backups)
4. [Restore Procedures](#restore-procedures)
5. [Disaster Recovery](#disaster-recovery)
6. [Best Practices](#best-practices)

---

## What to Backup

### Critical Data

**1. Database (Essential)**
- User accounts and passwords
- Playlists and sequences
- Display device registrations
- Schedules (playlist + device actions)
- Album organization
- Image metadata (not the files themselves)

**Size:** Typically 50MB - 500MB depending on image count

**Location (Docker):** `data/mysql/` volume

---

**2. Uploaded Images (Essential)**
- Original photo files
- The actual photos you've uploaded
- Cannot be regenerated if lost!

**Size:** Highly variable (5GB - 500GB+)

**Location (Docker):** `data/uploads/` volume

---

**3. Configuration Files (Important)**
- `.env` - Environment variables, passwords
- `docker-compose.yml` - Container configuration
- Custom configurations (if any)

**Size:** <1MB

**Location:** Root directory

---

### Auto-Generated Data (Optional)

**Can be regenerated, backup not critical:**

- Thumbnails (regenerate from originals)
- Variants (regenerate from originals)
- Cache data (re-downloads from server)
- Logs (historical only)

**If storage limited:** Skip these, backup only critical data above.

---

## Backup Methods

### Method 1: Database Backup (Essential)

**MySQL dump:**

```bash
# Backup to file
docker compose exec mysql mysqldump \
  -u root \
  -p \
  glowworm > backup-$(date +%Y%m%d).sql

# Prompted for password (from .env MYSQL_ROOT_PASSWORD)
```

**Compressed backup:**
```bash
docker compose exec mysql mysqldump \
  -u root \
  -p \
  glowworm | gzip > backup-$(date +%Y%m%d).sql.gz
```

**Specific tables only:**
```bash
docker compose exec mysql mysqldump \
  -u root \
  -p \
  glowworm \
  playlists \
  scheduled_playlists \
  scheduled_actions > backup-schedules-$(date +%Y%m%d).sql
```

---

### Method 2: Image Files Backup

**Copy to external drive:**

```bash
# Simple copy
cp -r data/uploads ~/glowworm-backup-$(date +%Y%m%d)

# With rsync (faster, incremental)
rsync -av --progress data/uploads/ /mnt/backup/glowworm-uploads/

# To network location
rsync -av data/uploads/ user@nas:/volume1/backups/glowworm/
```

**Compressed archive:**
```bash
tar -czf glowworm-images-$(date +%Y%m%d).tar.gz data/uploads/
```

---

### Method 3: Docker Volume Backup

**Backup entire Docker volumes:**

```bash
# Stop containers (ensures consistency)
docker compose down

# Backup MySQL volume
docker run --rm \
  -v glowworm_mysql-data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/mysql-backup-$(date +%Y%m%d).tar.gz /data

# Backup uploads volume
docker run --rm \
  -v glowworm_uploads-data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/uploads-backup-$(date +%Y%m%d).tar.gz /data

# Restart containers
docker compose up -d
```

---

### Method 4: Complete System Backup

**Everything in one archive:**

```bash
# Create backup directory
mkdir -p ~/glowworm-full-backup-$(date +%Y%m%d)
cd ~/glowworm-full-backup-$(date +%Y%m%d)

# Backup database
docker compose exec mysql mysqldump -u root -p glowworm > database.sql

# Backup configuration
cp /home/nick/websites/glowworm/.env env.backup
cp /home/nick/websites/glowworm/docker-compose.yml docker-compose.backup.yml

# Backup images (create separate archive - large!)
tar -czf images.tar.gz -C /home/nick/websites/glowworm data/uploads/

# Create manifest
cat > manifest.txt << EOF
Glowworm Backup
Date: $(date)
Database: database.sql
Images: images.tar.gz
Config: env.backup, docker-compose.backup.yml
EOF

cd ..

# Optional: Create final compressed archive (if space permits)
tar -czf glowworm-full-backup-$(date +%Y%m%d).tar.gz glowworm-full-backup-$(date +%Y%m%d)/
```

---

## Automated Backups

### Cron Job for Daily Backups

**Create backup script:**

```bash
nano ~/backup-glowworm.sh
```

**Script content:**
```bash
#!/bin/bash

# Configuration
BACKUP_DIR="/mnt/backup/glowworm"
RETENTION_DAYS=30
DATE=$(date +%Y%m%d)

# Create backup directory
mkdir -p "$BACKUP_DIR"

# Database backup
docker compose -f /home/nick/websites/glowworm/docker-compose.yml \
  exec -T mysql mysqldump -u root -p"$MYSQL_ROOT_PASSWORD" glowworm \
  | gzip > "$BACKUP_DIR/database-$DATE.sql.gz"

# Images backup (incremental with rsync)
rsync -a --delete \
  /home/nick/websites/glowworm/data/uploads/ \
  "$BACKUP_DIR/uploads-latest/"

# Configuration backup
cp /home/nick/websites/glowworm/.env "$BACKUP_DIR/env-$DATE.backup"

# Delete old backups
find "$BACKUP_DIR" -name "database-*.sql.gz" -mtime +$RETENTION_DAYS -delete
find "$BACKUP_DIR" -name "env-*.backup" -mtime +$RETENTION_DAYS -delete

# Log completion
echo "$(date): Backup completed successfully" >> "$BACKUP_DIR/backup.log"
```

**Make executable:**
```bash
chmod +x ~/backup-glowworm.sh
```

**Add to crontab:**
```bash
crontab -e
```

**Add line:**
```bash
# Backup Glowworm daily at 3 AM
0 3 * * * /home/nick/backup-glowworm.sh
```

---

### Backup to Cloud Storage

**Using rclone (Google Drive, Dropbox, S3, etc.):**

```bash
# Install rclone
curl https://rclone.org/install.sh | sudo bash

# Configure remote
rclone config
# Follow prompts to add Google Drive, Dropbox, etc.

# Sync to cloud
rclone sync /mnt/backup/glowworm remote:glowworm-backups/

# Add to backup script
# rclone sync "$BACKUP_DIR" remote:glowworm-backups/
```

**Benefits:**
- Off-site backup (fire/theft protection)
- Automatic versioning
- Accessible from anywhere

---

## Restore Procedures

### Restore Database

**From SQL dump:**

```bash
# Stop backend and celery (prevents conflicts)
docker compose stop backend celery

# Restore database
docker compose exec -T mysql mysql -u root -p glowworm < backup-20251110.sql
# Or from gzip:
gunzip < backup-20251110.sql.gz | docker compose exec -T mysql mysql -u root -p glowworm

# Restart services
docker compose start backend celery

# Verify
docker compose logs backend | grep "Application startup complete"
```

---

**Complete database replacement:**

```bash
# Stop all containers
docker compose down

# Remove old database volume
docker volume rm glowworm_mysql-data

# Restart (creates new empty volume)
docker compose up -d mysql

# Wait for MySQL to initialize (30 seconds)
sleep 30

# Restore backup
docker compose exec -T mysql mysql -u root -p glowworm < backup-20251110.sql

# Start remaining services
docker compose up -d

# Verify data
docker compose exec mysql mysql -u root -p glowworm -e "SELECT COUNT(*) FROM images;"
```

---

### Restore Images

**From directory copy:**

```bash
# Stop backend (prevents concurrent access)
docker compose stop backend

# Remove old images
rm -rf data/uploads/*

# Restore from backup
cp -r ~/glowworm-backup-20251110/uploads/* data/uploads/

# Fix permissions
sudo chown -R 1000:1000 data/uploads

# Restart backend
docker compose start backend
```

---

**From archive:**

```bash
docker compose stop backend

# Extract archive
tar -xzf glowworm-images-20251110.tar.gz -C data/

# Fix permissions
sudo chown -R 1000:1000 data/uploads

docker compose start backend
```

---

### Restore Configuration

**Restore .env:**

```bash
# Stop containers
docker compose down

# Restore .env
cp env.backup-20251110 .env

# Verify passwords and URLs correct
nano .env

# Restart with restored config
docker compose up -d
```

---

### Full System Restore

**Complete restoration from backup:**

```bash
# 1. Stop existing installation (if any)
docker compose down -v  # -v removes volumes too

# 2. Restore configuration
cp backup/env.backup .env
cp backup/docker-compose.backup.yml docker-compose.yml

# 3. Create data directories
mkdir -p data/mysql data/uploads

# 4. Restore images
tar -xzf backup/images.tar.gz

# 5. Fix permissions
sudo chown -R 1000:1000 data/uploads

# 6. Start containers
docker compose up -d

# 7. Wait for MySQL (1 minute)
sleep 60

# 8. Restore database
docker compose exec -T mysql mysql -u root -p glowworm < backup/database.sql

# 9. Restart backend to pick up restored data
docker compose restart backend celery

# 10. Verify
# Access http://localhost:3003
# Check images appear
# Check playlists exist
# Check displays registered
```

---

## Disaster Recovery

### Scenario 1: Database Corruption

**Symptoms:**
- Cannot access admin panel
- Database errors in logs
- "Table doesn't exist" errors

**Recovery:**

```bash
# 1. Stop backend
docker compose stop backend celery

# 2. Restore last good backup
docker compose exec -T mysql mysql -u root -p glowworm < backup-last-good.sql

# 3. Restart
docker compose start backend celery

# 4. If still corrupted, try older backup
# Keep going back until you find working backup
```

---

### Scenario 2: Image Files Lost

**Symptoms:**
- 404 errors for images
- Blank thumbnails in admin panel
- Images missing from disk

**Recovery:**

```bash
# 1. Restore images from backup
rsync -av /mnt/backup/uploads/ data/uploads/

# 2. Fix permissions
sudo chown -R 1000:1000 data/uploads

# 3. Regenerate thumbnails
docker compose exec backend python scripts/regenerate_thumbnails.py

# 4. Regenerate variants
# Admin Panel → System → Displays → "Generate Variants"
```

---

### Scenario 3: Complete Server Failure

**Symptoms:**
- Server won't boot
- Disk failure
- Complete data loss

**Recovery (if you have backups!):**

```bash
# 1. Set up new server
# Install Docker, Docker Compose

# 2. Clone Glowworm or download files
git clone https://github.com/nstephens/glowworm.git
cd glowworm

# 3. Restore configuration
cp ~/offsite-backup/env.backup .env

# 4. Create directories
mkdir -p data/mysql data/uploads

# 5. Restore images
cp -r ~/offsite-backup/uploads/* data/uploads/

# 6. Start containers
docker compose up -d

# 7. Wait for MySQL
sleep 60

# 8. Restore database
docker compose exec -T mysql mysql -u root -p glowworm < ~/offsite-backup/database.sql

# 9. Restart
docker compose restart backend celery

# 10. Verify everything works
```

**Time to recover:** 30-60 minutes (depending on image library size)

---

### Scenario 4: Accidental Deletion

**Symptoms:**
- User deleted images/playlists accidentally
- No undo button!

**Recovery:**

**If recent (< 24 hours):**
```bash
# Restore yesterday's backup
docker compose exec -T mysql mysql -u root -p glowworm < backup-yesterday.sql

# Lost: Today's changes
# Recovered: Yesterday's state
```

**If recent images only:**
```bash
# Images still on disk (soft delete)?
docker compose exec mysql mysql -u root -p glowworm

# Check for soft-deleted images
SELECT * FROM images WHERE deleted_at IS NOT NULL;

# Restore (if soft delete implemented)
UPDATE images SET deleted_at = NULL WHERE id = 665;
```

**Best prevention:** Regular backups! Can't recover what you didn't backup.

---

## Best Practices

### Backup Frequency

**Recommended schedule:**

| Data Type | Frequency | Retention |
|-----------|-----------|-----------|
| Database | Daily | 30 days |
| Images | Weekly | Forever |
| Configuration | On change | All versions |
| Full system | Monthly | 6 months |

---

**Rationale:**

**Database (Daily):**
- Changes frequently (playlists, schedules)
- Small size (quick backup)
- Critical for operation

**Images (Weekly):**
- Changes less frequently
- Large size (slow backup)
- Incremental backup efficient

**Configuration (On change):**
- Changes rarely
- Tiny size
- Easy to version control

---

### 3-2-1 Backup Rule

**3 copies of data:**
1. Original (production server)
2. Local backup (external drive)
3. Off-site backup (cloud or different location)

**2 different media:**
- SSD/HDD
- Cloud storage

**1 off-site:**
- Cloud (Google Drive, Dropbox, S3)
- Or different physical location

**Example:**
```
1. Production: /home/nick/websites/glowworm/data/
2. Local: /mnt/backup/glowworm/
3. Off-site: Google Drive (rclone sync)
```

---

### Testing Backups

**Verify backups work BEFORE you need them:**

**Test restore (monthly):**

```bash
# 1. Create test environment (different directory)
mkdir ~/glowworm-test && cd ~/glowworm-test

# 2. Copy docker-compose.yml
cp ~/glowworm/docker-compose.yml .

# 3. Create test .env
cp ~/glowworm/.env .
# Edit ports to avoid conflicts:
nano .env
# FRONTEND_PORT=4003
# BACKEND_PORT=9001

# 4. Start test instance
docker compose up -d

# 5. Restore backup
docker compose exec -T mysql mysql -u root -p glowworm < ~/backup-latest.sql

# 6. Verify data appears
# Access http://localhost:4003
# Check images, playlists exist

# 7. Clean up
docker compose down -v
cd .. && rm -rf glowworm-test
```

**If restore works:** ✅ Backups are good!  
**If restore fails:** ❌ Fix backup procedure immediately!

---

### Backup Storage

**Where to store backups:**

**Local (Not enough):**
- External USB drive
- Network drive on LAN
- Different partition on same disk

**Off-site (Required for disaster recovery):**
- Cloud storage (Google Drive, Dropbox, Backblaze B2)
- Remote server (VPS, another location)
- Physical off-site (take drive to different location)

**Encryption (Recommended):**

```bash
# Encrypt backup before uploading
gpg --symmetric --cipher-algo AES256 backup.sql
# Creates: backup.sql.gpg

# Decrypt when needed
gpg backup.sql.gpg
```

---

## Automated Backups

### Daily Database Backup Script

**Create script:**

```bash
nano ~/backup-glowworm-daily.sh
```

**Content:**
```bash
#!/bin/bash

# Configuration
BACKUP_DIR="/mnt/backup/glowworm"
RETENTION_DAYS=30
COMPOSE_FILE="/home/nick/websites/glowworm/docker-compose.yml"

# Load environment (for passwords)
source /home/nick/websites/glowworm/.env

# Create backup directory
mkdir -p "$BACKUP_DIR"

# Backup database
DATE=$(date +%Y%m%d-%H%M%S)
docker compose -f "$COMPOSE_FILE" exec -T mysql mysqldump \
  -u root -p"$MYSQL_ROOT_PASSWORD" \
  glowworm | gzip > "$BACKUP_DIR/database-$DATE.sql.gz"

# Check backup success
if [ $? -eq 0 ]; then
  echo "$(date): Database backup successful - $DATE" >> "$BACKUP_DIR/backup.log"
else
  echo "$(date): Database backup FAILED!" >> "$BACKUP_DIR/backup.log"
  # Optional: Send alert email
fi

# Delete old backups
find "$BACKUP_DIR" -name "database-*.sql.gz" -mtime +$RETENTION_DAYS -delete

# Disk usage report
DU=$(du -sh "$BACKUP_DIR" | cut -f1)
echo "$(date): Backup directory size: $DU" >> "$BACKUP_DIR/backup.log"
```

**Make executable:**
```bash
chmod +x ~/backup-glowworm-daily.sh
```

**Test manually:**
```bash
~/backup-glowworm-daily.sh
```

**Schedule with cron:**
```bash
crontab -e
```

**Add:**
```bash
# Backup database daily at 3 AM
0 3 * * * /home/nick/backup-glowworm-daily.sh

# Backup images weekly on Sunday at 2 AM
0 2 * * 0 rsync -a /home/nick/websites/glowworm/data/uploads/ /mnt/backup/glowworm/uploads/
```

---

### Systemd Timer (Alternative to Cron)

**Create service file:**

```bash
sudo nano /etc/systemd/system/glowworm-backup.service
```

**Content:**
```ini
[Unit]
Description=Glowworm Database Backup
After=docker.service

[Service]
Type=oneshot
ExecStart=/home/nick/backup-glowworm-daily.sh
User=nick
Group=nick
```

**Create timer:**

```bash
sudo nano /etc/systemd/system/glowworm-backup.timer
```

**Content:**
```ini
[Unit]
Description=Daily Glowworm Backup Timer

[Timer]
OnCalendar=daily
OnCalendar=03:00
Persistent=true

[Install]
WantedBy=timers.target
```

**Enable:**
```bash
sudo systemctl daemon-reload
sudo systemctl enable glowworm-backup.timer
sudo systemctl start glowworm-backup.timer

# Check status
sudo systemctl status glowworm-backup.timer
```

---

## Restore Procedures

### Scenario: Restore After Upgrade Gone Wrong

**You upgraded, something broke, need to rollback:**

```bash
# 1. Stop new version
docker compose down

# 2. Restore database backup (from before upgrade)
docker compose up -d mysql
sleep 30
docker compose exec -T mysql mysql -u root -p glowworm < backup-before-upgrade.sql

# 3. Restore old configuration
cp .env.backup-before-upgrade .env
cp docker-compose.yml.backup-before-upgrade docker-compose.yml

# 4. Start old version
docker compose up -d

# 5. Verify working
# Access admin panel
# Check playlists
# Test display
```

---

### Scenario: Migrate to New Server

**Moving Glowworm to different hardware:**

**On old server:**
```bash
# 1. Backup everything
docker compose exec mysql mysqldump -u root -p glowworm > database.sql
tar -czf images.tar.gz data/uploads/
cp .env env.backup

# 2. Copy backups to new server
scp database.sql user@new-server:~/
scp images.tar.gz user@new-server:~/
scp env.backup user@new-server:~/
```

**On new server:**
```bash
# 1. Install Docker
curl -fsSL https://get.docker.com | sh

# 2. Clone/download Glowworm
git clone https://github.com/nstephens/glowworm.git
cd glowworm

# 3. Restore configuration
cp ~/env.backup .env

# 4. Update SERVER_BASE_URL in .env
nano .env
# Change to new server's IP

# 5. Create directories
mkdir -p data/mysql data/uploads

# 6. Restore images
tar -xzf ~/images.tar.gz -C data/
sudo chown -R 1000:1000 data/uploads

# 7. Start containers
docker compose up -d

# 8. Wait for MySQL
sleep 60

# 9. Restore database
docker compose exec -T mysql mysql -u root -p glowworm < ~/database.sql

# 10. Restart
docker compose restart backend celery

# 11. Update display devices
# Each display: Change URL to new server IP
# Or use DNS/mDNS for easier migration
```

---

### Scenario: Partial Restore (Specific Playlist)

**Restore one deleted playlist:**

```bash
# 1. Extract playlist from backup
docker compose exec -T mysql mysql -u root -p glowworm < backup.sql \
  --tables playlists \
  --where="id=5"

# Or manually:
# 1. Load backup in local MySQL
# 2. Export specific playlist
# 3. Import to production

# Better: Restore full database, delete unwanted changes after
```

---

## Disaster Recovery

### Recovery Time Objectives

**With good backups:**

| Scenario | Recovery Time | Data Loss |
|----------|---------------|-----------|
| Database corruption | 5-10 minutes | 0-24 hours |
| Image loss | 30-60 minutes | 0-7 days |
| Server failure | 1-2 hours | 0-24 hours |
| Complete disaster | 2-4 hours | Depends on backup age |

---

### Disaster Recovery Plan

**Preparation (Do now!):**

1. **Document system:**
   - Server IP addresses
   - Port configuration
   - Custom settings
   - Network topology

2. **Test restore monthly:**
   - Verify backups work
   - Practice restore procedure
   - Time the process

3. **Store backups off-site:**
   - Cloud storage
   - Different physical location
   - Protected from same disaster

4. **Keep backup credentials secure:**
   - Password manager
   - Encrypted storage
   - Off-site copy

---

**Execution (When disaster strikes):**

1. **Don't panic!** You have backups.

2. **Assess damage:**
   - What failed? (disk, server, network, software)
   - What's recoverable? (some data, none)
   - Latest backup age? (today, yesterday, last week)

3. **Provision new infrastructure:**
   - New server, new disk, cloud VM, whatever needed

4. **Restore from backup:**
   - Follow full restore procedure above
   - Use latest backup available

5. **Verify functionality:**
   - Test all features
   - Check data integrity
   - Confirm displays connect

6. **Document incident:**
   - What failed
   - How recovered
   - Time to recovery
   - Lessons learned

---

## Monitoring Backup Health

### Backup Verification

**Check backup exists:**
```bash
ls -lh /mnt/backup/glowworm/database-*.sql.gz
# Should show recent backup (within 24 hours)
```

**Check backup size:**
```bash
# Compare to previous backups
ls -lhS /mnt/backup/glowworm/database-*.sql.gz | head -5
# Size should be consistent (within 10%)
# Sudden size drop = potential problem
```

**Verify backup integrity:**
```bash
# Test gunzip
gunzip -t database-20251110.sql.gz
echo $?
# Output: 0 = OK, non-zero = corrupted
```

---

### Automated Verification

**Add to backup script:**

```bash
# After backup creation
NEW_BACKUP="$BACKUP_DIR/database-$DATE.sql.gz"

# Check file exists
if [ ! -f "$NEW_BACKUP" ]; then
  echo "ERROR: Backup file not created!" >> "$BACKUP_DIR/backup.log"
  exit 1
fi

# Check file size (should be > 1MB)
SIZE=$(stat -f%z "$NEW_BACKUP" 2>/dev/null || stat -c%s "$NEW_BACKUP")
if [ "$SIZE" -lt 1048576 ]; then
  echo "ERROR: Backup file too small ($SIZE bytes)" >> "$BACKUP_DIR/backup.log"
  exit 1
fi

# Test gunzip
if ! gunzip -t "$NEW_BACKUP"; then
  echo "ERROR: Backup file corrupted!" >> "$BACKUP_DIR/backup.log"
  exit 1
fi

echo "$(date): Backup verified OK" >> "$BACKUP_DIR/backup.log"
```

---

## Backup Security

### Encrypting Backups

**GPG encryption:**

```bash
# Encrypt database backup
gpg --symmetric --cipher-algo AES256 database-20251110.sql
# Prompts for passphrase
# Creates: database-20251110.sql.gpg

# Encrypt images archive
gpg --symmetric --cipher-algo AES256 images-20251110.tar.gz
```

**Decrypt when needed:**
```bash
gpg database-20251110.sql.gpg
# Prompts for passphrase
# Creates: database-20251110.sql
```

**Store passphrase securely:**
- Password manager (1Password, Bitwarden)
- Separate location from encrypted backups
- Share with trusted person (in case of emergency)

---

### Backup Access Control

**Protect backup directory:**

```bash
# Restrict permissions
chmod 700 /mnt/backup/glowworm
sudo chown -R root:root /mnt/backup/glowworm

# Only root can access
```

**Off-site credentials:**
- Use service accounts (not personal Google account)
- Enable 2FA
- Limit access to backup folders only
- Revoke access when no longer needed

---

## Backup Checklist

### Monthly Verification

- [ ] Latest database backup exists (<24 hours old)
- [ ] Latest image backup exists (<7 days old)
- [ ] Backup files not corrupted (test gunzip)
- [ ] Backup size reasonable (not 0 bytes, not 10× larger)
- [ ] Off-site backup synchronized (cloud storage up to date)
- [ ] Test restore on dev instance (verify it works)
- [ ] Cleanup old backups (free disk space)
- [ ] Document backup location and procedures
- [ ] Verify backup credentials still work
- [ ] Check backup disk space available

---

## Backup Tools

### Recommended Tools

**Rsync:**
- Incremental backups (only changed files)
- Fast and efficient
- SSH support for remote backups
- Installed by default on Linux

**Rclone:**
- Cloud storage sync (Google Drive, Dropbox, S3)
- Encryption support
- Bandwidth limiting
- Excellent for off-site backups

**Duplicity:**
- Encrypted incremental backups
- Supports many backends
- Space-efficient

**Restic:**
- Modern backup tool
- Deduplication
- Encryption built-in
- Fast and efficient

**Borgbackup:**
- Deduplication
- Compression
- Encryption
- Great for large image libraries

---

## Storage Calculations

### Backup Storage Needs

**Example: 10,000 images**

```
Database backups (30 days retention):
30 backups × 150MB each = 4.5GB

Image backups (full):
10,000 images × 4MB each = 40GB

Configuration:
100MB (all versions)

Total: ~45GB for complete backup
```

**With compression:**
- Database: 150MB → ~30MB (80% reduction)
- Images (JPEG already compressed): ~40GB (minimal reduction)
- Total: ~41GB

**With deduplication (Borg, Restic):**
- First backup: 40GB
- Incremental backups: ~500MB each (only new/changed images)
- 30 days: ~55GB total

---

## Summary

Proper backups ensure:

**✅ Protection:**
- Against hardware failure
- Against accidental deletion
- Against software bugs
- Against disasters (fire, theft, flood)

**✅ Recovery:**
- Quick restoration (30-60 minutes)
- Minimal data loss (24 hours max)
- Business continuity
- Peace of mind

**✅ Best Practices:**
- Daily database backups
- Weekly image backups
- Off-site copies
- Regular testing
- Encrypted storage

**💡 Key Takeaway:**
Don't learn the hard way! Set up automated backups TODAY. Future you will thank you! 🙏

---

## Related Documentation

- **[Upgrading](Upgrading)** - Backup before upgrading!
- **[Installation](Installation)** - Fresh install for disaster recovery
- **[Configuration](Configuration)** - Backup configuration files
- **[Troubleshooting](Troubleshooting-and-FAQ)** - Restore procedures

**Backup now, thank yourself later!** 💾✅
