# Backup & Restore Guide

Protect your images, playlists, and configuration.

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

### Critical Data (Must Backup)

**1. Database**
- Contains: Playlists, schedules, users, device authorizations, image metadata
- Size: ~100MB + 10KB per image
- Location (Docker): `data/mysql/`
- **Critical!** Loss means losing all organizational structure

**2. Uploaded Images**
- Contains: Original image files
- Size: Variable (2-5MB per image typical)
- Location (Docker): `data/uploads/`
- **Critical!** Loss means losing actual photos

---

### Important Data (Should Backup)

**3. Configuration**
- `.env` file - Environment variables and passwords
- `docker-compose.yml` - Container configuration
- `/etc/glowworm/daemon.conf` - Daemon config (if installed)

**4. Custom Modifications**
- Modified frontend code (if customized)
- Custom display modes (if created)
- Integration scripts (if written)

---

### Optional Data (Nice to Have)

**5. Logs**
- System logs and error logs
- Useful for troubleshooting
- Can be regenerated

**6. Cache Data**
- IndexedDB on display devices
- Can be regenerated from server
- Not worth backing up

---

## Backup Methods

### Database Backup

#### Method 1: mysqldump (Recommended)

**Create backup:**
```bash
# One-time backup
docker compose exec mysql mysqldump -u root -p glowworm > backup-$(date +%Y%m%d-%H%M%S).sql

# Enter MySQL root password when prompted
```

**Result:** SQL file containing complete database

**Backup size:** 10-500MB depending on number of images

---

**Backup specific tables only:**
```bash
# Backup just playlists and schedules
docker compose exec mysql mysqldump -u root -p glowworm playlists scheduled_actions > playlists-backup.sql
```

---

**Compressed backup (saves space):**
```bash
docker compose exec mysql mysqldump -u root -p glowworm | gzip > backup-$(date +%Y%m%d).sql.gz
```

**Saves ~70-80% space!**

---

#### Method 2: Docker Volume Backup

**Backup entire MySQL data directory:**

```bash
# Stop MySQL container first (important!)
docker compose stop mysql

# Create backup
sudo tar -czf mysql-backup-$(date +%Y%m%d).tar.gz -C data/mysql .

# Restart MySQL
docker compose start mysql
```

**Pros:**
- Complete backup (includes all databases, users, settings)
- Exact replica of MySQL state

**Cons:**
- Must stop MySQL first
- Larger file size
- Less portable than SQL dumps

---

### Image Files Backup

#### Method 1: Copy with rsync (Recommended)

**Initial backup:**
```bash
rsync -av --progress data/uploads/ ~/glowworm-image-backup/
```

**Incremental backup (faster):**
```bash
rsync -av --progress --delete data/uploads/ ~/glowworm-image-backup/
```

**Pros:**
- Only copies changed files
- Very fast after initial backup
- Preserves permissions and timestamps
- `--delete` removes files from backup if deleted from source

---

**Backup to external drive:**
```bash
# Mount external drive
sudo mkdir /mnt/backup
sudo mount /dev/sda1 /mnt/backup

# Backup images
rsync -av data/uploads/ /mnt/backup/glowworm-images/

# Unmount when done
sudo umount /mnt/backup
```

---

**Backup over network (to NAS):**
```bash
# Backup to network share via rsync
rsync -av data/uploads/ user@nas.local:/volume1/backups/glowworm-images/
```

---

#### Method 2: tar Archive

**Create compressed archive:**
```bash
tar -czf images-backup-$(date +%Y%m%d).tar.gz data/uploads/
```

**Pros:**
- Single file (easy to transfer)
- Compressed (saves space)

**Cons:**
- Slower than rsync
- Full backup every time (no incremental)
- Must extract entire archive to restore single file

---

### Configuration Backup

**Backup all config files:**

```bash
# Create backup directory
mkdir ~/glowworm-config-backup

# Copy files
cp .env ~/glowworm-config-backup/
cp docker-compose.yml ~/glowworm-config-backup/

# If daemon installed
sudo cp /etc/glowworm/daemon.conf ~/glowworm-config-backup/

# Create archive
tar -czf glowworm-config-$(date +%Y%m%d).tar.gz ~/glowworm-config-backup/
```

**Store securely!** Contains passwords and secrets.

