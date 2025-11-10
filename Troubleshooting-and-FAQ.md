# Troubleshooting & FAQ

Common issues, solutions, and frequently asked questions.

---

## Table of Contents

1. [Common Issues](#common-issues)
2. [Display Device Issues](#display-device-issues)
3. [Image Upload Issues](#image-upload-issues)
4. [Performance Issues](#performance-issues)
5. [Network & Connectivity](#network--connectivity)
6. [Scheduler Issues](#scheduler-issues)
7. [Frequently Asked Questions](#frequently-asked-questions)
8. [Diagnostic Tools](#diagnostic-tools)
9. [Getting Help](#getting-help)

---

## Common Issues

### "Images not loading on display" / Blank screens

**Symptoms:**
- Display shows blank screen or broken image icons
- Some images load, others don't
- Intermittent loading failures

**Solutions:**

**1. Check IndexedDB Cache:**
```javascript
// Open DevTools (F12) on display device
// Go to: Application → IndexedDB → glowworm_image_cache
// Should show cached_images with entries

// Check cache stats in console:
const stats = await imageCacheService.getCacheStats();
console.log(stats);
```

**2. Clear and Rebuild Cache:**
- **From Admin Panel:**
  - Go to Displays page
  - Click "Clear Cache" button for affected display
  - Display will re-download all images
  
- **From Display Device:**
  - Open DevTools (F12)
  - Application → Storage → IndexedDB
  - Right-click `glowworm_image_cache` → Delete database
  - Hard refresh (Ctrl+Shift+R)

**3. Check Network Connectivity:**
```bash
# On display device, check connection to server
curl http://YOUR_SERVER_IP:8001/api/health
# Should return: {"status": "healthy"}
```

**4. Check Image URLs:**
- Open browser console on display (F12)
- Look for 404 errors on image requests
- Verify URLs match pattern: `/api/images/{id}/smart?device_token=...`

**5. Check Service Worker:**
```javascript
// DevTools console on display
navigator.serviceWorker.getRegistrations().then(regs => {
  console.log('Service Workers:', regs.length);
  // Should show 1 registration
});
```

---

### "Display won't authorize" / Stuck on authorization screen

**Symptoms:**
- Display shows "Waiting for authorization"
- Device not appearing in admin panel's pending list
- Device shows code but admin can't see it

**Solutions:**

**1. Verify Network Connection:**
```bash
# On display device
ping YOUR_SERVER_IP
# Should show successful pings
```

**2. Check WebSocket Connection:**
- Open DevTools (F12) on display
- Console tab - look for WebSocket errors
- Should see: "WebSocket connected successfully"

**3. Check Device Cookie:**
- Display creates a cookie with device token
- Clear browser cookies if issues
- Hard refresh (Ctrl+Shift+R)
- New device code will generate

**4. Verify Backend is Running:**
```bash
docker compose ps
# All services should show "Up"
```

**5. Check Backend Logs:**
```bash
docker compose logs backend | grep "device registration"
# Look for registration attempts
```

**6. Try Different Browser:**
- Chromium issues? Try Firefox
- Incognito/Private mode for clean state

---

### "Slideshow not starting" / Playlist not playing

**Symptoms:**
- Display authorized but shows blank screen
- No images appearing
- Stuck on "Authorized" message

**Checklist:**

- [ ] Display is **authorized** (not pending)
- [ ] Playlist is **assigned** to display
- [ ] Playlist has **images** in it (not empty)
- [ ] Images have **uploaded successfully**
- [ ] Network connection is **stable**

**Solutions:**

**1. Check Playlist Assignment:**
```
Admin Panel → Displays → Find your display
Look for: "Assigned Playlist" field
Should show playlist name, not "None"
```

**2. Verify Playlist Has Images:**
```
Admin Panel → Playlists → Open assigned playlist
Should show image thumbnails
If empty, add images to playlist
```

**3. Check Browser Console:**
```javascript
// F12 → Console tab on display device
// Look for errors like:
// ❌ "Failed to load playlist"
// ❌ "No images in playlist"
// ❌ "WebSocket disconnected"
```

**4. Force Refresh:**
```
Admin Panel → Displays → Click "Refresh Browser"
Or on display device: Ctrl+Shift+R
```

**5. Check Cache Preload:**
```
// Console on display should show:
[DisplayView] 🚀 Starting IndexedDB cache preload...
[PreloadManager] ✓ Downloaded 88/88...
[DisplayView] ✅ Cache preload complete
```

---

## Display Device Issues

### "Display shows old images" / Images not updating

**Cause:** Cache not invalidated after server-side changes

**Solutions:**

**1. Automatic (Checksum Validation):**
- Should happen automatically on next page load
- System compares cached checksums to server checksums
- Mismatches trigger automatic re-download

**Check if working:**
```
// Console should show:
[PreloadManager] Cache invalidation: Image 665 checksum mismatch
[PreloadManager] ✓ Downloaded 1/1: updated-image.jpg
```

**2. Manual Clear:**
```
Admin Panel → Displays → "Clear Cache" button
```

**3. Hard Refresh:**
```
On display device: Ctrl+Shift+R
```

---

### "Cache keeps filling up" / Storage quota warnings

**Symptoms:**
- Console warnings about storage quota
- Cache evictions happening
- Performance degradation

**Solutions:**

**1. Check Cache Size:**
```javascript
// DevTools console on display
const stats = await imageCacheService.getCacheStats();
console.log('Cache size:', stats.totalSize / (1024*1024), 'MB');
console.log('Quota:', stats.quota.quota / (1024*1024*1024), 'GB');
```

**2. Clear Old Playlists:**
```
Admin Panel → Displays → "Clear Cache"
// Removes all cached images
// Fresh download on next load
```

**3. Reduce Playlist Size:**
- Smaller playlists = less cache storage
- Consider splitting large playlists into multiple smaller ones
- Use scheduler to rotate between smaller playlists

**4. Check Storage Quota:**
- Browser storage quota varies by OS
- Raspberry Pi: 10-12GB typically available
- Linux desktop: 50%+ of free disk space

---

### "Ken Burns effect is choppy" / Performance issues

**Solutions:**

**1. Use Simpler Display Mode:**
```
Playlist settings → Display Mode → "Default" or "Soft Glow"
// Less CPU intensive than Ken Burns+
```

**2. Raspberry Pi Optimization:**
```bash
# Increase GPU memory
sudo nano /boot/firmware/config.txt

# Add:
gpu_mem=128
```

**3. Reduce Display Resolution:**
```bash
# Use 1080p instead of 4K on Pi 4
sudo raspi-config
# Display Options → Resolution → 1920x1080
```

**4. Check CPU Load:**
```bash
top
# Look for high CPU usage (>80% sustained)
```

**5. Close Other Applications:**
- Chromium should be only application running
- Kill unnecessary background services

---

## Image Upload Issues

### "Upload fails" / Images won't upload

**Solutions:**

**1. Check File Format:**
```
Supported: JPEG, PNG, HEIC, MPO, GIF, WebP, AVIF
Unsupported: BMP, TIFF, RAW formats (must convert first)
```

**2. Check File Size:**
```
Recommended: <20MB per image
Maximum: 100MB (configurable)
```

**3. Check Browser Console:**
```
F12 → Console tab
Look for upload errors
Common: Network errors, timeout errors
```

**4. Check Backend Logs:**
```bash
docker compose logs backend | grep -i upload
# Look for permission errors, disk space errors
```

**5. Check Disk Space:**
```bash
df -h
# Ensure adequate free space in data/uploads directory
```

**6. Check Upload Directory Permissions:**
```bash
ls -la data/uploads
# Should be writable by UID 1000
# Fix: sudo chown -R 1000:1000 data/uploads
```

---

### "Duplicate images still uploading"

**Expected Behavior:**
- System detects duplicates via MD5 hash
- Shows warning: "Image already exists"
- Does NOT upload duplicate

**If Uploading Anyway:**

**Check:**
1. Are files identical? (Same exact file)
2. Or just similar photos? (Different files, similar content)

**Note:**
- Duplicate detection is FILE-based (MD5 hash)
- Similar photos (different files) will upload
- Perceptual hashing (visual similarity) is planned feature

---

## Performance Issues

### "Slideshow transitions are slow"

**Solutions:**

**1. Check Image Sizes:**
```
Large images (>10MB) take longer to load
Variant generation helps but initial load still slow
```

**2. Verify Cache is Working:**
```javascript
// Console should show:
[DisplayView] 💾 Loaded image 665 from cache
// NOT: "downloading..." or network requests
```

**3. Check Network Speed:**
```bash
# Test download speed
curl -o /dev/null http://YOUR_SERVER_IP:3003/api/images/1/smart
# Should complete quickly (<1 second for cached images)
```

**4. Reduce Concurrency:**
- If many displays, reduce parallel downloads
- Edit PreloadManager config (advanced)

---

### "High CPU usage on Raspberry Pi"

**Solutions:**

**1. Use Lighter Display Mode:**
```
Ken Burns+ → Default mode
// Reduces animation complexity
```

**2. Lower Resolution:**
```
4K (2160p) → 1080p
// Significant performance improvement
```

**3. Optimize Browser:**
```bash
# Chromium flags in autostart script:
--disable-gpu-compositing
--disable-software-rasterizer
--enable-features=VaapiVideoDecoder
```

**4. Close DevTools:**
- F12 → Close DevTools
- DevTools add significant overhead

---

## Network & Connectivity

### "WebSocket not connecting"

**Symptoms:**
- No real-time updates
- Playlist changes don't reflect on display
- Manual refresh required

**Solutions:**

**1. Check Container Status:**
```bash
docker compose ps
# Backend should be "Up"
```

**2. Check WebSocket Endpoint:**
```
Should be: ws://YOUR_SERVER_IP:3003/api/ws/device
// NOT: ws://localhost:3003 (if display is remote)
```

**3. Check Firewall:**
```bash
# Port 3003 must be open for WebSocket
sudo ufw status
```

**4. Check Reverse Proxy Config:**
```nginx
# Nginx must support WebSocket upgrade
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

**5. Browser Console:**
```
F12 → Console
Look for: "WebSocket connected successfully"
Or errors: "WebSocket failed to connect"
```

---

### "Cannot access from other devices on network"

**Solutions:**

**1. Check SERVER_BASE_URL:**
```bash
# Edit .env
SERVER_BASE_URL=http://192.168.1.100:8001  # Not localhost!
DISPLAY_NETWORK_INTERFACE=192.168.1.100
```

**2. Restart Containers:**
```bash
docker compose down
docker compose up -d
```

**3. Check Firewall:**
```bash
# Allow ports 3003 and 8001
sudo ufw allow 3003/tcp
sudo ufw allow 8001/tcp
```

**4. Verify Server IP:**
```bash
hostname -I
# Use this IP in .env and browser URLs
```

**5. Test from other device:**
```bash
# From another computer on network
curl http://YOUR_SERVER_IP:3003
# Should return HTML
```

---

## Scheduler Issues

### "Schedule not triggering"

**Solutions:**

**1. Check Schedule is Enabled:**
```
Scheduler page → Toggle should be green/on
```

**2. Verify Time and Days:**
```
Double-check start time and days of week
Common mistake: AM/PM confusion (use 24-hour format)
```

**3. Check Server Timezone:**
```bash
docker compose exec backend date
# Should show correct timezone
```

**4. Check Celery Worker:**
```bash
docker compose logs celery | grep -i schedule
# Should show schedule evaluation logs
```

**5. Check for Conflicts:**
```
Higher priority schedule may be overriding
Check priorities of overlapping schedules
```

**6. Wait for Next Evaluation:**
```
Schedules evaluated every minute
Wait 60 seconds and check again
```

---

### "Catch-up actions executing late"

**Expected Behavior:**
- If server down at scheduled time, action executes on restart
- Only if within catch-up window (default: 10 minutes)
- After window expires, action is skipped

**If Undesired:**
```
Edit schedule → Set catch-up window to 0 minutes
// Disables catch-up, strict time-based execution only
```

---

## Frequently Asked Questions

### Installation & Setup

**Q: Can I run Glowworm on Windows?**

A: Yes! Use Docker Desktop for Windows. The server runs in Docker containers (Linux), but you can run it on any OS that supports Docker.

---

**Q: Do I need a Raspberry Pi?**

A: No! The **server** can run on any Docker-capable machine (NAS, old PC, cloud VM). The **display device** can be any browser (Pi, tablet, old laptop, etc.). Raspberry Pi is just the most common choice for dedicated displays.

---

**Q: How much storage do I need?**

A: Varies greatly:
- **Minimum:** 5GB (system + small photo library)
- **Typical:** 50-100GB (10,000-20,000 photos)
- **Large:** 500GB+ (50,000+ photos with all variants)

**Storage breakdown:**
- Database: ~100MB + 10KB per image metadata
- Original images: Variable (typically 2-5MB each)
- Thumbnails: ~50KB per image
- Variants: 500KB-2MB per image per resolution

---

**Q: Can I access Glowworm from outside my home network?**

A: Yes! Options:
1. **VPN** (most secure) - WireGuard, OpenVPN
2. **Reverse proxy** - Nginx + Let's Encrypt SSL
3. **Port forwarding** (not recommended - security risk)

See: [Network & Remote Access](Network-and-Remote-Access)

---

### Features & Capabilities

**Q: How many images can I upload?**

A: **Unlimited!** Tested with 100,000+ images. Performance may degrade with extremely large libraries (>50,000 images) depending on server hardware.

---

**Q: How many displays can I manage?**

A: **Unlimited!** Tested with 20+ simultaneous displays. Network bandwidth becomes the limiting factor with many displays.

---

**Q: Does it work offline?**

A: **Partially:**
- **Display devices:** YES! After first cache load (381MB typical), displays work completely offline
- **Admin panel:** NO - Requires backend connection to manage images/playlists
- **Image upload:** NO - Requires backend connection

---

**Q: Can I use non-Raspberry Pi devices as displays?**

A: **Yes!** Any device with a modern browser works:
- ✅ Old laptops
- ✅ Tablets (Android, iPad)
- ✅ Smart TVs with browsers
- ✅ Mini PCs
- ✅ Even smartphones (small but functional)

Raspberry Pi is just popular because it's cheap, low-power, and purpose-built.

---

**Q: What image formats are supported?**

A: **Supported:**
- ✅ JPEG (.jpg, .jpeg) - Best compatibility
- ✅ PNG (.png) - Transparency supported
- ✅ HEIC (.heic) - iPhone photos, auto-converted
- ✅ MPO (.mpo) - 3D photos, auto-converted
- ✅ GIF (.gif) - Animated (shows first frame)
- ✅ WebP (.webp) - Modern format
- ✅ AVIF (.avif) - Next-gen format

**Not Supported:**
- ❌ RAW formats (CR2, NEF, ARW) - Convert to JPEG first
- ❌ BMP - Convert to PNG/JPEG
- ❌ TIFF - Convert to JPEG/PNG
- ❌ PDF, SVG - Not image formats

---

**Q: Can I schedule different playlists for different times?**

A: **Yes!** That's exactly what the scheduler does.

**Example:**
- Monday-Friday 8 AM - 6 PM: "Work Photos"
- Monday-Friday 6 PM - 11 PM: "Family Photos"
- Saturday-Sunday: "Weekend Adventures"
- December 25: "Christmas Memories" (override)

See: [Scheduler Guide](Scheduler)

---

**Q: How do I reset my admin password?**

A: **Docker Method:**

```bash
# Access backend container
docker compose exec backend bash

# Run password reset
python scripts/reset_admin_password.py

# Follow prompts to enter new password
```

**Native Method:**
```bash
cd backend
source venv/bin/activate
python scripts/reset_admin_password.py
```

---

**Q: Can multiple people use the admin panel simultaneously?**

A: **Yes!** Multiple admin users can be logged in at the same time. Create additional admin accounts via System → Users.

---

### Performance

**Q: How many images can a Raspberry Pi display smoothly?**

A: **Unlimited** (after caching). The cache system stores images in IndexedDB locally on the Pi. After the first load:
- **Load time:** 0ms (instant from cache)
- **Network:** Zero traffic (offline capable)
- **Playlist size:** No impact on performance

**First load only:**
- 88 images = ~17 seconds to cache (one-time)
- Then instant forever (until cache cleared)

---

**Q: Why is my first playlist load slow?**

A: **Expected behavior!** The first time a display loads a playlist:
1. Downloads manifest (1 second)
2. Downloads all images (10-30 seconds for 88 images)
3. Stores in IndexedDB cache

**After that:** Instant loads (0ms) forever!

**Speed it up:**
- Use faster network connection for initial load
- Smaller playlists cache faster
- Once cached, network speed irrelevant

---

**Q: Can I display 4K images on a 1080p display?**

A: **Yes, but optimized variants are better!**

**How it works:**
- System auto-generates resolution-specific variants
- 1080p display gets 1080p image (smaller file, faster load)
- 4K display gets 4K image (full quality)
- Bandwidth savings: ~70% (4K vs 1080p)

**Generate variants:**
```
System → Displays → "Generate Variants" button
```

---

### HDMI CEC & Daemon

**Q: What TVs support HDMI CEC?**

A: **Most modern TVs** (2015+) support CEC, but implementation varies:
- ✅ **Excellent:** LG, Samsung, Sony
- ✅ **Good:** Vizio, TCL, Hisense
- ⚠️ **Variable:** Budget brands, older TVs
- ❌ **No Support:** Very old TVs (<2010), some PC monitors

**Test:** Try manual CEC commands to verify

---

**Q: Do I need the daemon?**

A: **No!** The daemon is **completely optional**. Glowworm works perfectly without it.

**Daemon adds:**
- Remote display power control (on/off)
- HDMI input switching
- Scheduled power actions

**Without daemon:**
- Manual display power control
- Displays stay on 24/7 or manual off
- All other features work normally

---

**Q: Can I control display power without the daemon?**

A: **Limited options:**
1. **Smart plug** with timer (power cycling)
2. **TV's built-in timer** (if available)
3. **Manual** on/off

**Daemon is best** for intelligent control.

---

### Data & Privacy

**Q: Where are my images stored?**

A: **Docker:**
- `data/uploads/` directory on your server
- NOT stored in the cloud
- Completely private and local

**Native:**
- `backend/uploads/` directory (configurable)

---

**Q: Are images uploaded to the cloud?**

A: **No!** Everything is stored locally on your server. No external services, no cloud uploads, complete privacy.

---

**Q: Can I delete images?**

A: **Yes!** 
```
Images page → Select images → Delete button
```

**Warning:** Deletion is permanent! Images removed from:
- Database
- Disk storage
- All playlists
- Display caches (on next refresh)

**No recovery** unless you have backups!

---

**Q: How do I backup my images?**

A: See: [Backup & Restore Guide](Backup-and-Restore)

**Quick backup:**
```bash
# Backup images
cp -r data/uploads ~/glowworm-backup-$(date +%Y%m%d)

# Backup database
docker compose exec mysql mysqldump -u root -p glowworm > backup.sql
```

---

## Diagnostic Tools

### Container Health Check

```bash
# Check if containers are running
docker compose ps

# Check container resource usage
docker stats --no-stream

# Check container logs
docker compose logs <service-name>
# Services: backend, frontend, mysql, celery
```

---

### Backend Health Endpoint

```bash
curl http://YOUR_SERVER_IP:8001/api/health
```

**Healthy response:**
```json
{
  "status": "healthy",
  "database": "connected",
  "version": "1.0.0"
}
```

---

### Browser Console Debugging

**Open DevTools:** Press `F12`

**Tabs to check:**
- **Console:** JavaScript errors, log messages
- **Network:** Failed requests, slow downloads
- **Application:**
  - Storage → IndexedDB → Check cache
  - Service Workers → Verify registration
  - Cookies → Check device token

**Common Console Messages:**

```javascript
// ✅ Good
"[ImageCache] Database opened successfully"
"[DisplayView] ✅ Cache preload complete: 88/88"
"WebSocket connected successfully"

// ❌ Problems
"Failed to fetch manifest"
"MIME type mismatch"
"WebSocket failed to connect"
```

---

### Database Debugging

```bash
# Access MySQL console
docker compose exec mysql mysql -u root -p glowworm

# Check tables
SHOW TABLES;

# Check image count
SELECT COUNT(*) FROM images;

# Check playlist count
SELECT COUNT(*) FROM playlists;

# Exit
exit;
```

---

### Logs Collection (For Bug Reports)

**Collect all logs:**

```bash
# Create log directory
mkdir -p ~/glowworm-logs

# Collect container logs
docker compose logs > ~/glowworm-logs/docker-compose.log
docker compose logs backend > ~/glowworm-logs/backend.log
docker compose logs frontend > ~/glowworm-logs/frontend.log
docker compose logs celery > ~/glowworm-logs/celery.log
docker compose logs mysql > ~/glowworm-logs/mysql.log

# Collect system info
docker compose ps > ~/glowworm-logs/containers.txt
docker version > ~/glowworm-logs/docker-version.txt
cat .env > ~/glowworm-logs/env.txt  # Remove passwords before sharing!

# Create archive
tar -czf glowworm-logs-$(date +%Y%m%d).tar.gz ~/glowworm-logs

# Share: glowworm-logs-YYYYMMDD.tar.gz when reporting issues
```

---

## Getting Help

### Before Asking for Help

**Try these first:**
1. ✅ Check this troubleshooting guide
2. ✅ Search [existing GitHub issues](https://github.com/nstephens/glowworm/issues)
3. ✅ Check browser console (F12) for errors
4. ✅ Check container logs (`docker compose logs`)
5. ✅ Try on different browser/device
6. ✅ Hard refresh (Ctrl+Shift+R)

---

### Reporting Bugs

**Open a GitHub Issue:** [New Issue](https://github.com/nstephens/glowworm/issues/new)

**Include:**
1. **Clear description** of the problem
2. **Steps to reproduce** the issue
3. **Expected behavior** vs. actual behavior
4. **Environment details:**
   - Docker version (`docker --version`)
   - OS/Platform (Ubuntu 22.04, macOS, etc.)
   - Raspberry Pi model (if display device)
   - Browser version (if display issue)
5. **Logs:** Relevant container logs
6. **Screenshots:** If UI issue

**Good bug report example:**

```markdown
### Description
Images not loading on display device after cache preload

### Steps to Reproduce
1. Register new display device
2. Assign playlist with 88 images
3. Wait for cache preload to complete (17s)
4. Images show blank/broken icons

### Expected Behavior
Images should load from IndexedDB cache instantly

### Environment
- Docker: 24.0.6
- OS: Ubuntu 22.04
- Display: Raspberry Pi 4 (4GB)
- Browser: Chromium 120

### Logs
[Attach console logs showing cache errors]

### Screenshots
[Screenshot of broken images on display]
```

---

### Community Resources

**GitHub Repository:**
- [Source Code](https://github.com/nstephens/glowworm)
- [Issues Tracker](https://github.com/nstephens/glowworm/issues)
- [Discussions](https://github.com/nstephens/glowworm/discussions)

**Documentation:**
- [Installation Guide](Installation)
- [User Guide](User-Guide)
- [Features Overview](Features-Overview)

---

## Glossary of Error Messages

**"Database connection failed"**
- MySQL container not running or credentials wrong
- Fix: Check `docker compose ps` and `.env` settings

**"Failed to fetch manifest"**
- Backend API not responding or endpoint error
- Fix: Check backend logs, verify backend is running

**"MIME type mismatch"**
- Downloaded wrong content (HTML error page instead of image)
- Fix: Check image URL, verify backend serving images correctly

**"QuotaExceededError"**
- IndexedDB storage quota reached
- Fix: Clear cache, reduce playlist size, check browser storage settings

**"WebSocket connection failed"**
- Cannot establish real-time connection
- Fix: Check network, firewall, reverse proxy WebSocket support

**"Invalid device token"**
- Device authentication failed
- Fix: Clear cookies, re-register device

---

## Still Stuck?

If you've tried everything and still having issues:

1. **Collect logs** (see Logs Collection above)
2. **Open GitHub issue** with detailed information
3. **Be patient** - community support is best-effort
4. **Consider Docker reinstall** if all else fails

**Most issues are:**
- Network configuration (90%)
- Permission issues (5%)
- Cache corruption (3%)
- Actual bugs (2%)

**Good luck! 🍀**

