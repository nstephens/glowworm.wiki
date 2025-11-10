# Changelog

Version history and release notes for Glowworm.

All notable changes to this project are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [Unreleased] - Unstable Branch

> **Note:** These features are currently in the `unstable` branch. They are fully implemented and tested but pending broader testing before promotion to `main`. Not yet deployed to production.

---

### Added

#### Display Device Image Cache & Reliability System

**99.9%+ Image Load Reliability**

The image cache system eliminates blank screens and broken image icons through intelligent client-side caching.

**Key Features:**
- **IndexedDB Storage:** 10-12GB capacity on Raspberry Pi
- **Automatic Preloading:** Background download when playlist assigned
- **Cache-First Serving:** 0ms load time for cached images
- **Offline Capability:** Works without network after first load
- **Smart Downloads:** Parallel fetching with rate limiting
- **Retry Logic:** Exponential backoff for failed downloads

**Cache Invalidation:**
- **Automatic:** MD5 checksum validation detects server-side changes
- **Manual:** Admin-triggered cache clearing via WebSocket
- **TTL-Based:** Optional time-based expiration

**Performance:**
- First load: 88 images in ~17 seconds
- Subsequent loads: Instant (0ms load time)
- Bandwidth savings: 99%+ after initial cache
- Delta updates: Only downloads changed images

**Documentation:** [Image Cache System](Image-Cache-System)

---

#### Display Device Daemon System

**Remote Display Control via HDMI CEC**

Optional daemon service enables remote control of display power and HDMI input switching.

**Features:**
- **Power Control:** Turn displays on/off remotely
- **Input Switching:** Change HDMI sources programmatically
- **Device Detection:** Automatic TV/display discovery
- **Status Monitoring:** Real-time daemon health in admin panel

**Installation:**
- One-command installation script
- Interactive setup wizard
- Automatic systemd service configuration
- Built-in health monitoring

**Admin Interface:**
- Power control buttons on Displays page
- Quick-action switch to Glowworm input
- HDMI input selection menu
- Live daemon status indicators

**Documentation:** [Display Daemon & CEC Control](Display-Daemon-and-CEC-Control)

---

#### Automated Display Actions Scheduler

**Schedule Display Power & Input Changes**

Automate display operations with time-based scheduling.

**Capabilities:**
- **Power Scheduling:** Auto power on/off at specific times
- **Input Scheduling:** Auto switch HDMI inputs
- **Recurring Schedules:** Daily patterns (Mon-Fri 8 AM-6 PM)
- **Specific Date Schedules:** One-time or annual events
- **Persistent Execution:** Catch-up window handles server downtime

**Use Cases:**
- Business hours automation (power on Mon-Fri 8 AM, off at 6 PM)
- Energy savings (auto power-off overnight)
- Input rotation (Photos during day, TV at night)
- Event-driven actions

**Integration:**
- Works with Display Daemon (requires daemon installed)
- Priority-based conflict resolution
- Configurable catch-up window (default: 10 minutes)
- Real-time execution (60-second evaluation interval)

**Documentation:** [Scheduler](Scheduler)

---

#### Scheduler UI Improvements

**Reorganized Navigation:**
- Scheduler menu split into two sections:
  - **Playlists:** Schedule which playlists play when
  - **Device Actions:** Schedule display power and input changes
- Accordion-style menu for cleaner navigation
- Consistent header styling across admin pages

**Enhanced Displays Page:**
- Playlist controls at top (most frequently used)
- Schedule status widget prominently displayed
- Device controls in collapsible section
- Improved visual hierarchy and spacing

---

### Changed

#### Scheduler Reliability

**Improved Schedule Evaluation:**
- More robust checking every minute
- Better handling of edge cases at day boundaries
- Improved timezone handling
- Persistent execution with catch-up

**Performance Optimizations:**
- Indexed database queries for faster lookups
- Reduced polling overhead for daemon communication
- Optimized device command queue processing

---

### Technical Details

#### Backend Infrastructure

**New API Endpoints:**
- `/api/playlists/{id}/images/manifest` - Image manifest with checksums
- `/api/device-daemon/*` - Device registration, command queue, status
- `/api/scheduler-actions/*` - CRUD for scheduled device actions
- Rate limiting: 20 req/min per device on daemon endpoints

**Database Enhancements:**
- New tables: `device_commands`, `device_daemon_status`, `scheduled_actions`
- Execution tracking: `last_executed_at`, `catch_up_window_minutes`
- Comprehensive indexing for performance

**Background Processing:**
- Celery tasks for schedule evaluation (every minute)
- Device action evaluation alongside playlist schedules
- Graceful error handling and retry logic

---

#### Frontend Infrastructure