---

## Automated Backups

### Daily Automated Database Backup

**Create backup script:**

```bash
nano ~/backup-glowworm.sh
```

**Script content:**
```bash
#!/bin/bash

# Configuration
BACKUP_DIR="/home/user/glowworm-backups"
RETENTION_DAYS=30
MYSQL_ROOT_PASSWORD="your-mysql-root-password"

# Create backup directory
mkdir -p "$BACKUP_DIR/database"

# Backup database
cd /home/user/glowworm  # Or your Glowworm directory
docker compose exec -T mysql mysqldump -u root -p"$MYSQL_ROOT_PASSWORD" glowworm | \
  gzip > "$BACKUP_DIR/database/glowworm-$(date +%Y%m%d-%H%M%S).sql.gz"

# Remove backups older than retention period
find "$BACKUP_DIR/database" -name "glowworm-*.sql.gz" -mtime +$RETENTION_DAYS -delete

echo "Backup completed: $(date)"
```

**Make executable:**
```bash
chmod +x ~/backup-glowworm.sh
```

**Test:**
```bash
~/backup-glowworm.sh
```

---

**Schedule with cron:**

```bash
crontab -e
```

**Add line:**
```cron
# Daily backup at 3 AM
0 3 * * * /home/user/backup-glowworm.sh >> /home/user/backup.log 2>&1
```

**Verify:**
```bash
crontab -l
```

---

### Weekly Image Backup

**Create image backup script:**

```bash
nano ~/backup-images.sh
```

**Content:**
```bash
#!/bin/bash

BACKUP_DIR="/mnt/external-drive/glowworm-images"
SOURCE_DIR="/home/user/glowworm/data/uploads"

# Incremental backup with rsync
rsync -av --delete "$SOURCE_DIR/" "$BACKUP_DIR/"

echo "Image backup completed: $(date)"
```

**Schedule weekly:**
```cron
# Sunday at 2 AM
0 2 * * 0 /home/user/backup-images.sh >> /home/user/backup-images.log 2>&1
```

---

### Backup to Cloud Storage

**Example: Rclone to Google Drive**

**Install rclone:**
```bash
curl https://rclone.org/install.sh | sudo bash
```

**Configure:**
```bash
rclone config
# Follow prompts to add Google Drive
```

**Backup script:**
```bash
#!/bin/bash

# Backup database
docker compose exec mysql mysqldump -u root -p glowworm | \
  gzip | \
  rclone rcat gdrive:glowworm-backups/database-$(date +%Y%m%d).sql.gz

# Backup images (sync)
rclone sync data/uploads/ gdrive:glowworm-backups/images/

echo "Cloud backup completed: $(date)"
```

---

## Restore Procedures

### Restore Database

#### From mysqldump File

**1. Stop backend (prevent writes during restore):**
```bash
docker compose stop backend celery
```

**2. Restore database:**
```bash
# If backup is compressed
gunzip < backup-20251110.sql.gz | docker compose exec -T mysql mysql -u root -p glowworm

# If backup is plain SQL
docker compose exec -T mysql mysql -u root -p glowworm < backup-20251110.sql
```

**Enter MySQL root password when prompted**

**3. Restart services:**
```bash
docker compose start backend celery
```

**4. Verify:**
```bash
# Check image count
docker compose exec mysql mysql -u root -p glowworm -e "SELECT COUNT(*) FROM images;"

# Check playlist count
docker compose exec mysql mysql -u root -p glowworm -e "SELECT COUNT(*) FROM playlists;"
```

---

#### From Docker Volume Backup

**1. Stop all containers:**
```bash
docker compose down
```

**2. Remove current MySQL data:**
```bash
sudo rm -rf data/mysql/*
```

**3. Extract backup:**
```bash
sudo tar -xzf mysql-backup-20251110.tar.gz -C data/mysql/
```

**4. Fix permissions:**
```bash
sudo chown -R 999:999 data/mysql/
```

**5. Start containers:**
```bash
docker compose up -d
```

---

### Restore Images

#### From rsync Backup

**Incremental restore (sync):**
```bash
rsync -av ~/glowworm-image-backup/ data/uploads/
```

**Fix permissions:**
```bash
sudo chown -R 1000:1000 data/uploads/
```

---

