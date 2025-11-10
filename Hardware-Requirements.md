# Hardware Requirements

Choose the right hardware for your Glowworm deployment.

---

## Table of Contents

1. [Server Hardware](#server-hardware)
2. [Display Devices](#display-devices)
3. [Network Requirements](#network-requirements)
4. [Storage Requirements](#storage-requirements)
5. [Tested Configurations](#tested-configurations)
6. [Buying Guide](#buying-guide)

---

## Server Hardware

The server runs Docker containers and serves the admin interface and API.

### Minimum Requirements

**Processor:**
- 2 CPU cores @ 1GHz+
- ARMv7 or x86_64 architecture

**Memory:**
- 2GB RAM minimum
- 4GB RAM recommended

**Storage:**
- 10GB for system and Docker images
- Variable for photo storage (see below)
- SSD recommended for best performance

**Network:**
- Ethernet or WiFi
- 100Mbps+ recommended

**Software:**
- Linux, macOS, or Windows
- Docker 20.10+
- Docker Compose 2.0+

---

### Recommended Server Hardware

**Option 1: Raspberry Pi 5 (Best Value)**
- Processor: Quad-core ARM Cortex-A76 @ 2.4GHz
- RAM: 4GB or 8GB
- Storage: 128GB+ microSD or NVMe SSD
- Cost: ~$80-$100
- Power: ~10W
- **Perfect for:** Home users, small deployments

**Option 2: Mini PC**
- Examples: Intel NUC, Beelink, Dell Optiplex Micro
- Processor: Intel Core i3+ or AMD Ryzen 3+
- RAM: 8GB+
- Storage: 256GB+ SSD
- Cost: ~$200-$400
- Power: ~20-40W
- **Perfect for:** Multiple displays, larger photo libraries

**Option 3: NAS (Synology, QNAP, etc.)**
- Use Docker package/container station
- Existing storage infrastructure
- Always-on reliability
- Cost: $300-$1000+ (if buying new)
- **Perfect for:** Existing NAS owners, businesses

**Option 4: Cloud VM**
- Services: DigitalOcean, AWS, Linode
- Small instance: 2GB RAM, 1-2 vCPU
- Storage: Block storage volumes
- Cost: $10-$40/month
- **Perfect for:** Remote access, multiple locations

---

### Not Recommended

**Raspberry Pi Zero / 1 / 2:**
- Too slow for backend processing
- Limited RAM (512MB - 1GB)
- May work but performance poor

**Shared hosting / cPanel:**
- Cannot run Docker containers
- Use cloud VM instead

---

## Display Devices

The device that physically shows the slideshow.

### Recommended Display Hardware

**Option 1: Raspberry Pi 4 (4GB+) - Best Overall**
- Processor: Quad-core ARM Cortex-A72 @ 1.5GHz
- RAM: 4GB or 8GB (4GB sufficient)
- GPU: VideoCore VI (hardware acceleration)
- Cost: ~$55-$75
- Power: ~3-7W
- **Display Performance:**
  - 1080p: Excellent (smooth Ken Burns effects)
  - 4K: Good (use simpler display modes)
- **Perfect for:** Most users, best price/performance

**Option 2: Raspberry Pi 5 (4GB+) - Best Performance**
- Processor: Quad-core ARM Cortex-A76 @ 2.4GHz
- RAM: 4GB or 8GB
- GPU: VideoCore VII (better hardware acceleration)
- Cost: ~$80-$100
- Power: ~10-12W
- **Display Performance:**
  - 1080p: Excellent
  - 4K: Excellent (all display modes smooth)
- **Perfect for:** 4K displays, demanding animations

**Option 3: Raspberry Pi 3B+ - Budget Option**
- Processor: Quad-core ARM Cortex-A53 @ 1.4GHz
- RAM: 1GB
- Cost: ~$35 (or free if you have one)
- Power: ~2.5W
- **Display Performance:**
  - 1080p: Fair (use Default mode only)
  - 4K: Poor (not recommended)
- **Perfect for:** Budget builds, simple slideshows

---

### Alternative Display Devices

**Old Laptop/Desktop:**
- ✅ Any modern browser
- ✅ Zero additional cost (repurpose old hardware)
- ✅ Usually more powerful than Pi
- ❌ Higher power consumption (30-100W)
- ❌ Bulkier, harder to mount

**Tablet (Android/iPad):**
- ✅ Built-in display
- ✅ Battery backup (power outage protection)
- ✅ Touch screen for interaction
- ❌ Smaller screen size
- ❌ May sleep/lock without configuration
- **Setup:** Keep browser tab open, disable sleep

**Smart TV with Browser:**
- ✅ No additional hardware needed
- ✅ Largest display option
- ❌ TV's browser may be outdated
- ❌ Limited control over settings
- ❌ May not support IndexedDB well
- **Test first!** Not all smart TV browsers work well

**Fire TV / Chromecast:**
- ❌ Not supported currently
- ❌ Limited browser access
- **Future:** Dedicated app planned

---

### Display Hardware Accessories

**Required:**
- **Power supply** - Official Raspberry Pi power adapter recommended
- **HDMI cable** - Standard HDMI (Pi 4) or micro-HDMI (Pi 5)
- **MicroSD card** - 16GB minimum, 32GB+ recommended, Class 10/UHS-I
- **Case** (optional) - Protects Pi, improves cooling

**Recommended:**
- **Heatsinks** - Passive cooling for Pi CPU
- **Fan** (optional) - Active cooling for Pi 5 or overclocking
- **NVMe SSD** (Pi 5 only) - Faster than microSD, more reliable
- **PoE HAT** (optional) - Power over Ethernet (clean installations)

---

## Network Requirements

### Bandwidth

**During Initial Setup:**
- Image upload: Varies (2-5MB per image)
- 100 images = ~300-500MB transfer
- Docker image download: ~2GB (one-time)

**During Operation:**

**First Playlist Load (Display Device):**
- Manifest download: ~10KB
- Image downloads: ~380MB (88 images)
- Time: 15-30 seconds on 100Mbps LAN
- One-time per playlist

**Subsequent Loads:**
- Manifest validation: ~10KB
- Image downloads: 0MB (uses cache!)
- Time: <1 second

**Playlist Updates (Delta):**
- 10 new images = ~40MB download
- Removes old, downloads new only

---

### Network Infrastructure

**Minimum:**
- 10Mbps Ethernet or WiFi
- Local network (LAN)
- Router with DHCP

**Recommended:**
- Gigabit Ethernet (1000Mbps)
- 802.11ac WiFi or better
- Static IP for server
- Quality router (not ISP-provided modem/router combo)

**For Remote Access:**
- Port forwarding capability (if not using VPN)
- Dynamic DNS or static public IP
- Reverse proxy with HTTPS

---

### Latency

**Local Network:**
- <10ms between devices
- WebSocket updates: <100ms
- Slideshow transitions: Instant

**Remote Access:**
- Depends on connection quality
- Admin panel: <500ms acceptable
- Display devices: Should be on LAN

---

## Storage Requirements

### Server Storage

**System Components:**
- Docker images: ~2GB
- Database: ~100MB + growth
- Container layers: ~500MB
- Total system: ~3GB

**Photo Storage:**

| Collection Size | Storage Needed |
|-----------------|----------------|
| 500 photos | ~2-3GB |
| 2,000 photos | ~8-12GB |
| 10,000 photos | ~40-60GB |
| 50,000 photos | ~200-300GB |

**Includes:**
- Original uploads (2-5MB each)
- Thumbnails (~50KB each)
- Variants (~500KB-2MB per resolution)

**Example:**
```
10,000 images:
- Originals: 40GB
- Thumbnails: 500MB
- 2 Variants (1080p, 2K): 20GB
- Database: 200MB
- Total: ~60GB
```

---

### Display Device Storage

**Raspberry Pi Storage:**
- OS + software: ~4GB
- Browser cache: ~500MB
- IndexedDB cache: Variable (see below)
- System overhead: ~2GB
- Total minimum: 8GB microSD

**IndexedDB Cache Sizes:**

| Playlist Size | Cache Storage |
|---------------|---------------|
| 88 images | ~380MB |
| 200 images | ~800MB |
| 500 images | ~2GB |
| 1000 images | ~4GB |

**Raspberry Pi IndexedDB Quota:**
- Typically: 10-12GB available
- Supports: ~2,500-3,000 cached images
- More than enough for most use cases!

**Recommended microSD:**
- 32GB for most users
- 64GB for large playlists
- Use quality brands (SanDisk, Samsung)
- Class 10 / UHS-I speed rating

---

### Storage Growth Estimates

**Per Year (Example):**
```
Assumptions:
- 50 new photos per week
- 2,600 photos per year
- 4MB average per photo

Annual Growth:
- Originals: ~10GB
- Variants: ~5GB
- Total: ~15GB per year
```

**5-Year Projection:**
```
Year 1: 15GB
Year 2: 30GB
Year 3: 45GB
Year 4: 60GB
Year 5: 75GB

Recommended: 100GB+ server storage
```

---

## Tested Configurations

### Configuration A: Home Setup (Budget)

**Server:**
- Raspberry Pi 4 (4GB RAM)
- 128GB microSD card
- Photo library: ~5,000 images

**Display:**
- Raspberry Pi 3B+ (1GB RAM)
- 32GB microSD card
- 1080p TV

**Performance:**
- ✅ Slideshow: Smooth (Default mode)
- ✅ Upload: 5-10 images/minute
- ✅ Playlist changes: Instant
- ⚠️ Ken Burns: Slightly choppy on display
- **Cost:** ~$100 total

---

### Configuration B: Home Setup (Recommended)

**Server:**
- Raspberry Pi 5 (4GB RAM)
- 256GB NVMe SSD
- Photo library: ~15,000 images

**Display:**
- Raspberry Pi 4 (4GB RAM)
- 32GB microSD card
- 1080p monitor

**Performance:**
- ✅ Slideshow: Excellent (all modes smooth)
- ✅ Upload: 10-15 images/minute
- ✅ Playlist changes: Instant
- ✅ Ken Burns: Smooth
- **Cost:** ~$180 total

---

### Configuration C: Professional Setup

**Server:**
- Intel NUC or Mini PC
- Intel Core i3-10th gen (4 cores)
- 8GB RAM
- 512GB NVMe SSD
- Photo library: ~50,000 images

**Displays:**
- Multiple Raspberry Pi 5 units (3-5 displays)
- 64GB microSD cards
- Mix of 1080p and 4K displays

**Performance:**
- ✅ Slideshow: Excellent on all displays
- ✅ Upload: 20+ images/minute
- ✅ Multi-display management: Smooth
- ✅ 4K Ken Burns: Excellent
- **Cost:** ~$400-$600 (server + displays)

---

### Configuration D: Business/Enterprise

**Server:**
- Dedicated server or cloud VM
- 4+ CPU cores
- 16GB+ RAM
- 1TB+ SSD
- Photo library: 100,000+ images

**Displays:**
- 10+ display devices
- Mix of Raspberry Pi 5 and dedicated hardware
- Distributed locations

**Additional:**
- Redundant storage (RAID)
- Regular backups
- Reverse proxy with SSL
- VPN for remote management

**Performance:**
- ✅ Handles high traffic
- ✅ Multiple simultaneous uploads
- ✅ Many concurrent display connections
- **Cost:** $1,000-$5,000+

---

## Display Compatibility

### Tested Displays

**TVs (CEC-Capable):**
- ✅ **LG** - Excellent CEC support
- ✅ **Samsung** - Excellent CEC support
- ✅ **Sony** - Good CEC support
- ✅ **Vizio** - Good CEC support
- ⚠️ **TCL** - Variable CEC support
- ⚠️ **Hisense** - Variable CEC support

**Monitors:**
- ✅ Most HDMI monitors work for display
- ❌ Most monitors don't support CEC (no power control)
- **Workaround:** Use smart plug for power control

**Projectors:**
- ✅ Work as displays
- ⚠️ CEC support rare on projectors
- **Consider:** RS-232 control instead (future feature)

---

### Resolution Support

**Fully Tested:**
- ✅ 1920×1080 (1080p) - Most common, best performance
- ✅ 1080×1920 (Portrait 2K) - Vertical displays
- ✅ 2560×1440 (QHD) - High-res landscape
- ✅ 3840×2160 (4K) - Ultra HD (Pi 5 recommended)

**Supported (Not Extensively Tested):**
- ✅ 1280×720 (720p) - Budget displays
- ✅ 1680×1050 (WSXGA+) - Older monitors
- ✅ 2160×3840 (Portrait 4K) - High-res vertical

**Any Resolution:**
- System auto-detects and adapts
- Custom variants generated on demand
- May perform differently based on device power

---

### Aspect Ratio Considerations

**16:9 (Landscape):**
- Most common for TVs and monitors
- Landscape photos display perfectly
- Portrait photos pillarboxed (black bars on sides)
- Use landscape-heavy playlists

**9:16 (Portrait):**
- Vertical displays, portrait-oriented TVs
- Portrait photos display perfectly
- Landscape photos letterboxed (black bars top/bottom) or paired
- Use portrait-heavy playlists or Ken Burns+ mode

**4:3 (Older Displays):**
- Older TVs and monitors
- Works but may have letterboxing
- System adapts automatically

---

## Network Requirements

### Local Network Setup

**Minimum:**
- Single VLAN/subnet
- Router with DHCP
- 10/100 Mbps Ethernet or 802.11n WiFi

**Recommended:**
- Gigabit Ethernet (1000Mbps)
- 802.11ac or WiFi 6
- Quality router (not ISP combo unit)
- Static IP for server (DHCP reservation)

---

### Multi-Location Deployments

**Same Building (Multiple Displays):**
- All devices on same LAN
- Server accessible to all displays
- Gigabit switch recommended
- PoE switch (optional) for clean installs

**Multiple Buildings (Same Organization):**
- VPN between locations (WireGuard recommended)
- Or site-to-site VPN
- Adequate internet bandwidth between sites

**Multiple Remote Sites:**
- Cloud-hosted server (central)
- Each site has local display
- Internet connectivity required
- VPN for security

---

### Internet Requirements

**Server:**
- **Not required** for basic operation (LAN-only works)
- **Required for:**
  - Docker image updates
  - Remote access
  - Multiple site management

**Display Devices:**
- **Not required** after first cache load
- **Required for:**
  - Initial setup
  - First playlist cache
  - Playlist updates
  - Real-time schedule changes

**Bandwidth:**
- Minimal after setup (<1MB/day for manifest checks)
- First cache load: 100-500MB depending on playlist

---

## Storage Requirements

### Database Storage

**Base Size:**
- Initial: ~50MB (empty schema)
- Per image metadata: ~10KB

**Growth:**
```
1,000 images   = ~50MB + 10MB = 60MB
10,000 images  = ~50MB + 100MB = 150MB
100,000 images = ~50MB + 1GB = 1.05GB
```

**Database is small** compared to images!

---

### Image Storage

**Originals:**
- JPEG from camera: 2-8MB typically
- HEIC from iPhone: 1-3MB (converted to JPEG: 2-5MB)
- PNG screenshots: 1-5MB
- High-res JPEG: 10-20MB

**Thumbnails:**
- 400×400 pixels
- ~50KB per image
- 10,000 images = ~500MB

**Variants (Per Resolution):**
- 1080p variant: ~500KB-1.5MB
- 2K variant: ~1-2MB
- 4K variant: ~2-4MB

**Total Example (10,000 images):**
```
Originals:          40GB
Thumbnails:         500MB
2 Variants:         ~20GB
Database:           150MB
System overhead:    3GB
─────────────────────────
Total:              ~64GB
```

---

### Display Device Storage

**Raspberry Pi:**
- OS: ~4GB
- Browser cache: ~500MB
- IndexedDB: ~380MB per playlist (88 images)
- Logs: ~100MB
- **Minimum microSD:** 16GB
- **Recommended:** 32GB

**Desktop/Laptop:**
- Browser storage quota: Usually 50GB+
- Can cache multiple large playlists
- No storage concerns

---

### Storage Expansion

**For Servers:**

**Option 1: External USB Drive**
```bash
# Mount external drive
sudo mkdir /mnt/glowworm-images
sudo mount /dev/sda1 /mnt/glowworm-images

# Update docker-compose.yml
volumes:
  - /mnt/glowworm-images:/app/uploads
```

**Option 2: Network Storage (NAS)**
```bash
# Mount NFS share
sudo mount -t nfs nas.local:/volume1/photos /mnt/glowworm-images

# Update docker-compose.yml
volumes:
  - /mnt/glowworm-images:/app/uploads
```

**Option 3: Cloud Storage (Future)**
- S3-compatible storage
- Cloudinary integration
- Planned feature

---

## Tested Configurations

### Tested Hardware Matrix

| Server | Display | Photos | Performance | Cost |
|--------|---------|--------|-------------|------|
| Pi 5 4GB | Pi 4 4GB | 5,000 | ⭐⭐⭐⭐⭐ | $150 |
| Pi 5 8GB | Pi 5 4GB | 15,000 | ⭐⭐⭐⭐⭐ | $180 |
| NUC i3 | Pi 5 4GB | 50,000 | ⭐⭐⭐⭐⭐ | $400 |
| Pi 4 4GB | Pi 3B+ | 2,000 | ⭐⭐⭐⭐ | $90 |
| Cloud VM | Pi 4 4GB | 10,000 | ⭐⭐⭐⭐ | $20/mo |

---

### Performance Expectations

**Pi 3B+ Display:**
- Default mode: ✅ Smooth
- Ken Burns: ⚠️ Choppy
- 4K display: ❌ Not recommended

**Pi 4 4GB Display:**
- Default mode: ✅ Smooth
- Ken Burns: ✅ Mostly smooth
- Soft Glow: ✅ Smooth
- 4K display: ⚠️ Use simpler modes

**Pi 5 Display:**
- All modes: ✅ Smooth
- 4K display: ✅ Excellent
- Multiple effects: ✅ No problem

---

## Buying Guide

### Budget Build (~$100)

**Server:**
- Raspberry Pi 4 (4GB) - $55
- 128GB microSD - $15
- Power supply - $8
- Case - $10
**Total: $88**

**Display:**
- Use existing computer/tablet
**Total: $0 (reuse existing)**

**Grand Total: ~$100**

---

### Recommended Build (~$180)

**Server:**
- Raspberry Pi 5 (4GB) - $80
- 256GB NVMe SSD + HAT - $50
- Power supply (27W) - $12
- Case with fan - $15
**Total: $157**

**Display:**
- Raspberry Pi 4 (4GB) - $55
- 32GB microSD - $10
- Power supply - $8
- Case - $10
**Total: $83**

**Grand Total: ~$240**

---

### Professional Build (~$600)

**Server:**
- Intel NUC or Mini PC - $300-$400
- 512GB NVMe SSD - Included
- 8GB RAM - Included

**Displays (3 units):**
- 3× Raspberry Pi 5 (4GB) - $240
- 3× 32GB microSD - $30
- 3× Power supplies - $36
- 3× Cases - $45
**Total: $351**

**Networking:**
- Quality router - $100
- Gigabit switch (8-port) - $30
**Total: $130**

**Grand Total: ~$780**

---

## Minimum vs Recommended Specs

### Minimum (Works, but not ideal)

**Server:**
- Raspberry Pi 3B+ or equivalent
- 1GB RAM
- 32GB storage
- 10Mbps network

**Display:**
- Raspberry Pi 3B+
- 16GB microSD
- WiFi connection

**Experience:**
- Basic slideshows work
- Simple display modes only
- May have performance issues
- Limited photo library size

---

### Recommended (Good experience)

**Server:**
- Raspberry Pi 5 (4GB) or Mini PC
- 4GB+ RAM
- 128GB+ SSD
- Gigabit Ethernet

**Display:**
- Raspberry Pi 4 (4GB)
- 32GB microSD
- Ethernet connection

**Experience:**
- All features work smoothly
- Ken Burns effects smooth
- Large photo libraries (10,000+)
- Multi-display support

---

### Optimal (Best experience)

**Server:**
- Dedicated Mini PC or NAS
- 8GB+ RAM
- 512GB+ SSD or NAS volume
- Redundant storage (RAID)

**Display:**
- Raspberry Pi 5 (4GB+)
- 64GB microSD or NVMe
- Gigabit Ethernet
- Quality display/TV

**Experience:**
- Flawless performance
- 4K displays supported
- Massive photo libraries (100,000+)
- Multiple locations supported

---

## Special Considerations

### Power Consumption

**Server (24/7 Operation):**
- Raspberry Pi 5: ~10W = $12/year @ $0.15/kWh
- Mini PC: ~30W = $40/year
- NAS: ~40-60W = $53-$79/year

**Display (12 hrs/day):**
- Raspberry Pi 4: ~5W = $3/year
- Old laptop: ~50W = $27/year
- Display/TV: ~50-150W = $27-$82/year

**Total (Server + Display, typical):**
- ~$30-$50/year electricity cost
- Very affordable to run 24/7!

---

### Heat and Cooling

**Raspberry Pi:**
- Passive cooling (heatsinks) usually sufficient
- Active cooling (fan) for:
  - Overclocking
  - Enclosed cases
  - Warm environments
- Temperature throttling at 80°C (slows down to cool)

**Monitor Temps:**
```bash
vcgencmd measure_temp
# Should be: <70°C under load
```

---

### Reliability Considerations

**For 24/7 Operation:**
- ✅ Use quality power supplies (official Pi adapters)
- ✅ Use reliable storage (SanDisk Extreme, Samsung EVO)
- ✅ Avoid cheap microSD cards (corruption risk)
- ✅ Use UPS for server (power outage protection)
- ✅ Monitor storage health periodically

**MicroSD Longevity:**
- Quality cards: 5-10 years typical
- Cheap cards: 1-3 years
- Write cycles matter: Use for OS/cache only
- Store photos on server, not display SD card

---

## Hardware Recommendations Summary

### Server

✅ **Best Value:** Raspberry Pi 5 (4GB) + NVMe SSD  
✅ **Best Performance:** Intel NUC or Mini PC  
✅ **Best for Existing Setup:** Use your NAS  

### Display

✅ **Best Overall:** Raspberry Pi 4 (4GB)  
✅ **Best Performance:** Raspberry Pi 5 (4GB)  
✅ **Budget:** Raspberry Pi 3B+ (limitations apply)  
✅ **No Budget:** Reuse old laptop/tablet  

### Storage

✅ **Server:** SSD > microSD (speed and reliability)  
✅ **Display:** 32GB microSD (quality brand)  
✅ **Photos:** External storage or NAS for large libraries  

### Network

✅ **Wired Ethernet** > WiFi (reliability)  
✅ **Gigabit** > 100Mbps (speed)  
✅ **Quality router** > ISP combo unit (stability)  

---

## Next Steps

**Ready to buy hardware?**
- Review your photo collection size
- Estimate storage needs
- Choose configuration tier
- Purchase components

**Already have hardware?**
- Verify meets minimum requirements
- Proceed to: [Installation Guide](Installation)

**Questions about compatibility?**
- Check: [Troubleshooting & FAQ](Troubleshooting-and-FAQ)
- Ask: [GitHub Discussions](https://github.com/nstephens/glowworm/discussions)