**New Services:**
- `ImageCacheService.ts` - Core IndexedDB operations (1,578 lines)
- `PreloadManager.ts` - Download orchestration (902 lines)

**Enhanced Service Worker:**
- Cache-first request interception (183 lines added)
- IndexedDB integration
- Fallback chain: IndexedDB → Cache API → Network

**IndexedDB Schema:**
- Database: `glowworm_image_cache` (v1)
- Object Store: `cached_images`
- Indexes: `by_playlist`, `by_cached_at`, `by_last_accessed`, `by_expires_at`

---

#### Daemon Architecture

**Python Daemon Service:**
- Lightweight daemon (~5-10MB memory footprint)
- Polls backend every 5-30 seconds (configurable)
- Automatic reconnection on network failures
- Comprehensive logging to systemd journal

**CEC Integration:**
- Uses `cec-client` for HDMI CEC communication
- Automatic adapter detection (`/dev/cec0`, `/dev/cec1`)
- Device scanning and address resolution
- Robust timeout handling and error recovery

---

### Browser Compatibility

**IndexedDB Support:**
- ✅ Chrome, Firefox, Safari, Edge (all modern browsers)
- ✅ Chromium on Raspberry Pi (fully supported)
- ⚠️ Storage quota varies by browser and OS
- ⚠️ Service Worker requires HTTPS in production (HTTP OK for localhost)

---

### Known Issues & Limitations

#### Image Cache

- Checksum validation requires `Image.file_hash` field populated
- Images without checksums cache but won't auto-invalidate
- Manual cache clear requires WebSocket connection
- First playlist load requires full download
- Network interruptions during initial download may need page refresh

#### HDMI CEC Compatibility

- CEC functionality varies by TV manufacturer and model
- Some TVs may not respond to all CEC commands
- "Smart" TVs may default to built-in apps on power-on
- Input switching reliability depends on TV's CEC implementation

#### Daemon Requirements

- Requires Raspberry Pi (or compatible) with HDMI CEC support
- Requires `cec-utils` package installation
- Device must have direct HDMI connection to display
- Network connectivity required for backend communication

#### Scheduler Catch-Up

- Actions missed by more than catch-up window won't execute
- Prevents unexpected actions hours/days late
- Window configurable per action (default: 10 minutes)

---

### Upgrade Notes

#### Database Migration Required

**Three new migrations** add device daemon and scheduler tables:
```bash
docker compose exec backend alembic upgrade head
```

**Tables added:**
- `device_commands` - Daemon command queue
- `device_daemon_status` - Daemon health tracking
- `scheduled_actions` - Device action schedules

**No data loss** - All existing schedules and displays preserved

---

#### New Dependencies

**Backend:**
- No new Python packages required (existing dependencies)

**Frontend:**
- No new npm packages required
- Uses browser-native IndexedDB (no library)

**Daemon:**
- Requires `cec-utils` on target device
- Auto-installed by setup script

---

#### Configuration Updates

**Environment Variables:**
- No changes required for basic operation
- Optional: Configure rate limiting in backend settings
- Daemon configuration via interactive setup wizard
- Image cache configured automatically (zero-config)

**Docker Compose:**
- Celery and Redis containers now required
- Alembic volume mount added
- See upgrade guide for details

---

#### Image Cache Setup

**Automatic activation:**
- No admin configuration needed
- Activates on first display device load
- Background preload when playlist loads
- IndexedDB created automatically

**For Existing Displays:**
- Rebuild frontend container (to include cache features)
- Hard refresh display devices (Ctrl+Shift+R)
- Cache populates automatically on next playlist load
- Monitor browser console for cache progress

---

### Migration Path

**From Previous Version:**

1. **Backup first!**
   ```bash
   docker compose exec mysql mysqldump -u root -p glowworm > backup.sql
   ```

2. **Pull latest code:**
   ```bash
   git pull origin unstable
   ```

3. **Update docker-compose.yml** (if needed)
   - Add Celery and Redis services
   - See: [Upgrading Guide](Upgrading)

4. **Restart containers:**
   ```bash
   docker compose down
   docker compose up -d
   ```

5. **Run migrations:**
   ```bash
   docker compose exec backend alembic upgrade head
   ```

6. **Verify:**
   - All containers running: `docker compose ps`
   - Access admin panel
   - Test features

**Rollback Support:**
- All migrations have `downgrade()` functions
- Can rollback safely if issues
- Daemon optional - existing functionality unaffected

---

## Future Enhancements (Planned)

### Image Cache System
- [ ] Broadcast `clear_cache` to all devices
- [ ] Selective invalidation (single image via WebSocket)
- [ ] Cache version tagging for major updates
- [ ] Invalidation statistics in admin panel
- [ ] Partial image updates (binary diff)
- [ ] Compression before caching
- [ ] Multi-tier cache (memory + IndexedDB)