#### From tar Archive

**Extract archive:**
```bash
# Remove current images (if fresh install)
rm -rf data/uploads/*

# Extract backup
tar -xzf images-backup-20251110.tar.gz -C .

# Fix permissions
sudo chown -R 1000:1000 data/uploads/
```

---

### Restore Configuration

**Restore .env:**
```bash
cp ~/glowworm-config-backup/.env .
```

**Important:** Verify passwords match database state!

**Restart containers:**
```bash
docker compose down
docker compose up -d
```

---

## Disaster Recovery

### Complete System Loss

**Scenario:** Server died, hard drive failed, need to rebuild from scratch.

**Recovery steps:**

**1. Install Docker on new/rebuilt system**
```bash
# Follow Docker installation guide for your OS
```

**2. Clone Glowworm**
```bash
git clone https://github.com/nstephens/glowworm.git
cd glowworm
```

**3. Restore configuration**
```bash
# Copy backed-up .env file
cp ~/backups/.env .

# Or create new .env and edit manually
curl -O https://raw.githubusercontent.com/nstephens/glowworm/main/docker/env.example
mv env.example .env
nano .env  # Set passwords from backup
```

**4. Create data directories**
```bash
mkdir -p data/mysql data/uploads
```

**5. Restore MySQL data (Option A: Volume restore)**
```bash
# Extract MySQL data backup
sudo tar -xzf ~/backups/mysql-backup.tar.gz -C data/mysql/
sudo chown -R 999:999 data/mysql/
```

**5. Or start fresh and restore database (Option B: SQL restore)**
```bash
# Start containers
docker compose up -d

# Wait for MySQL initialization
sleep 30

# Restore database
gunzip < ~/backups/backup.sql.gz | docker compose exec -T mysql mysql -u root -p glowworm
```

**6. Restore images**
```bash
rsync -av ~/backups/glowworm-images/ data/uploads/
sudo chown -R 1000:1000 data/uploads/
```

**7. Start/Restart containers**
```bash
docker compose down
docker compose up -d
```

**8. Verify**
```bash
# Check containers running
docker compose ps

# Access web interface
curl http://localhost:3003

# Check image count
docker compose exec mysql mysql -u root -p glowworm -e "SELECT COUNT(*) FROM images;"
```

**9. Test functionality**
- Login to admin panel
- Verify playlists appear
- Verify images load
- Test display device
- Check schedules

**Recovery time:** 30-60 minutes (depending on data size)

---

### Partial Restore

**Restore only playlists:**
```bash
# Extract playlists table from backup
docker compose exec -T mysql mysql -u root -p glowworm --execute="DELETE FROM playlists;"

# Restore
docker compose exec -T mysql mysql -u root -p glowworm < playlists-backup.sql
```

**Restore only specific images:**
```bash
# Restore single directory
rsync -av ~/backups/glowworm-images/album-1/ data/uploads/
```

---

## Best Practices

### Backup Frequency

**Recommended schedule:**

| Data Type | Frequency | Method |
|-----------|-----------|--------|
| Database | Daily | mysqldump (automated) |
| Images | Weekly | rsync (incremental) |
| Configuration | After changes | Manual copy |
| Full system | Monthly | Complete tar.gz |

**Adjust based on:**
- How often you add photos (daily uploads → daily image backup)
- How often playlists change (frequent → more database backups)
- Your risk tolerance

---

### 3-2-1 Backup Strategy

**3 copies of data:**
1. Production data (on server)
2. Local backup (external drive)
3. Off-site backup (cloud, different location)

**2 different media types:**
- Server: SSD/HDD
- Backup: External drive, cloud storage

**1 off-site copy:**
- Cloud storage (Google Drive, Dropbox, S3)
- Or physical backup at different location

---

### Test Your Backups

**Monthly verification:**

```bash
# 1. Create test restore directory
mkdir /tmp/test-restore

# 2. Extract database backup
gunzip < backup.sql.gz > /tmp/test-restore/test.sql

# 3. Verify it's valid SQL
head -20 /tmp/test-restore/test.sql
# Should show SQL statements

# 4. Check size is reasonable
ls -lh /tmp/test-restore/test.sql
# Should be 10MB+ for typical database

# 5. Cleanup
rm -rf /tmp/test-restore
```

