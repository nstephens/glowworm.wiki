# Performance & Optimization

Get the best performance from your Glowworm system.

---

## Table of Contents

1. [Raspberry Pi Optimization](#raspberry-pi-optimization)
2. [Image Optimization](#image-optimization)
3. [Database Optimization](#database-optimization)
4. [Network Optimization](#network-optimization)
5. [Monitoring Performance](#monitoring-performance)
6. [Troubleshooting Performance Issues](#troubleshooting-performance-issues)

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
gpu_mem=128  # Default: 64, Recommended: 128-256
```

**Recommendations:**
- **Pi 3/4 (1-2GB RAM):** gpu_mem=128
- **Pi 4 (4GB RAM):** gpu_mem=128 or 192
- **Pi 5 (4-8GB RAM):** gpu_mem=128 or 256

**Reboot to apply:**
```bash
sudo reboot
```

---

### Overclock (Pi 5)

**Safe overclocking for better performance:**

```bash
sudo nano /boot/firmware/config.txt
```

**Add:**
```bash
[all]
# CPU overclock
arm_freq=2400      # Default: 2000 MHz

# GPU overclock
gpu_freq=800       # Default: 750 MHz

# Slight overvoltage for stability
over_voltage=2     # Range: 0-8, 2 is conservative

# Enable KMS driver
dtoverlay=vc4-kms-v3d-pi5
```

**Monitor temperatures:**
```bash
watch -n 1 vcgencmd measure_temp
# Should stay <80°C under load
```

**If too hot:**
- Add heatsinks
- Add fan
- Reduce overclock
- Improve airflow

---

### Display Resolution Optimization

**Use 1080p instead of 4K on Pi 4:**

**Raspberry Pi OS configuration:**
```bash
sudo raspi-config
```

**Navigate to:**
```
Display Options → Resolution → 1920x1080
```

**Or manually:**
```bash
sudo nano /boot/firmware/config.txt
```

**Add:**
```bash
hdmi_group=1
hdmi_mode=16  # 1080p 60Hz
```

**Performance impact:**
```
4K (3840x2160): 4× pixels of 1080p
CPU load: ~2-3× higher
Recommended: Pi 5 only

1080p (1920x1080): Sweet spot for Pi 4
CPU load: Manageable
Result: Smooth animations
```

---

### Disable Unused Services

**Free up RAM and CPU:**

```bash
# Disable Bluetooth (if not used)
sudo systemctl disable bluetooth

# Disable WiFi power management (if using WiFi)
sudo iwconfig wlan0 power off

# Disable ModemManager (if not using cellular)
sudo systemctl disable ModemManager

# Disable avahi if not using mDNS
sudo systemctl disable avahi-daemon
```

**Check services:**
```bash
systemctl list-units --type=service --state=running
```

---

### Browser Optimization

**Chromium performance flags:**

```bash
# In autostart script
chromium-browser \
  --kiosk \
  --disable-gpu-compositing \          # If GPU issues
  --enable-features=VaapiVideoDecoder \ # Hardware video decode
  --disable-software-rasterizer \       # Force hardware rendering
  --disable-dev-shm-usage \            # Reduce memory usage
  --disable-background-timer-throttling \ # Smooth animations
  "http://YOUR_SERVER_IP:3003/display"
```

**Memory optimization:**
```bash
# Limit Chromium cache
--disk-cache-size=104857600  # 100MB cache limit
```

---

## Image Optimization

### Upload Optimization

**Before uploading:**

**Resize large images:**
```bash
# Install ImageMagick
sudo apt install imagemagick

# Batch resize to 4K max
for img in *.jpg; do
  convert "$img" -resize '3840x3840>' -quality 90 "optimized-$img"
done
```

**Recommended upload sizes:**
- **4K displays:** 3840×2160 or less
- **1080p displays:** 1920×1080 or less
- **Don't upload:** 8K, 10K+ images (wasted space, slow processing)

**File size targets:**
- **Acceptable:** 2-8MB per image
- **Good:** 1-4MB per image
- **Optimal:** <2MB per image (if quality acceptable)

---

### Format Optimization

**Best formats:**

| Format | Quality | File Size | Compatibility | Recommendation |
|--------|---------|-----------|---------------|----------------|
| JPEG | Good-Excellent | Small-Medium | Universal | ✅ Best choice |
| PNG | Lossless | Large | Universal | ⚠️ Use for transparency only |
| HEIC | Excellent | Small | iPhone | ✅ Upload as-is (auto-converted) |
| WebP | Excellent | Small | Modern browsers | ✅ Good choice |
| AVIF | Excellent | Very Small | Newest browsers | ⚠️ Cutting edge |

**Recommendation:** Stick with JPEG for best compatibility and size.

---

### Variant Generation

**Generate resolution-specific variants:**

**Benefits:**
- 70% bandwidth savings (1080p vs 4K)
- Faster loading on displays
- Better image quality (resolution-matched)

**How to:**
1. Admin Panel → System → Displays
2. Click **"Generate Variants"** button
3. Select resolutions to generate:
   - Portrait 2K (1080×1920)
   - Portrait 4K (2160×3840)
   - Landscape 1080p (1920×1080)
   - Landscape 2K (2560×1440)
4. Wait for background processing (can take minutes for large libraries)
5. ✅ Variants ready!

**Automatic selection:**
- Display with 1080p screen → Gets 1080p variant
- Display with 4K screen → Gets 4K variant
- No manual selection needed!

---

### Thumbnail Usage

**Thumbnails auto-generated on upload:**
- Size: 400×400 pixels
- Quality: 85% JPEG
- Used in: Admin panel galleries

**Performance impact:**
- Gallery loads 50× faster (thumbnails vs full images)
- 50KB vs 2-5MB per image
- Smoother scrolling, instant preview

**Regenerate if needed:**
```bash
docker compose exec backend python scripts/regenerate_thumbnails.py
```

---

## Database Optimization

### Index Maintenance

**Check index usage:**

```bash
docker compose exec mysql mysql -u root -p glowworm
```

```sql
-- Show table sizes
SELECT 
  table_name,
  ROUND(((data_length + index_length) / 1024 / 1024), 2) AS "Size (MB)"
FROM information_schema.TABLES
WHERE table_schema = "glowworm"
ORDER BY (data_length + index_length) DESC;

-- Show index usage
SHOW INDEX FROM images;
SHOW INDEX FROM playlists;
```

---

### Query Performance

**Slow query log:**

**Enable:**
```bash
# Edit MySQL config in docker-compose.yml
services:
  mysql:
    command: >
      --slow_query_log=1
      --slow_query_log_file=/var/log/mysql/slow.log
      --long_query_time=1
```

**Review slow queries:**
```bash
docker compose exec mysql tail -100 /var/log/mysql/slow.log
```

---

### Cleanup Procedures

**Remove orphaned data:**

```bash
# Access database
docker compose exec mysql mysql -u root -p glowworm
```

```sql
-- Find images not in any playlist
SELECT id, filename FROM images 
WHERE id NOT IN (SELECT image_id FROM playlist_images);

-- Find orphaned variants (if variants table exists)
SELECT * FROM playlist_variants 
WHERE playlist_id NOT IN (SELECT id FROM playlists);

-- Clean up old logs
DELETE FROM user_logs WHERE created_at < DATE_SUB(NOW(), INTERVAL 90 DAY);
```

---

### Database Size Management

**Monitor growth:**
```bash
docker compose exec mysql mysql -u root -p glowworm -e "
  SELECT 
    COUNT(*) as image_count,
    ROUND(SUM(file_size) / 1024 / 1024, 2) as total_images_mb
  FROM images;"
```

**Optimize tables:**
```sql
OPTIMIZE TABLE images;
OPTIMIZE TABLE playlists;
OPTIMIZE TABLE users;
```

**Vacuum (reclaim space):**
- MySQL automatically handles this
- Or run `OPTIMIZE TABLE` after large deletions

---

## Network Optimization

### Cache Configuration

**Browser cache headers:**

Glowworm sets appropriate cache headers automatically:

```
Static assets: Cache for 1 year
Images: Cache for 1 day
API responses: No cache
```

**Reverse proxy caching:**

```nginx
# Nginx - Cache static assets
location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}

# Don't cache API
location /api/ {
    add_header Cache-Control "no-store, no-cache, must-revalidate";
}
```

---

### IndexedDB Cache

**Already optimized by default:**
- Parallel downloads (3 concurrent)
- Rate limiting (5 images/second)
- Adaptive throttling (adjusts to bandwidth)
- LRU eviction (least recently used)

**Monitor cache performance:**
```javascript
// Browser console on display
const stats = await imageCacheService.getCacheStats();
console.log('Cache efficiency:', 
  stats.imageCount, 'images,',
  (stats.totalSize / 1024 / 1024).toFixed(1), 'MB'
);
```

---

### Bandwidth Optimization

**Reduce network traffic:**

**1. Enable variant generation:**
- Smaller files for 1080p displays
- ~70% bandwidth savings

**2. Use IndexedDB cache:**
- Zero bandwidth after first load
- Only manifest checks (10KB)

**3. Compress uploads (before uploading):**
```bash
# Reduce file size before upload
jpegoptim --max=85 *.jpg
```

**4. Use wired Ethernet:**
- WiFi: Variable, interference-prone
- Ethernet: Consistent, faster, more reliable

---

### CDN (Future)

**Planned feature:** CloudFlare/CDN integration
- Cache images on edge servers
- Faster delivery worldwide
- Reduced server load
- Not yet implemented

---

## Monitoring Performance

### System Resource Usage

**Check Docker container resources:**

```bash
docker stats --no-stream
```

**Output:**
```
CONTAINER          CPU %   MEM USAGE / LIMIT     MEM %
glowworm-backend   5.2%    450MB / 2GB           22%
glowworm-frontend  1.1%    120MB / 1GB           12%
glowworm-mysql     8.5%    600MB / 2GB           30%
glowworm-celery    3.2%    300MB / 1GB           30%
```

**Healthy ranges:**
- CPU: <50% average
- Memory: <70% of limit
- Spikes OK, sustained high usage = problem

---

**Monitor over time:**
```bash
docker stats
# Continuous monitoring (Ctrl+C to exit)
```

---

### Disk Space Monitoring

**Check available space:**
```bash
df -h
```

**Monitor upload directory:**
```bash
du -sh data/uploads
```

**Set up alerts:**
```bash
# Simple script to alert on <10% free
#!/bin/bash
FREE=$(df / | awk 'NR==2 {print $5}' | sed 's/%//')
if [ $FREE -gt 90 ]; then
  echo "WARNING: Disk >90% full!" | mail -s "Disk Space Alert" admin@example.com
fi
```

**Schedule check:**
```cron
# Daily at noon
0 12 * * * /home/user/check-disk-space.sh
```

---

### Performance Metrics

**Backend performance:**

```bash
# API endpoint response times
docker compose logs backend | grep "GET\|POST" | tail -50

# Look for slow requests (>1 second)
```

**Database performance:**

```sql
-- Show queries per table
SHOW TABLE STATUS;

-- Show processlist (active queries)
SHOW FULL PROCESSLIST;
```

---

### Image Load Times

**Monitor on display device:**

```javascript
// Browser console (F12)
performance.getEntriesByType('resource')
  .filter(r => r.name.includes('/api/images/'))
  .forEach(r => {
    console.log(r.name, 'Duration:', r.duration + 'ms');
  });
```

**Target metrics:**
- Cached images: <10ms
- Network images (first load): 50-200ms
- If >500ms: Network or server issue

---

## Troubleshooting Performance Issues

### Slow Slideshow Transitions

**Symptoms:**
- Choppy animations
- Lag between images
- High CPU usage

**Solutions:**

**1. Check display mode:**
```
Current mode: Stacked Reveal (high CPU)
Switch to: Default or Soft Glow (low CPU)
Test: Does it improve?
```

**2. Check display resolution:**
```
Current: 4K (3840×2160)
Switch to: 1080p (1920×1080)
Performance: 4× fewer pixels = much faster
```

**3. Monitor CPU:**
```bash
# On Raspberry Pi
top
# Look for chromium-browser CPU %
```

**4. Check GPU memory:**
```bash
vcgencmd get_mem gpu
# If <128: Increase to 128 or 256
```

**5. Close DevTools:**
```
F12 → Close DevTools
# DevTools add 20-30% CPU overhead
```

---

### Slow Image Loading

**Symptoms:**
- Images take seconds to appear
- Blank screens between transitions
- High network usage

**Solutions:**

**1. Verify cache working:**
```javascript
// Console should show:
[DisplayView] 💾 Loaded image 665 from cache
// NOT continuous network requests
```

**2. Check network speed:**
```bash
# Test download speed
curl -o /dev/null http://YOUR_SERVER_IP:8001/api/images/1/smart
# Should complete in <1 second for cached
```

**3. Generate variants:**
```
System → Displays → Generate Variants
// Smaller files = faster loading
```

**4. Check image sizes:**
```
Admin Panel → Images → Check file sizes
If >10MB: Consider pre-optimizing before upload
```

---

### High Server CPU Usage

**Symptoms:**
- Slow admin panel
- API timeouts
- Container CPU >80%

**Check:**
```bash
docker stats
# Identify which container
```

**If backend:**
```
Likely: Large image processing job
Wait: Should complete eventually
Or: Restart container if stuck
```

**If Celery:**
```
Likely: Thumbnail/variant generation
Check: docker compose logs celery
Monitor: Should show progress
```

**If MySQL:**
```
Likely: Complex query or index missing
Check: SHOW PROCESSLIST;
Optimize: Add indexes if needed
```

---

### High Memory Usage

**Symptoms:**
- Container restart due to OOM
- Swap usage high
- System sluggish

**Solutions:**

**1. Increase container memory limits:**
```yaml
# docker-compose.yml
services:
  backend:
    deploy:
      resources:
        limits:
          memory: 4G  # Increase from 2G
```

**2. Reduce concurrent operations:**
```
Reduce: Number of simultaneous image uploads
Or: Number of simultaneous variant generations
```

**3. Add swap space (server):**
```bash
# Create 4GB swap file
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Make permanent
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

---

## Database Optimization

### Connection Pool Tuning

**For high-traffic deployments:**

**Backend configuration** (code change needed):

```python
# backend/models/database.py

engine = create_engine(
    DATABASE_URL,
    pool_size=20,          # Persistent connections
    max_overflow=10,       # Additional if pool exhausted
    pool_timeout=30,       # Wait time for connection
    pool_recycle=3600,     # Recycle after 1 hour
    pool_pre_ping=True     # Verify connection before use
)
```

**Monitor connections:**
```sql
SHOW PROCESSLIST;
-- Shows active database connections
```

---

### Query Optimization

**Add indexes for common queries:**

```sql
-- Index on image filename (for searches)
CREATE INDEX idx_images_filename ON images(filename);

-- Index on playlist name
CREATE INDEX idx_playlists_name ON playlists(name);

-- Index on upload date range queries
CREATE INDEX idx_images_uploaded ON images(uploaded_at);
```

**Check query execution:**
```sql
EXPLAIN SELECT * FROM images WHERE filename LIKE '%vacation%';
-- Should show "Using index" if optimized
```

---

### Database Maintenance

**Regular maintenance tasks:**

**Weekly:**
```sql
-- Optimize tables (reclaim space, rebuild indexes)
OPTIMIZE TABLE images;
OPTIMIZE TABLE playlists;
OPTIMIZE TABLE scheduled_actions;
```

**Monthly:**
```sql
-- Analyze tables (update statistics for query optimizer)
ANALYZE TABLE images;
ANALYZE TABLE playlists;
```

**Quarterly:**
```sql
-- Check and repair tables
CHECK TABLE images;
REPAIR TABLE images;
```

---

## Image Optimization

### Recommended Image Specs

**For best performance and quality:**

| Display | Upload Size | Format | Quality |
|---------|-------------|--------|---------|
| 1080p | 1920×1080 | JPEG | 85% |
| 2K | 2560×1440 | JPEG | 90% |
| 4K | 3840×2160 | JPEG | 90% |

**Benefits of proper sizing:**
- Faster uploads
- Less server processing
- Smaller storage
- Faster variant generation
- Better quality (no unnecessary downscaling)

---

### Batch Optimization

**Optimize all images in directory:**

**Using jpegoptim:**
```bash
sudo apt install jpegoptim

# Optimize to 85% quality
jpegoptim --max=85 --strip-all *.jpg

# Preserve originals
jpegoptim --max=85 --strip-all --preserve *.jpg
```

**Using ImageMagick:**
```bash
sudo apt install imagemagick

# Batch convert and optimize
for img in *.jpg; do
  convert "$img" -quality 85 -strip "optimized/$img"
done
```

---

## Network Optimization

### Ethernet vs WiFi

**Performance comparison:**

| Connection | Latency | Bandwidth | Reliability |
|------------|---------|-----------|-------------|
| Gigabit Ethernet | <1ms | 1000 Mbps | ⭐⭐⭐⭐⭐ |
| 100Mbps Ethernet | <1ms | 100 Mbps | ⭐⭐⭐⭐⭐ |
| WiFi 6 (802.11ax) | 1-5ms | 600 Mbps | ⭐⭐⭐⭐ |
| WiFi 5 (802.11ac) | 2-10ms | 300 Mbps | ⭐⭐⭐ |
| WiFi 4 (802.11n) | 5-20ms | 150 Mbps | ⭐⭐ |

**Recommendation:** Use Ethernet for displays (stability matters more than speed)

---

### WiFi Optimization (If Must Use)

**Improve WiFi performance:**

**1. 5GHz band (not 2.4GHz):**
- Less interference
- Higher bandwidth
- Shorter range (make sure signal strong)

**2. Static channel:**
```
Router settings → WiFi → Manual channel selection
Avoid auto (reduces channel-hopping delays)
```

**3. QoS (Quality of Service):**
```
Router settings → QoS → Prioritize Glowworm server IP
Ensures smooth operation during network congestion
```

**4. Disable power management:**
```bash
# On Raspberry Pi
sudo iwconfig wlan0 power off
```

---

### Network Performance Testing

**Test bandwidth:**
```bash
# Install iperf3
sudo apt install iperf3

# On server
iperf3 -s

# On display device (another terminal)
iperf3 -c SERVER_IP

# Should show 100+ Mbps on Ethernet
```

**Test latency:**
```bash
ping SERVER_IP
# Should show <10ms on LAN
```

---

## Monitoring Performance

### System Monitoring Tools

**htop (Interactive):**
```bash
sudo apt install htop
htop
```

**Shows:**
- CPU usage per core
- Memory usage
- Process list
- Load averages

---

**glances (Comprehensive):**
```bash
sudo apt install glances
glances
```

**Shows:**
- CPU, memory, disk, network
- Docker container stats
- Alerts for issues
- Web UI available

---

### Logging Performance

**Enable performance logging:**

**Backend:**
```bash
# Add to .env
LOG_LEVEL=INFO

# Logs show request duration
docker compose logs backend | grep "duration"
```

**Example log:**
```
INFO - GET /api/playlists - 200 OK - duration: 45ms
INFO - GET /api/images/665/smart - 200 OK - duration: 1250ms
```

**Target durations:**
- Simple GET: <100ms
- Image serving: <500ms (first time), <50ms (cached)
- Upload: Variable (depends on file size)

---

### Performance Dashboards

**Built-in (Future):**
- Performance metrics endpoint
- Admin panel dashboard
- Real-time monitoring

**Current (External Tools):**
- Grafana + Prometheus
- Netdata
- Glances web UI

---

## Performance Tuning Summary

### Quick Wins (Do These First)

✅ **Increase GPU memory** (gpu_mem=128)  
✅ **Use 1080p resolution** (not 4K on Pi 4)  
✅ **Enable IndexedDB cache** (automatic)  
✅ **Generate variants** (System → Displays)  
✅ **Use Ethernet** (not WiFi)  
✅ **Close DevTools** on display (F12)  
✅ **Use simpler display mode** (Default vs Ken Burns+)  

**Impact:** 50-200% performance improvement!

---

### Advanced Optimizations

✅ **Overclock Pi 5** (arm_freq=2400)  
✅ **Optimize images before upload** (resize, compress)  
✅ **Database index tuning** (add missing indexes)  
✅ **Batch operations** (upload multiple vs one-by-one)  
✅ **Connection pooling** (backend configuration)  
✅ **Disable unused services** (Bluetooth, etc.)  

**Impact:** Additional 20-50% improvement

---

### Monitoring Checklist

- [ ] Check Docker stats weekly (`docker stats`)
- [ ] Monitor disk space (don't exceed 85%)
- [ ] Review slow query log monthly
- [ ] Check network performance quarterly
- [ ] Test display performance after changes
- [ ] Monitor cache hit rates
- [ ] Review performance logs

---

## Performance Benchmarks

### Reference Performance (Pi 4 4GB @ 1080p)

**Slideshow (Default mode):**
- CPU: 5-10%
- Memory: 200MB
- Transitions: Smooth (60fps)
- Load time (cached): <10ms

**Slideshow (Ken Burns Plus):**
- CPU: 25-35%
- Memory: 250MB
- Transitions: Smooth (60fps)
- Load time (cached): <10ms

**Image Upload:**
- 5MB image: ~2-3 seconds
- 10 images batch: ~25-30 seconds
- Thumbnail generation: ~1 second per image

**Cache Preload (88 images, 382MB):**
- Time: 15-20 seconds (Gigabit Ethernet)
- Bandwidth: 382MB
- CPU: 15-25% during download

---

### Performance Goals

**Target metrics:**

| Metric | Target | Acceptable | Poor |
|--------|--------|------------|------|
| Image load (cached) | <10ms | <50ms | >100ms |
| API response | <100ms | <500ms | >1s |
| Slideshow FPS | 60fps | 30fps | <20fps |
| Cache preload (100 images) | <30s | <60s | >120s |
| Upload (5MB image) | <3s | <10s | >20s |

**If missing targets:**
- Review recommendations in this guide
- Check for bottlenecks (CPU, network, disk)
- Consider hardware upgrade

---

## Summary

Optimize your Glowworm system:

**Hardware Level:**
- ✅ GPU memory allocation (gpu_mem=128)
- ✅ Resolution selection (1080p on Pi 4)
- ✅ Overclocking (Pi 5)
- ✅ Cooling (heatsinks, fan)

**Software Level:**
- ✅ Display mode selection (simpler = faster)
- ✅ Browser optimization (flags, cache)
- ✅ Service optimization (disable unused)
- ✅ Cache utilization (IndexedDB)

**Network Level:**
- ✅ Wired Ethernet (stability)
- ✅ Variant generation (bandwidth)
- ✅ Quality router (not ISP combo)

**Database Level:**
- ✅ Index optimization
- ✅ Regular maintenance
- ✅ Connection pooling
- ✅ Cleanup procedures

**Monitoring:**
- ✅ Resource usage tracking
- ✅ Disk space monitoring
- ✅ Performance logging
- ✅ Regular reviews

**Result:** Smooth, fast, reliable slideshows! ⚡

---

## Related Documentation

- **[Hardware Requirements](Hardware-Requirements)** - Choosing capable hardware
- **[Configuration](Configuration)** - Performance settings
- **[Display Modes](Display-Modes-Guide)** - Mode performance comparison
- **[Troubleshooting](Troubleshooting-and-FAQ)** - Performance issues

**Make it fast!** 🚀