### Device Actions Scheduler
- [ ] Multiple actions per schedule (power + input combined)
- [ ] Conditional actions (only if display is off, etc.)
- [ ] Action templates for common scenarios

### Monitoring & Alerts
- [ ] Dashboard with action success/failure statistics
- [ ] Historical execution log viewer
- [ ] Cache health monitoring dashboard

### UI Improvements
- [ ] Drag-and-drop schedule reordering
- [ ] Schedule conflict detection and warnings
- [ ] Quick schedule templates
- [ ] Mobile-optimized daemon controls
- [ ] Visual cache status in admin panel

---

## Version Numbering

**Semantic Versioning:** MAJOR.MINOR.PATCH

- **MAJOR:** Breaking changes (1.0 → 2.0)
- **MINOR:** New features, backwards compatible (1.0 → 1.1)
- **PATCH:** Bug fixes, no new features (1.0.0 → 1.0.1)

**Current status:**
- **unstable branch:** Pre-release, active development
- **main branch:** Stable releases (versions will be tagged)

---

## Release History

### Unstable (Current Development)

**Status:** ✅ Fully functional, pending broader testing

**Major Features:**
- Image Cache & Reliability System
- Display Daemon (HDMI CEC Control)
- Automated Display Actions Scheduler
- Scheduler UI improvements

**Code Changes:**
- ~3,500 lines added (cache system)
- ~1,000 lines added (daemon)
- ~500 lines added (scheduler enhancements)

**Testing Status:**
- ✅ Development testing complete
- ✅ Working on test deployments
- ⏳ Pending multi-device testing
- ⏳ Pending TV compatibility matrix expansion

---

### v1.0.0 (When Released)

**When unstable is promoted to main:**

**Expected timeline:** TBD (when testing complete)

**Will include:**
- All features from unstable
- Bug fixes from testing
- Documentation finalization
- Performance optimizations

**Breaking changes from unstable → v1.0:**
- None expected (unstable already has breaking changes applied)

---

## Changelog Conventions

**Types of Changes:**
- **Added:** New features
- **Changed:** Changes to existing functionality
- **Deprecated:** Soon-to-be removed features
- **Removed:** Features removed in this release
- **Fixed:** Bug fixes
- **Security:** Vulnerability fixes or security improvements

**Audience:**
- Primary: End users and administrators
- Secondary: Developers and contributors

---

## How to Check Your Version

**Check installed version:**

```bash
# View Docker image tags
docker compose images

# Or check backend version
docker compose exec backend python -c "import main; print(main.__version__)"
```

**Check latest release:**
- Visit: [GitHub Releases](https://github.com/nstephens/glowworm/releases)
- Or check: [Unstable Branch](https://github.com/nstephens/glowworm/tree/unstable)

---

## Staying Updated

**Watch for releases:**
1. Star the repository on GitHub
2. Watch for releases (Settings → Custom → Releases)
3. Get notified when new versions publish

**Check for updates:**
- Visit releases page periodically
- Subscribe to GitHub notifications
- Join discussions (if available)

**Update frequency:**
- **Security updates:** Apply immediately
- **Feature updates:** Review changelog, plan upgrade
- **Major versions:** Test on dev instance first

**See:** [Upgrading Guide](Upgrading) for update procedures

---

## Version-Specific Notes

### Unstable → v1.0 Migration

**When v1.0 releases, users on unstable should:**

1. **Review v1.0 changelog** (check for any additional changes)
2. **Backup before upgrading** (safety first)
3. **Pull v1.0 code:**
   ```bash
   git fetch origin
   git checkout main
   git pull
   ```
4. **Rebuild containers:**
   ```bash
   docker compose pull
   docker compose down
   docker compose up -d
   ```
5. **Run any new migrations:**
   ```bash
   docker compose exec backend alembic upgrade head
   ```
6. **Verify everything works**

**Expected:** Smooth upgrade (no breaking changes expected)

---

## Contributing to Changelog

**Found a bug in changelog?**
- Open issue on GitHub
- Or submit pull request with fix

**Suggest changelog improvements:**
- Request more details on specific features
- Ask for clarification on upgrade paths
- Suggest better organization

---

## Related Documentation

**Upgrading:**
- [Upgrading Guide](Upgrading) - How to update
- [Installation](Installation) - Fresh install procedures
- [Configuration](Configuration) - New settings in releases

**Features:**
- [Image Cache System](Image-Cache-System) - Cache feature details
- [Display Daemon](Display-Daemon-and-CEC-Control) - Daemon details
- [Scheduler](Scheduler) - Scheduling details
- [Features Overview](Features-Overview) - All features

**Stay current!** 📦