**Why test?**
- Corrupt backups discovered too late = disaster
- Backup process might be broken
- Gives confidence in recovery procedures

---

### Retention Policy

**How long to keep backups:**

**Database backups:**
- Daily backups: Keep 30 days
- Weekly backups: Keep 12 weeks
- Monthly backups: Keep 12 months
- Yearly backups: Keep 5 years

**Image backups:**
- Latest: Always keep
- Monthly: Keep 12 months
- Yearly: Keep forever (or until storage full)

**Configuration:**
- Keep all versions (small files)
- Or keep last 10 versions

---

### Storage Requirements for Backups

**Example calculation:**

```
Database: 200MB per backup
Daily backups × 30 days = 6GB
Images: 50GB
Weekly backups × 4 = 200GB
─────────────────────────
Total: ~206GB backup storage needed

Recommended: 250GB+ dedicated backup storage
```

---

## Automated Backups

### Complete Automated Backup Script

**Create comprehensive backup script:**

```bash
nano ~/glowworm-backup-all.sh
```

**Content:**
```bash
#!/bin/bash

# Configuration
BACKUP_ROOT="/mnt/backup/glowworm"
GLOWWORM_DIR="/home/user/glowworm"
MYSQL_ROOT_PASSWORD="your-password-here"
RETENTION_DAYS=30

# Create directories
mkdir -p "$BACKUP_ROOT"/{database,images,config}

# Date stamp
DATE=$(date +%Y%m%d-%H%M%S)

echo "=========================================="
echo "Glowworm Backup Started: $(date)"
echo "=========================================="

# 1. Backup Database
echo "Backing up database..."
cd "$GLOWWORM_DIR"
docker compose exec -T mysql mysqldump \
  -u root -p"$MYSQL_ROOT_PASSWORD" \
  glowworm | gzip > "$BACKUP_ROOT/database/glowworm-$DATE.sql.gz"

if [ $? -eq 0 ]; then
  echo "✅ Database backup complete"
else
  echo "❌ Database backup failed!"
  exit 1
fi

# 2. Backup Images (incremental)
echo "Backing up images..."
rsync -a --delete \
  "$GLOWWORM_DIR/data/uploads/" \
  "$BACKUP_ROOT/images/"

if [ $? -eq 0 ]; then
  echo "✅ Image backup complete"
else
  echo "❌ Image backup failed!"
fi

# 3. Backup Configuration
echo "Backing up configuration..."
cp "$GLOWWORM_DIR/.env" "$BACKUP_ROOT/config/env-$DATE"
cp "$GLOWWORM_DIR/docker-compose.yml" "$BACKUP_ROOT/config/docker-compose-$DATE.yml"

if [ -f /etc/glowworm/daemon.conf ]; then
  sudo cp /etc/glowworm/daemon.conf "$BACKUP_ROOT/config/daemon-$DATE.conf"
fi

echo "✅ Configuration backup complete"

# 4. Cleanup old database backups
echo "Cleaning up old backups..."
find "$BACKUP_ROOT/database" -name "glowworm-*.sql.gz" -mtime +$RETENTION_DAYS -delete

# 5. Create backup manifest
cat > "$BACKUP_ROOT/backup-manifest-$DATE.txt" << EOF
Glowworm Backup Manifest
Date: $(date)
Database: glowworm-$DATE.sql.gz
Images: Synced to $BACKUP_ROOT/images/
Config: env-$DATE, docker-compose-$DATE.yml

Database size: $(du -sh "$BACKUP_ROOT/database/glowworm-$DATE.sql.gz" | cut -f1)
Images size: $(du -sh "$BACKUP_ROOT/images" | cut -f1)

Total backup size: $(du -sh "$BACKUP_ROOT" | cut -f1)
EOF

echo ""
echo "=========================================="
echo "Backup Complete: $(date)"
echo "=========================================="
echo "Database: $(du -sh "$BACKUP_ROOT/database/glowworm-$DATE.sql.gz" | cut -f1)"
echo "Images: $(du -sh "$BACKUP_ROOT/images" | cut -f1)"
echo "Location: $BACKUP_ROOT"
echo "=========================================="
```

**Make executable:**
```bash
chmod +x ~/glowworm-backup-all.sh
```

---

