# Upgrading Guide

How to update Glowworm to newer versions safely.

---

## Table of Contents

1. [Before You Upgrade](#before-you-upgrade)
2. [Docker Upgrade Process](#docker-upgrade-process)
3. [Database Migrations](#database-migrations)
4. [Breaking Changes by Version](#breaking-changes-by-version)
5. [Rollback Procedures](#rollback-procedures)
6. [Upgrade Checklist](#upgrade-checklist)

---

## Before You Upgrade

### ⚠️ Critical: Backup First!

**Always backup before upgrading!**

```bash
# 1. Backup database
docker compose exec mysql mysqldump -u root -p glowworm > backup-$(date +%Y%m%d).sql

# 2. Backup images
cp -r data/uploads ~/glowworm-backup-$(date +%Y%m%d)

# 3. Backup configuration
cp .env .env.backup-$(date +%Y%m%d)
```

> **💡 Tip:** Test your backups! Try restoring to verify they work.

---

### Review the Changelog

**Check what's new:**

1. Visit: [Changelog](Changelog)
2. Review changes since your version
3. Look for **"Breaking Changes"** section
4. Note any required manual steps

**Key things to look for:**
- New environment variables required
- Database schema changes
- New Docker volumes needed
- Configuration format changes
- Feature deprecations

---

### Check System Requirements

**Verify your setup meets new requirements:**
- Docker version still supported?
- Adequate disk space for new features?
- RAM requirements increased?
- New dependencies needed?

---

## Docker Upgrade Process

### Standard Upgrade (No Breaking Changes)

**1. Stop containers:**
```bash
cd /home/nick/websites/glowworm
docker compose down
```

**2. Pull latest images:**
```bash
docker compose pull
```

**3. Start containers:**
```bash
docker compose up -d
```

**4. Run database migrations:**
```bash
docker compose exec backend alembic upgrade head
```

**5. Verify:**
```bash
# Check all containers running
docker compose ps

# Check logs for errors
docker compose logs backend | tail -50
docker compose logs frontend | tail -50
```

**Done!** ✅

---

### Upgrade from Git (Development/Unstable)

**If you cloned the repository:**

```bash
cd /home/nick/websites/glowworm

# Backup first!
docker compose exec mysql mysqldump -u root -p glowworm > backup.sql

# Pull latest code
git fetch origin
git checkout unstable  # or main for stable
git pull

# Rebuild containers
docker compose build

# Stop old containers
docker compose down

# Start new containers
docker compose up -d

# Run migrations
docker compose exec backend alembic upgrade head
```

---

### Upgrade with Configuration Changes

**If new environment variables added:**

```bash
# 1. Stop containers
docker compose down

# 2. Update .env file
nano .env
# Add new required variables (see changelog)

# 3. Pull new images
docker compose pull

# 4. Start containers
docker compose up -d

# 5. Run migrations
docker compose exec backend alembic upgrade head
```

**Example new variables:**
```bash
# If upgrade requires Celery/Redis
CELERY_BROKER_URL=redis://glowworm-redis:6379/0
CELERY_RESULT_BACKEND=redis://glowworm-redis:6379/0
```

---

### Upgrade with Volume Changes

**If docker-compose.yml changes volumes:**

```bash
# 1. Backup data
cp -r data ~/glowworm-backup-$(date +%Y%m%d)

# 2. Download new docker-compose.yml
curl -O https://raw.githubusercontent.com/nstephens/glowworm/main/docker-compose.yml

# 3. Review changes
diff docker-compose.yml docker-compose.yml.backup

# 4. Stop containers
docker compose down

# 5. Start with new configuration
docker compose up -d

# 6. Verify data mounted correctly
docker compose exec backend ls -la /app/uploads
```

---

## Database Migrations

### Understanding Alembic

Glowworm uses Alembic for database schema migrations.

**What migrations do:**
- Add new tables
- Add/modify columns
- Create indexes
- Data transformations

**Migrations are versioned:**
- Each version has `upgrade()` and `downgrade()` functions
- Changes are tracked in `alembic_version` table
- Applied in order automatically

---

### Running Migrations

**Check current version:**
```bash
docker compose exec backend alembic current
# Shows: abc123def456 (head) <- Current version hash
```

**Check pending migrations:**
```bash
docker compose exec backend alembic history
# Shows migration history and pending upgrades
```

**Apply all pending migrations:**
```bash
docker compose exec backend alembic upgrade head
```

**Expected output:**
```
INFO  [alembic.runtime.migration] Running upgrade abc123 -> def456, Add cache invalidation fields
INFO  [alembic.runtime.migration] Running upgrade def456 -> ghi789, Add daemon tables
```

---

### Migration Failures

**If migration fails:**

```bash
# Check error message
docker compose logs backend | grep -i alembic

# Common issues:
# 1. Database connection lost
# 2. Duplicate column (migration already partially applied)
# 3. Data constraint violation
```

**Solution:**

```bash
# 1. Restore database backup
docker compose exec mysql mysql -u root -p glowworm < backup.sql

# 2. Try migration again
docker compose exec backend alembic upgrade head

# 3. If still failing, check GitHub issues or open new issue
```

---

### Manual Migration (Advanced)

**If automatic migration fails:**

```bash
# 1. Access database
docker compose exec mysql mysql -u root -p glowworm

# 2. Manually apply changes
# Example: Add missing column
ALTER TABLE cached_images ADD COLUMN checksum VARCHAR(64);

# 3. Update alembic version table
UPDATE alembic_version SET version_num='new_version_hash';

# 4. Exit
exit;
```

**⚠️ Only do this if you understand SQL and migrations!**

---

## Breaking Changes by Version

### Unstable (Latest Development)

**New Features:**
- Image Cache System (IndexedDB)
- Display Daemon (HDMI CEC control)
- Scheduler enhancements (catch-up window)

**Breaking Changes:**
- **Celery Worker Added** - New container required
  ```yaml
  # Add to docker-compose.yml:
  celery:
    image: glowworm-backend
    command: celery -A celery_worker.celery worker
  ```

**Required Actions:**
1. Add Celery service to docker-compose.yml
2. Add Redis if not present
3. Restart all containers
4. Run migrations: `alembic upgrade head`

**New Environment Variables:**
```bash
CELERY_BROKER_URL=redis://glowworm-redis:6379/0
CELERY_RESULT_BACKEND=redis://glowworm-redis:6379/0
```

---

### Version 1.0 → 2.0 (Example - Future)

**When we eventually release v2.0, changes might include:**

**Breaking Changes:**
- Database schema overhaul
- New authentication system
- API endpoint restructuring

**Migration Guide:**
1. Backup everything
2. Export data via old API
3. Fresh install of v2.0
4. Import data via new API
5. Reconfigure displays

**Would be documented here when released**

---

## Rollback Procedures

### Rollback Docker Images

**If upgrade breaks something:**

```bash
# 1. Stop new containers
docker compose down

# 2. Restore database backup
docker compose up -d mysql  # Start MySQL only
docker compose exec mysql mysql -u root -p glowworm < backup.sql

# 3. Use previous image versions
# Edit docker-compose.yml to pin versions:
services:
  backend:
    image: nstephens/glowworm-backend:1.0.0  # Previous version
  frontend:
    image: nstephens/glowworm-frontend:1.0.0  # Previous version
```

**4. Start old version:**
```bash
docker compose up -d
```

---

### Rollback Database Migration

**If migration broke database:**

```bash
# Check current version
docker compose exec backend alembic current

# Downgrade one version
docker compose exec backend alembic downgrade -1

# Or downgrade to specific version
docker compose exec backend alembic downgrade abc123def456

# Or rollback all migrations (extreme!)
docker compose exec backend alembic downgrade base
```

**Then restore backup:**
```bash
docker compose exec mysql mysql -u root -p glowworm < backup.sql
```

---

## Upgrade Checklist

Use this checklist for every upgrade:

### Pre-Upgrade

- [ ] **Read changelog** - Know what's changing
- [ ] **Backup database** - `mysqldump` to file
- [ ] **Backup images** - Copy `data/uploads`
- [ ] **Backup .env** - Save configuration
- [ ] **Check disk space** - Adequate free space?
- [ ] **Note current version** - For rollback reference
- [ ] **Schedule downtime** - Warn users if public-facing
- [ ] **Test on dev first** - If possible, test upgrade on dev instance

---

### Upgrade Steps

- [ ] **Stop containers** - `docker compose down`
- [ ] **Pull new images** - `docker compose pull`
- [ ] **Update .env** - Add new required variables
- [ ] **Update docker-compose.yml** - If instructed in changelog
- [ ] **Start containers** - `docker compose up -d`
- [ ] **Run migrations** - `alembic upgrade head`
- [ ] **Check logs** - Look for errors
- [ ] **Verify all containers running** - `docker compose ps`

---

### Post-Upgrade Verification

- [ ] **Access admin panel** - Verify login works
- [ ] **Upload test image** - Verify upload works
- [ ] **Create test playlist** - Verify playlist system works
- [ ] **Test display device** - Verify slideshow works
- [ ] **Check WebSocket** - Verify real-time updates work
- [ ] **Test scheduler** - Verify schedules still work
- [ ] **Monitor for 24 hours** - Watch for issues
- [ ] **Remove old backups** - After confirming stable (keep recent ones)

---

### If Issues Arise

- [ ] **Check logs** - `docker compose logs`
- [ ] **Review changelog** - Did you miss a step?
- [ ] **Search GitHub issues** - Known problem?
- [ ] **Rollback if critical** - Restore backup
- [ ] **Report bug** - Open GitHub issue with details

---

## Common Upgrade Scenarios

### Scenario 1: Minor Update (Patch Release)

**Example: 1.0.0 → 1.0.1 (bug fixes only)**

**Process:**
```bash
docker compose down
docker compose pull
docker compose up -d
```

**Time:** 2-5 minutes  
**Risk:** Very low  
**Backup:** Recommended but low-priority  

---

### Scenario 2: Feature Update (Minor Release)

**Example: 1.0.0 → 1.1.0 (new features, no breaking changes)**

**Process:**
```bash
# Backup first!
docker compose exec mysql mysqldump -u root -p glowworm > backup.sql

# Upgrade
docker compose down
docker compose pull
docker compose up -d

# Migrate database
docker compose exec backend alembic upgrade head

# Verify
docker compose ps
```

**Time:** 5-10 minutes  
**Risk:** Low  
**Backup:** **Required**  

---

### Scenario 3: Major Update (Breaking Changes)

**Example: 1.0.0 → 2.0.0 (major changes, breaking changes)**

**Process:**
```bash
# Backup EVERYTHING
docker compose exec mysql mysqldump -u root -p glowworm > backup.sql
cp -r data/uploads ~/backup-images
cp .env .env.backup

# Review upgrade guide in changelog
# Follow version-specific instructions

# Update configuration files
nano .env  # Add new required variables
nano docker-compose.yml  # Update if needed

# Upgrade
docker compose down
docker compose pull
docker compose up -d

# Run migrations
docker compose exec backend alembic upgrade head

# Thorough verification
# Test all features
# Monitor for issues
```

**Time:** 15-30 minutes  
**Risk:** Medium  
**Backup:** **CRITICAL**  

---

## Version-Specific Migration Guides

### Upgrading to Unstable (Current)

**New features added:**
- Image Cache System (IndexedDB)
- Display Daemon (HDMI CEC control)
- Scheduler enhancements

**Breaking Changes:**

**1. Celery Worker Required**

Add to `docker-compose.yml`:
```yaml
services:
  celery:
    image: glowworm-backend
    container_name: glowworm-celery
    command: celery -A celery_worker.celery worker --loglevel=info
    environment:
      - DATABASE_URL=mysql+pymysql://${MYSQL_USER}:${MYSQL_PASSWORD}@${MYSQL_HOST}:${MYSQL_PORT}/${MYSQL_DATABASE}
      - CELERY_BROKER_URL=redis://glowworm-redis:6379/0
      - CELERY_RESULT_BACKEND=redis://glowworm-redis:6379/0
    depends_on:
      - mysql
      - redis
    networks:
      - glowworm-network
```

**2. Redis Required**

Add to `docker-compose.yml`:
```yaml
services:
  redis:
    image: redis:7-alpine
    container_name: glowworm-redis
    networks:
      - glowworm-network
```

**3. Alembic Volume Mount**

Add to backend service:
```yaml
services:
  backend:
    volumes:
      - ./backend/alembic:/app/alembic:ro
```

**4. Database Migrations**

Three new migrations to run:
```bash
docker compose exec backend alembic upgrade head
```

**New tables created:**
- `device_commands` - Daemon command queue
- `device_daemon_status` - Daemon health tracking
- `scheduled_actions` - Device action schedules

**5. Environment Variables**

Add to `.env`:
```bash
CELERY_BROKER_URL=redis://glowworm-redis:6379/0
CELERY_RESULT_BACKEND=redis://glowworm-redis:6379/0
```

---

### Complete Upgrade Procedure

```bash
# 1. Backup
docker compose exec mysql mysqldump -u root -p glowworm > backup.sql
cp -r data/uploads ~/backup-images

# 2. Stop containers
docker compose down

# 3. Update docker-compose.yml (add Celery, Redis)
# Download latest:
curl -O https://raw.githubusercontent.com/nstephens/glowworm/unstable/docker-compose.yml

# Or manually add services above

# 4. Update .env (add new variables)
nano .env
# Add: CELERY_BROKER_URL, CELERY_RESULT_BACKEND

# 5. Pull new images
docker compose pull

# 6. Start containers
docker compose up -d

# 7. Wait for startup (30 seconds)
sleep 30

# 8. Run migrations
docker compose exec backend alembic upgrade head

# 9. Verify
docker compose ps
# Should show: backend, frontend, mysql, celery, redis all "Up"

# 10. Test
# - Access admin panel
# - Upload test image
# - Create test playlist
# - Test display device
# - Check scheduler works
```

---

## Database Migrations

### Migration Process

**Automatic (Recommended):**
```bash
docker compose exec backend alembic upgrade head
```

**Step-by-Step:**
```bash
# Check current version
docker compose exec backend alembic current

# See pending migrations
docker compose exec backend alembic history

# Upgrade one version at a time (safer)
docker compose exec backend alembic upgrade +1

# Or upgrade to specific version
docker compose exec backend alembic upgrade abc123def456

# Or upgrade to latest
docker compose exec backend alembic upgrade head
```

---

### Verifying Migrations

**Check migration status:**
```bash
# Current version
docker compose exec backend alembic current

# Should show: (head) <- Indicates at latest version
```

**Verify database changes:**
```bash
# Access database
docker compose exec mysql mysql -u root -p glowworm

# Check new tables exist
SHOW TABLES;

# Check new columns exist
DESCRIBE images;
DESCRIBE playlists;

# Exit
exit;
```

---

### Migration Troubleshooting

**"Table already exists" error:**
```bash
# Migration trying to create existing table
# Usually means: migration already partially applied

# Solution: Skip to next version
docker compose exec backend alembic upgrade +1
```

**"Column not found" error:**
```bash
# Migration expects column that doesn't exist
# Usually means: skipped a migration

# Solution: Check migration history
docker compose exec backend alembic history
# Apply missing migrations in order
```

**"Database locked" error:**
```bash
# Another process accessing database

# Solution: Stop all containers except MySQL
docker compose stop backend frontend celery
# Run migration
docker compose exec backend alembic upgrade head
# Restart all
docker compose up -d
```

---

## Breaking Changes by Version

### Unstable → v1.0 (When Released)

**When unstable becomes v1.0, expect:**

**Stabilization:**
- Feature freeze
- Bug fixes only
- Documentation polished
- Performance optimizations

**Possible Breaking Changes:**
- Configuration format standardization
- API endpoint versioning
- Database optimization (migrations required)

**Will be documented in:** Release notes when published

---

### Future Breaking Changes (Planned)

**If we implement these features, they may require manual intervention:**

**Multi-tenancy:**
- Organizations and user scoping
- Database schema changes
- Migration from single-tenant to multi-tenant

**Cloud Storage:**
- S3/Cloudinary integration
- Image migration from local to cloud
- Configuration changes

**Advanced Scheduling:**
- Cron-like expressions
- Complex rule engine
- Database schema updates

**These are hypothetical** - will be documented when/if implemented.

---

## Rollback Procedures

### When to Rollback

**Consider rollback if:**
- Critical features broken after upgrade
- Data corruption or loss
- Performance significantly degraded
- Cannot complete migration
- Displays stop working

**Don't rollback for:**
- Minor UI changes you don't like
- New features you don't need (just don't use them)
- Easily fixable configuration issues

---

### Rollback Steps

**1. Stop new version:**
```bash
docker compose down
```

**2. Restore database:**
```bash
# Start MySQL only
docker compose up -d mysql

# Wait for MySQL to be ready
sleep 10

# Restore backup
docker compose exec mysql mysql -u root -p glowworm < backup.sql
```

**3. Restore images (if changed):**
```bash
rm -rf data/uploads
cp -r ~/backup-images data/uploads
sudo chown -R 1000:1000 data/uploads
```

**4. Restore configuration:**
```bash
cp .env.backup .env
cp docker-compose.yml.backup docker-compose.yml
```

**5. Start old version:**
```bash
docker compose up -d
```

**6. Verify:**
```bash
docker compose ps
docker compose logs backend | tail -50
```

**7. Test:**
- Access admin panel
- Verify images appear
- Test playlists work
- Check displays connect

---

### Downgrade Database

**If you need to downgrade schema:**

```bash
# Downgrade one version
docker compose exec backend alembic downgrade -1

# Downgrade to specific version
docker compose exec backend alembic downgrade abc123def456

# Downgrade to initial state (dangerous!)
docker compose exec backend alembic downgrade base
```

**⚠️ Warning:** Downgrading may lose data if new version added columns/tables!

---

## Upgrade Checklist

### 1 Week Before

- [ ] Review changelog for upcoming release
- [ ] Test upgrade on development instance (if available)
- [ ] Plan downtime window (if public-facing)
- [ ] Warn users of scheduled maintenance
- [ ] Prepare rollback plan

### 1 Day Before

- [ ] Verify backups are current
- [ ] Test backup restoration
- [ ] Document current configuration
- [ ] Review breaking changes
- [ ] Prepare emergency contacts

### During Upgrade

- [ ] Create fresh backup
- [ ] Follow upgrade procedure exactly
- [ ] Monitor logs during migration
- [ ] Don't skip verification steps
- [ ] Keep backup accessible until verified

### After Upgrade

- [ ] Verify all features working
- [ ] Test critical workflows
- [ ] Monitor for 24-48 hours
- [ ] Document any issues encountered
- [ ] Keep backups for 1 week minimum
- [ ] Update internal documentation

---

## Emergency Recovery

### Complete System Failure

**If upgrade completely breaks system:**

```bash
# 1. Don't panic!
# 2. Stop everything
docker compose down

# 3. Restore database
docker compose up -d mysql
sleep 10
docker compose exec mysql mysql -u root -p glowworm < backup.sql

# 4. Restore images
rm -rf data/uploads
cp -r ~/backup-images data/uploads

# 5. Restore configuration
cp .env.backup .env
cp docker-compose.yml.backup docker-compose.yml

# 6. Pull old image version (if known)
# Edit docker-compose.yml to pin old version

# 7. Start system
docker compose up -d

# 8. Verify working
# Access admin panel
# Test basic operations

# 9. Report issue on GitHub
# Include: version numbers, error logs, migration output
```

---

### Data Corruption

**If data appears corrupted after upgrade:**

**Symptoms:**
- Images missing
- Playlists empty
- Display assignments lost
- User accounts gone

**Recovery:**

```bash
# 1. STOP - Don't make changes!
docker compose down

# 2. Restore database completely
docker compose up -d mysql
docker compose exec mysql mysql -u root -p glowworm < backup.sql

# 3. Check data
docker compose exec mysql mysql -u root -p glowworm
SELECT COUNT(*) FROM images;
SELECT COUNT(*) FROM playlists;
exit;

# 4. If data looks good, start system
docker compose up -d
```

---

## Upgrade Best Practices

### Do's ✅

✅ **Always backup before upgrading**  
✅ **Read changelog completely**  
✅ **Test on development instance first**  
✅ **Apply updates during low-usage periods**  
✅ **Monitor logs during and after upgrade**  
✅ **Keep backups for 1+ week after upgrade**  
✅ **Document your specific configuration**  
✅ **Test restore procedures periodically**  

---

### Don'ts ❌

❌ **Don't skip backups** ("it's just a small update")  
❌ **Don't upgrade without reading changelog**  
❌ **Don't upgrade during peak usage**  
❌ **Don't assume migrations are optional**  
❌ **Don't delete backups immediately**  
❌ **Don't upgrade multiple versions at once**  
❌ **Don't modify database during migration**  
❌ **Don't panic if something breaks** (you have backups!)  

---

## Getting Help with Upgrades

**Before upgrade:**
- Review: [Changelog](Changelog)
- Check: [GitHub Releases](https://github.com/nstephens/glowworm/releases)
- Read: Release notes thoroughly

**During upgrade issues:**
- Check: Container logs (`docker compose logs`)
- Review: Migration output
- Search: [GitHub Issues](https://github.com/nstephens/glowworm/issues)

**After upgrade problems:**
- Try: Rollback procedure (see above)
- Report: [New GitHub Issue](https://github.com/nstephens/glowworm/issues/new)
- Include: Version numbers, logs, migration output, configuration

---

## Keeping Up to Date

### Check for Updates

**GitHub Watch:**
- Star the repository
- Watch for releases
- Get notifications for new versions

**Manual Check:**
```bash
# Check your current version
docker compose exec backend python -c "print('Version check needed')"

# Compare to latest release
# Visit: https://github.com/nstephens/glowworm/releases
```

**Future:** Built-in update checker (planned feature)

---

### Update Frequency Recommendations

**Security Updates:**
- Apply immediately when released
- Don't wait for scheduled maintenance

**Feature Updates:**
- Apply within 1 week of release
- Test on dev instance first

**Major Version Updates:**
- Plan carefully (breaking changes likely)
- Read migration guide thoroughly
- Schedule dedicated maintenance window
- Have rollback plan ready

---

## Next Steps

**Related Documentation:**
- **[Installation](Installation)** - Initial setup
- **[Configuration](Configuration)** - Settings and customization
- **[Backup & Restore](Backup-and-Restore)** - Data protection
- **[Troubleshooting](Troubleshooting-and-FAQ)** - If issues arise
- **[Changelog](Changelog)** - Version history

**Safe upgrading!** 🚀

