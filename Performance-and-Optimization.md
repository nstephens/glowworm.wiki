# Performance & Optimization

Tune Glowworm for optimal performance on your hardware.

---

## Table of Contents

1. [Raspberry Pi Optimization](#raspberry-pi-optimization)
2. [Image Optimization](#image-optimization)
3. [Database Optimization](#database-optimization)
4. [Network Optimization](#network-optimization)
5. [Frontend Performance](#frontend-performance)
6. [Monitoring Performance](#monitoring-performance)

---

## Raspberry Pi Optimization

### GPU Memory Allocation

**Increase GPU memory for better graphics performance:**

```bash
sudo nano /boot/firmware/config.txt
```

**Add/modify:**
```bash
[all]
# GPU memory (MB)
gpu_mem=128  # Pi 4
# Or
gpu_mem=256  # Pi 5 (has more total RAM)
```

**Reboot:**
```bash
sudo reboot
```

**Verify:**
```bash
vcgencmd get_mem gpu
# Should show: gpu=128M or gpu=256M
```

---

### Overclocking (Advanced)

**Pi 5 overclock:**

```bash
sudo nano /boot/firmware/config.txt
```

**Add:**
```bash
[pi5]
arm_freq=2600      # CPU (default: 2400)
gpu_freq=900       # GPU (default: 800)
over_voltage=4     # Voltage increase (0-8 safe range)

# Cooling required!
```

**Pi 4 overclock:**
```bash
[pi4]
arm_freq=2000      # CPU (default: 1500)
gpu_freq=600       # GPU (default: 500)
over_voltage=6
```

**Monitor temperature:**
```bash
watch -n 1 vcgencmd measure_temp
# Should stay < 75°C under load
# If higher: Add heatsink/fan or reduce overclock
```

**Note:** Overclocking voids warranty and may reduce lifespan. Use at your own risk!

---

### Display Resolution

**Use 1080p instead of 4K on Pi 4:**

**Performance difference:**
- 4K (3840×2160): 8.3 million pixels
- 1080p (1920×1080): 2.1 million pixels
- **4× less pixels = much better performance!**

**Configure:**

**Method 1: raspi-config**
```bash
sudo raspi-config
# Display Options → Resolution → 1920x1080
```

**Method 2: config.txt**
```bash
sudo nano /boot/firmware/config.txt
```

**Add:**
```bash
hdmi_group=1
hdmi_mode=16  # 1080p 60Hz
```

**Reboot:**
```bash
sudo reboot
```

---

### Browser Optimization

**Chromium flags for better performance:**

```bash
nano ~/.config/openbox/autostart
```

**Optimized flags:**
```bash
chromium-browser \
  --kiosk \
  --noerrdialogs \
  --disable-infobars \
  --no-first-run \
  \
  --disable-gpu-compositing \  # Software rendering (sometimes faster on Pi)
  --enable-features=VaapiVideoDecoder \  # Hardware video decode
  --disable-smooth-scrolling \  # Reduce animation overhead
  --disable-software-rasterizer \  # Force GPU usage
  --enable-accelerated-2d-canvas \  # GPU-accelerated canvas
  --num-raster-threads=2 \  # Parallel rendering
  \
  "http://YOUR_SERVER:3003/display"
```

**Test different flags** - some may help, some may hurt depending on your specific Pi model and display.

---

### Disable Unused Services

**Free up RAM and CPU:**

```bash
# Disable Bluetooth (if not needed)
sudo systemctl disable bluetooth

# Disable WiFi (if using Ethernet)
sudo systemctl disable wpa_supplicant

# Disable ModemManager
sudo systemctl disable ModemManager

# Disable printing
sudo systemctl disable cups

# List all services
systemctl list-unit-files --type=service --state=enabled
```

---

### Memory Optimization

**Reduce memory usage:**

```bash
# Disable unnecessary features
sudo systemctl disable triggerhappy  # GPIO
sudo systemctl disable hciuart  # Bluetooth UART
```

**Monitor memory:**
```bash
free -h
# Want: "available" > 500MB for smooth operation
```

**If low on memory:**
- Use Pi OS Lite (no desktop environment on server)
- Close DevTools on display (F12 uses RAM)
- Reduce browser cache
- Use simpler display mode (Default vs Ken Burns+)

---

## Image Optimization

### Pre-Upload Optimization

**Resize large images before upload:**

```bash
# Using ImageMagick
mogrify -resize 4000x4000\> -quality 90 *.jpg

# Using Python (Pillow)
from PIL import Image

img = Image.open('large-photo.jpg')
img.thumbnail((4000, 4000))
img.save('optimized-photo.jpg', quality=90, optimize=True)
```

**Recommendations:**
- **For 1080p displays:** 2000-3000px max dimension
- **For 4K displays:** 4000-5000px max dimension
- **Quality:** 85-90% JPEG compression
- **Format:** JPEG for photos (smaller than PNG)

**Benefits:**
- Faster uploads
- Less server storage
- Faster variant generation
- Better display performance

---

### Variant Generation

**Generate resolution-specific versions:**

**When to generate:**
- After uploading large batch of images
- When adding new display with different resolution
- After creating new playlist

**How:**
```
Admin Panel → System → Displays → "Generate Variants" button
```

**Benefits:**
- 70% bandwidth savings (1080p vs 4K)
- Faster loading on displays
- Better quality (resolution-matched)

**Storage cost:**
```
100 images × 4MB original = 400MB
+ 1080p variant: ~100MB
+ 2K variant: ~150MB
Total: ~650MB (1.6× original)

Worth it for performance gain!
```

---

### Thumbnail Quality

**Adjust if thumbnails too large:**

Backend code (requires rebuild):

```python
# backend/services/image_processor.py

THUMBNAIL_SIZE = (300, 300)  # Smaller (default: 400x400)
THUMBNAIL_QUALITY = 75        # Lower quality (default: 85)
```

**Re-generate existing thumbnails:**
```bash
docker compose exec backend python scripts/regenerate_thumbnails.py
```

---

## Database Optimization

### Indexing

**Glowworm auto-creates indexes, but verify:**

```bash
docker compose exec mysql mysql -u root -p glowworm
```

**Check indexes:**
```sql
SHOW INDEX FROM images;
SHOW INDEX FROM playlists;
SHOW INDEX FROM display_devices;
```

**Should have indexes on:**
- `images.id` (primary key)
- `images.playlist_id` (foreign key)
- `images.filename` (lookups)
- `playlists.id`, `playlists.slug`
- `display_devices.device_token`

**If missing, create:**
```sql
CREATE INDEX idx_images_playlist ON images(playlist_id);
CREATE INDEX idx_images_filename ON images(filename);
```

---

### Query Optimization

**For large image libraries (50,000+):**

**Add composite indexes:**
```sql
-- Frequently queried together
CREATE INDEX idx_images_playlist_status ON images(playlist_id, processing_status);
CREATE INDEX idx_images_album_date ON images(album_id, uploaded_at);
```

**Analyze slow queries:**
```bash
# Enable slow query log
docker compose exec mysql mysql -u root -p

SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 2;  # Queries > 2 seconds

# Location: /var/lib/mysql/slow-query.log
```

---

### Database Cleanup

**Remove old logs:**

```sql
-- User activity logs (if enabled)
DELETE FROM user_logs WHERE timestamp < DATE_SUB(NOW(), INTERVAL 90 DAY);

-- Device command history (completed commands)
DELETE FROM device_commands WHERE status='completed' AND created_at < DATE_SUB(NOW(), INTERVAL 30 DAY);
```

**Optimize tables:**
```sql
OPTIMIZE TABLE images;
OPTIMIZE TABLE playlists;
OPTIMIZE TABLE display_devices;
```

---

### Connection Pool Tuning

**For high-traffic deployments:**

Backend configuration (requires code change):

```python
# backend/models/database.py

engine = create_engine(
    DATABASE_URL,
    pool_size=20,        # Connections in pool (default: 5)
    max_overflow=10,     # Extra connections if busy
    pool_timeout=30,     # Wait time for connection
    pool_recycle=3600,   # Recycle hourly (prevent stale)
    pool_pre_ping=True   # Verify connection before use
)
```

---

## Network Optimization

### Cache Configuration

**Service Worker cache:**

`frontend/public/service-worker.js`:

```javascript
// Cache configuration
const CACHE_NAME = 'glowworm-v1';
const MAX_CACHE_SIZE = 100 * 1024 * 1024;  // 100MB

// Cache duration
const CACHE_DURATION = 24 * 60 * 60 * 1000;  // 24 hours
```

**Browser cache headers:**

Nginx configuration:
```nginx
location /uploads/ {
  expires 7d;
  add_header Cache-Control "public, immutable";
}
```

---

### Bandwidth Optimization

**For slow connections or metered bandwidth:**

**1. Use variants:**
- Generate resolution-specific versions
- 70% less bandwidth for 1080p vs 4K

**2. Reduce upload concurrency:**
```javascript
// Upload one image at a time instead of parallel
// Saves bandwidth, slower overall
```

**3. Schedule updates during off-hours:**
- Upload images at night (when bandwidth unused)
- Generate variants during low-traffic periods

**4. Compress images before upload:**
```bash
# Batch compress
for img in *.jpg; do
  convert "$img" -quality 85 -strip "compressed/$img"
done
```

---

### WebSocket Optimization

**Reduce heartbeat frequency (if bandwidth limited):**

Backend code:
```python
# Increase heartbeat interval (default: 30s)
HEARTBEAT_INTERVAL = 60  # 60 seconds
```

**Disable WebSocket entirely (if not needed):**
- Manual refresh required for updates
- Saves persistent connection bandwidth
- Not recommended (loses real-time features)

---

## Frontend Performance

### Code Splitting

**Vite automatically splits code, but verify:**

```bash
cd frontend
npm run build

# Check dist/ output
ls -lh dist/assets/
# Should show multiple chunk files (code splitting working)
```

---

### Image Loading

**Lazy loading (already implemented):**
- Images load on-demand (not all at once)
- Reduces initial page load
- Improves perceived performance

**Preloading critical images:**
- First 10 images in playlist pre-loaded
- Ensures smooth slideshow start
- Background loading continues

---

### React Performance

**Production build:**
```bash
# Always use production build
npm run build

# NOT development build (slower, larger)
npm run dev
```

**Verify production mode:**
```bash
# In browser console
console.log(process.env.NODE_ENV)
# Should output: "production"
```

---

## Monitoring Performance

### Server Monitoring

**CPU usage:**
```bash
# Real-time
top

# Or htop (better UI)
sudo apt install htop
htop

# Or docker stats
docker stats --no-stream
```

**Memory usage:**
```bash
free -h
# Check "available" column
```

**Disk usage:**
```bash
df -h
# Check /home partition (where data/ lives)

# Detailed disk usage
du -sh data/*
```

**Disk I/O:**
```bash
iostat -x 1
# Watch for high %util (> 80% = bottleneck)
```

---

### Application Monitoring

**Backend response times:**

```bash
# Log response times
docker compose logs backend | grep "GET\|POST" | grep "ms"
```

**Database query times:**
```sql
-- Enable profiling
SET profiling = 1;

-- Run query
SELECT * FROM images WHERE playlist_id = 1;

-- Show profile
SHOW PROFILES;
SHOW PROFILE FOR QUERY 1;
```

**Celery task monitoring:**
```bash
docker compose logs celery | grep "Task.*succeeded"
# Check execution times
```

---

### Display Device Monitoring

**Browser console on display:**

**Memory usage:**
```javascript
// Check if memory growing (memory leak)
console.log(performance.memory);
```

**Cache performance:**
```javascript
const stats = await imageCacheService.getCacheStats();
console.log('Cache size:', stats.totalSize / (1024*1024), 'MB');
console.log('Cache quota:', stats.quota.percentUsed, '%');
```

**Frame rate:**
```javascript
// Check if animations smooth
let lastTime = performance.now();
let frameCount = 0;

function checkFPS() {
  const now = performance.now();
  frameCount++;
  
  if (now - lastTime > 1000) {
    console.log('FPS:', frameCount);
    frameCount = 0;
    lastTime = now;
  }
  
  requestAnimationFrame(checkFPS);
}

checkFPS();
// Should be: ~60 FPS for smooth animations
```

---

### Performance Metrics

**Target metrics:**

| Metric | Target | Excellent | Poor |
|--------|--------|-----------|------|
| Admin panel load | <2s | <1s | >5s |
| Image upload (each) | <5s | <2s | >15s |
| Playlist load (admin) | <3s | <1s | >10s |
| Display slideshow start | <5s | <2s | >15s |
| Cache preload (88 img) | <30s | <20s | >60s |
| Image transition | Smooth | Buttery | Choppy |
| WebSocket latency | <200ms | <50ms | >1s |

---

## Optimization Techniques

### For Slow Admin Panel

**Symptoms:**
- Pages load slowly (>5 seconds)
- Clicking buttons has delay
- Gallery scroll is laggy

**Solutions:**

**1. Check server CPU:**
```bash
docker stats --no-stream
# If backend CPU > 80%: Need more powerful server
```

**2. Check network speed:**
```bash
# Test download speed
curl -o /dev/null http://localhost:3003/api/images/1/smart
```

**3. Reduce thumbnail size:**
```python
# backend/services/image_processor.py
THUMBNAIL_SIZE = (300, 300)  # Smaller (default: 400)
```

**4. Use pagination:**
- Don't load 10,000 images at once
- Implement infinite scroll (planned feature)

**5. Enable browser caching:**
- Thumbnails cached in browser
- Faster repeated loads

---

### For Choppy Slideshow Transitions

**Symptoms:**
- Animations stuttering
- Low frame rate (<30 FPS)
- Transitions not smooth

**Solutions:**

**1. Use simpler display mode:**
```
Stacked Reveal → Ken Burns Plus → Default
Test each step until smooth
```

**2. Lower display resolution:**
```
4K (3840×2160) → 1080p (1920×1080)
Huge performance improvement
```

**3. Check CPU usage:**
```bash
# On display Pi
top
# Chromium should be < 60% CPU
# If higher: Too complex for device
```

**4. Close DevTools:**
- F12 → Close DevTools
- DevTools add 20-30% overhead!

**5. Increase GPU memory:**
```bash
sudo nano /boot/firmware/config.txt
gpu_mem=256  # More GPU memory
sudo reboot
```

**6. Reduce image size:**
- Use variants instead of originals
- 1080p variant vs 4K original
- Less data to process

---

### For Slow Image Uploads

**Symptoms:**
- Uploads take >30 seconds per image
- Progress bar stuck
- Timeouts

**Solutions:**

**1. Check network speed:**
```bash
# Upload speed test
curl -X POST http://localhost:3003/api/images \
  -F "file=@test-image.jpg" \
  --trace-time

# Look for slow sections
```

**2. Optimize images before upload:**
```bash
# Resize large images (>20MB)
convert large-image.jpg -resize 4000x4000\> optimized.jpg
```

**3. Check server disk I/O:**
```bash
iostat -x 1
# Look for high %util on uploads drive
```

**4. Use SSD instead of HDD:**
- 10× faster writes
- Major improvement for uploads

**5. Check backend processing:**
```bash
docker stats --no-stream
# If backend CPU high: Processing is bottleneck
# Solution: Reduce processing (disable thumbnail/variant gen during upload)
```

---

### For Slow Cache Preload

**Symptoms:**
- First playlist load takes >2 minutes
- Cache preload progress slow
- Frequent retry messages

**Solutions:**

**1. Check network speed:**
```bash
# From display device to server
ping SERVER_IP
# Latency should be <10ms on LAN

# Download test
curl -o /dev/null http://SERVER:3003/api/images/1/smart
```

**2. Reduce preload concurrency:**
```typescript
// frontend/src/services/PreloadManager.ts
maxConcurrentDownloads: 2  // Instead of 3
```

**3. Increase rate limit:**
```typescript
maxDownloadRate: 10  // Instead of 5 (if network can handle)
```

**4. Generate smaller variants:**
- Use 1080p variant instead of 4K
- Smaller files = faster download

**5. Check server load:**
```bash
docker stats --no-stream
# If backend CPU high: Too many concurrent requests
```

---

## Database Optimization

### Regular Maintenance

**Monthly tasks:**

```bash
# Access database
docker compose exec mysql mysql -u root -p glowworm

# Optimize tables
OPTIMIZE TABLE images;
OPTIMIZE TABLE playlists;
OPTIMIZE TABLE display_devices;
OPTIMIZE TABLE scheduled_playlists;

# Analyze tables (update statistics)
ANALYZE TABLE images;

# Check for corruption
CHECK TABLE images;
```

---

### Cleanup Old Data

```sql
-- Delete old device commands (keep 30 days)
DELETE FROM device_commands 
WHERE status = 'completed' 
AND created_at < DATE_SUB(NOW(), INTERVAL 30 DAY);

-- Delete old user logs (if enabled)
DELETE FROM user_logs 
WHERE timestamp < DATE_SUB(NOW(), INTERVAL 90 DAY);

-- Vacuum (reclaim space)
OPTIMIZE TABLE device_commands;
OPTIMIZE TABLE user_logs;
```

---

### Large Library Optimization

**For 100,000+ images:**

**Partition tables by date:**
```sql
-- Example partitioning (advanced)
ALTER TABLE images
PARTITION BY RANGE (YEAR(uploaded_at)) (
  PARTITION p2023 VALUES LESS THAN (2024),
  PARTITION p2024 VALUES LESS THAN (2025),
  PARTITION p2025 VALUES LESS THAN (2026)
);
```

**Add more indexes:**
```sql
-- Frequently queried combinations
CREATE INDEX idx_images_date_album ON images(uploaded_at, album_id);
CREATE INDEX idx_images_processing ON images(processing_status, uploaded_at);
```

**Increase MySQL memory:**
```yaml
# docker-compose.yml
services:
  mysql:
    command: >
      --innodb_buffer_pool_size=2G
      --max_connections=200
      --query_cache_size=64M
```

---

## Caching Strategies

### Multi-Level Caching

**Glowworm uses 3 cache levels:**

```
Level 1: Browser Memory
         ↓ (not in memory)
Level 2: IndexedDB (10-12GB)
         ↓ (cache miss)
Level 3: Service Worker Cache API (browser cache)
         ↓ (cache miss)
Level 4: Network Fetch (origin server)
```

**All automatic!** Fastest possible delivery.

---

### Cache Preloading

**Optimize preload strategy:**

**Current default:**
- 3 concurrent downloads
- 5 images/second rate limit
- 3 retry attempts with exponential backoff

**For fast LAN (Gigabit):**
```typescript
// Increase concurrency
maxConcurrentDownloads: 5
maxDownloadRate: 10
```

**For slow WiFi:**
```typescript
// Reduce concurrency
maxConcurrentDownloads: 2
maxDownloadRate: 3
```

**For metered/cellular:**
```typescript
// Very conservative
maxConcurrentDownloads: 1
maxDownloadRate: 2
```

---

## Performance Troubleshooting

### Identifying Bottlenecks

**Step 1: Where is the slowness?**

- **Admin panel slow?** → Server bottleneck
- **Uploads slow?** → Network or disk I/O
- **Slideshow choppy?** → Display device bottleneck
- **Cache slow?** → Network or server load

**Step 2: Measure:**

**Server:**
```bash
docker stats --no-stream
# Check CPU, memory, network
```

**Network:**
```bash
iperf3 -s  # On server
iperf3 -c SERVER_IP  # On display
# Measure actual network speed
```

**Disk:**
```bash
dd if=/dev/zero of=test.img bs=1M count=1000
# Measure write speed
```

**Display device:**
```bash
# On Pi
top
# Check Chromium CPU usage
```

**Step 3: Optimize:**

- **High server CPU** → More cores, faster CPU, or optimize code
- **High memory** → More RAM or reduce cache sizes
- **Slow disk** → Use SSD, or faster disk
- **Slow network** → Use Ethernet instead of WiFi, upgrade router
- **High display CPU** → Use simpler mode, lower resolution

---

### Common Performance Fixes

**Problem: Everything is slow**

**Check disk space:**
```bash
df -h
# If > 90% full: Clear space immediately!
```

**Solution:**
```bash
# Clear Docker build cache
docker system prune -a

# Clear old logs
docker compose logs --tail=0

# Clear old backups
find ~/backups -mtime +60 -delete
```

---

**Problem: Slow after running for weeks**

**Restart containers:**
```bash
docker compose restart

# Or full restart
docker compose down
docker compose up -d
```

**Reason:** Memory leaks, connection pool exhaustion, log buildup

**Prevention:** Weekly restarts via cron

---

**Problem: Database queries slow**

**Optimize and vacuum:**
```sql
OPTIMIZE TABLE images;
ANALYZE TABLE images;
```

**Rebuild indexes:**
```sql
ALTER TABLE images DROP INDEX idx_playlist_id;
ALTER TABLE images ADD INDEX idx_playlist_id (playlist_id);
```

---

## Hardware Upgrades

### What to Upgrade First

**If server is slow:**

**Priority:**
1. **SSD** (vs HDD) - 10× faster, biggest impact
2. **RAM** (if using <4GB) - Reduces swapping
3. **CPU** (if single-core) - Multi-core helps parallelism
4. **Network** (if WiFi) - Ethernet more stable

**ROI (Return on Investment):**
- SSD: ⭐⭐⭐⭐⭐ (Huge improvement)
- RAM: ⭐⭐⭐⭐ (Big improvement if low)
- CPU: ⭐⭐⭐ (Moderate improvement)
- Network: ⭐⭐ (Only if WiFi is bottleneck)

---

**If display is choppy:**

**Priority:**
1. **GPU** (better Pi model) - Pi 5 vs Pi 4
2. **Resolution** (lower it) - 1080p vs 4K (free!)
3. **Display mode** (simpler) - Default vs Ken Burns (free!)
4. **Overclock** (if comfortable) - 10-20% boost

---

## Performance Monitoring Tools

### Built-In Tools

**Docker stats:**
```bash
# Real-time container resource usage
docker stats
```

**System monitoring:**
```bash
# CPU, memory, disk
htop

# Network
iftop

# Disk I/O
iotop
```

---

### External Monitoring

**Prometheus + Grafana:**

**Glowworm metrics (future feature):**
- Request count
- Response times
- Cache hit rate
- Error rate
- Active displays

**Currently:** Manual log analysis

---

## Performance Tuning Quick Wins

**Easy optimizations with big impact:**

1. ✅ **Generate variants** (70% bandwidth savings)
2. ✅ **Use 1080p resolution** on Pi 4 (4× performance)
3. ✅ **Increase GPU memory** to 128MB+ (smoother animations)
4. ✅ **Close DevTools** on displays (20-30% CPU savings)
5. ✅ **Use Ethernet** instead of WiFi (stable, fast)
6. ✅ **Use SSD** instead of HDD/SD card (10× faster)
7. ✅ **Enable cache** (already on by default - verify working)
8. ✅ **Simplify display mode** if choppy (Default mode)
9. ✅ **Disable unused services** on Pi (Bluetooth, etc.)
10. ✅ **Regular restarts** (weekly, clear cruft)

**Most impactful:** #1, #2, #5, #6

---

## Summary

Optimize Glowworm for:

**⚡ Speed:**
- Fast page loads (<2s)
- Quick image uploads (<5s each)
- Instant slideshow transitions
- Smooth animations (60 FPS)

**💾 Efficiency:**
- Bandwidth optimization (variants, cache)
- Storage optimization (compression, cleanup)
- CPU optimization (simpler modes, lower resolution)
- Network optimization (Ethernet, caching)

**🎯 Key Optimization Areas:**
- Display resolution (biggest impact on Pi performance)
- Variant generation (biggest bandwidth savings)
- SSD storage (biggest I/O improvement)
- Image cache (already optimized by default!)

**💡 Start Here:**
1. Generate variants (System → Displays)
2. Use 1080p on Pi 4 (if using 4K)
3. Increase GPU memory to 128MB+
4. Verify cache working (should be automatic)
5. Close DevTools on displays

**Everything else is fine-tuning!**

---

## Related Documentation

- **[Hardware Requirements](Hardware-Requirements)** - Choosing performant hardware
- **[Configuration](Configuration)** - Performance settings
- **[Display Modes](Display-Modes-Guide)** - Mode performance comparison
- **[Image Cache](Image-Cache-System)** - Cache optimization
- **[Troubleshooting](Troubleshooting-and-FAQ)** - Performance issues

**Make it fast!** ⚡🚀