**Schedule with cron:**

```bash
crontab -e
```

**Add:**
```cron
# Daily backup at 3 AM
0 3 * * * /home/user/glowworm-backup-all.sh >> /home/user/backup.log 2>&1

# Email on errors (if mail configured)
MAILTO=your-email@example.com
```

---

### Monitor Backup Success

**Check backup log:**
```bash
tail -50 ~/backup.log
```

**Verify backups exist:**
```bash
ls -lht /mnt/backup/glowworm/database/ | head -10
```

**Check backup sizes:**
```bash
du -sh /mnt/backup/glowworm/*
```

**Alert on backup failure (advanced):**
```bash
# In backup script, send alert if backup fails
if [ $? -ne 0 ]; then
  echo "Backup failed!" | mail -s "Glowworm Backup Alert" admin@example.com
fi
```

---

## Restore Procedures

### Full System Restore

**Complete recovery from backups:**

**1. Fresh Glowworm installation**
```bash
git clone https://github.com/nstephens/glowworm.git
cd glowworm
```

**2. Restore configuration**
```bash
cp /mnt/backup/glowworm/config/env-latest .env
cp /mnt/backup/glowworm/config/docker-compose-latest.yml docker-compose.yml
```

**3. Create data directories**
```bash
mkdir -p data/mysql data/uploads
```

**4. Restore database**
```bash
# Start MySQL only
docker compose up -d mysql
sleep 30

# Restore dump
gunzip < /mnt/backup/glowworm/database/glowworm-latest.sql.gz | \
  docker compose exec -T mysql mysql -u root -p glowworm
```

**5. Restore images**
```bash
rsync -av /mnt/backup/glowworm/images/ data/uploads/
sudo chown -R 1000:1000 data/uploads/
```

**6. Start all services**
```bash
docker compose up -d
```

**7. Verify restoration**
```bash
# Login to admin panel
curl http://localhost:3003

# Check data
docker compose exec mysql mysql -u root -p glowworm -e "SELECT COUNT(*) FROM images;"
docker compose exec mysql mysql -u root -p glowworm -e "SELECT COUNT(*) FROM playlists;"
```

---

### Restore Single Playlist

**From database backup:**

```bash
# 1. Extract specific playlist from backup
# Use a text editor or:
zgrep -A 100 "INSERT INTO \`playlists\`" backup.sql.gz | head -200 > playlist-restore.sql

# 2. Import just that playlist
docker compose exec -T mysql mysql -u root -p glowworm < playlist-restore.sql
```

---

### Restore Specific Images

**From image backup:**

```bash
# Restore specific album/directory
rsync -av /mnt/backup/glowworm/images/specific-album/ data/uploads/

# Or specific files
cp /mnt/backup/glowworm/images/abc123.jpeg data/uploads/
```

**Rescan database (if image files restored but DB entries missing):**
```bash
# Future feature: Rescan uploads directory
# Currently: Must re-upload via web interface or API
```

---

## Disaster Recovery

### Backup Failure Scenarios

**Scenario 1: Backup drive failed**
```
Primary backup: External USB drive (failed)
Solution: Use off-site backup (cloud storage)
Prevention: Always have off-site backup!
```

**Scenario 2: Forgot to backup before upgrade**
```
Upgrade broke system, no recent backup
Solution: Rollback Docker images to previous version
Prevention: Always backup before upgrades!
```

**Scenario 3: Backup corrupted**
```
Restore fails, SQL syntax errors
Solution: Try older backup
Prevention: Test backups regularly, keep multiple versions
```

---

### Emergency Backup

**If system is failing but still running:**

```bash
# Quick emergency backup before shutdown
docker compose exec mysql mysqldump -u root -p glowworm > emergency-backup-$(date +%Y%m%d).sql
cp -r data/uploads ~/emergency-images-$(date +%Y%m%d)
cp .env ~/emergency-env-$(date +%Y%m%d)

# Now safe to troubleshoot/reinstall
```

---

## Backup Verification

### Verify Database Backup

**Check backup file:**
```bash
# Decompress and check
gunzip < backup.sql.gz | head -50
# Should show SQL CREATE TABLE statements

# Check size
ls -lh backup.sql.gz
# Should be 10MB+ for typical database

# Count tables
gunzip < backup.sql.gz | grep "CREATE TABLE" | wc -l
# Should be 10+ tables
```

---

**Test restore in temporary database:**
```bash
# Create test database
docker compose exec mysql mysql -u root -p -e "CREATE DATABASE test_restore;"

# Restore to test database
gunzip < backup.sql.gz | docker compose exec -T mysql mysql -u root -p test_restore

# Verify
docker compose exec mysql mysql -u root -p test_restore -e "SHOW TABLES;"
docker compose exec mysql mysql -u root -p test_restore -e "SELECT COUNT(*) FROM images;"

# Cleanup
docker compose exec mysql mysql -u root -p -e "DROP DATABASE test_restore;"
```

---

### Verify Image Backup

**Check backup directory:**
```bash
# Count files
find ~/glowworm-image-backup -type f | wc -l
# Should match number of images in library

# Check total size
du -sh ~/glowworm-image-backup
# Should be close to source size

# Random file integrity check
md5sum data/uploads/somefile.jpg
md5sum ~/glowworm-image-backup/somefile.jpg
# Checksums should match
```

---

## Backup Troubleshooting

### "Backup taking too long"

**Causes:**
- Large image library
- Slow backup destination
- Network storage slow

**Solutions:**
- Use incremental backups (rsync)
- Compress database backups (gzip)
- Backup to fast local drive first, then sync to slow NAS
- Schedule during off-hours

---

### "Out of space on backup drive"

**Solutions:**

**Reduce retention:**
```bash
# Change from 30 to 14 days
find backups/database -name "*.sql.gz" -mtime +14 -delete
```

**Compress better:**
```bash
# Use higher compression (slower but smaller)
docker compose exec mysql mysqldump -u root -p glowworm | \
  gzip -9 > backup.sql.gz
```

**Remove old image backups:**
```bash
# Keep only last 3 image backups
ls -t image-backups/*.tar.gz | tail -n +4 | xargs rm
```

---

## Backup Security

### Encrypt Backups

**Encrypt database backup:**

```bash
# Backup and encrypt
docker compose exec mysql mysqldump -u root -p glowworm | \
  gzip | \
  gpg --symmetric --cipher-algo AES256 > backup-$(date +%Y%m%d).sql.gz.gpg

# Enter encryption password when prompted
```

**Decrypt and restore:**
```bash
gpg --decrypt backup-20251110.sql.gz.gpg | \
  gunzip | \
  docker compose exec -T mysql mysql -u root -p glowworm
```

---

**Encrypt image backup:**
```bash
# Create encrypted tar archive
tar -czf - data/uploads | \
  gpg --symmetric --cipher-algo AES256 > images-backup-$(date +%Y%m%d).tar.gz.gpg
```

---

### Secure Backup Storage

**Do's:** ✅
- ✅ Use encrypted backups for sensitive photos
- ✅ Store in multiple locations
- ✅ Use encrypted cloud storage
- ✅ Secure physical media (lock backup drives away)
- ✅ Use strong passwords for encrypted backups

**Don'ts:** ❌
- ❌ Store backups on same drive as original data
- ❌ Leave backup drives connected 24/7 (ransomware risk)
- ❌ Store passwords with backups (defeats encryption)
- ❌ Use weak encryption passwords

---

## Summary

Protect your data with regular backups:

**Essential Backups:**
- ✅ Database (daily via mysqldump)
- ✅ Images (weekly via rsync)
- ✅ Configuration (after changes)

**Backup Strategy:**
- ✅ Automated daily/weekly backups
- ✅ Multiple backup locations (local + cloud)
- ✅ Regular testing (monthly)
- ✅ Documented procedures

**Recovery Confidence:**
- ✅ Tested restore procedures
- ✅ Clear documentation
- ✅ Multiple restore points
- ✅ Disaster recovery plan

**Key Takeaway:**  
The best backup is the one you actually do regularly and test! Set it up once, automate it, test it monthly. 💾

---

## Related Documentation

- **[Configuration](Configuration)** - Where data is stored
- **[Upgrading](Upgrading)** - Backup before upgrades
- **[Installation](Installation)** - Fresh install procedures
- **[Troubleshooting](Troubleshooting-and-FAQ)** - Recovery scenarios

**Backup now, thank yourself later!** 🛡️

