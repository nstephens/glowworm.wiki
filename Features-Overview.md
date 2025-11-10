# Features Overview

Comprehensive guide to all Glowworm capabilities.

---

## Table of Contents

1. [Image Management](#image-management)
2. [Smart Image Optimization](#smart-image-optimization)
3. [Playlist System](#playlist-system)
4. [Display Modes](#display-modes)
5. [Display Device Management](#display-device-management)
6. [Image Cache System](#image-cache-system)
7. [Scheduler](#scheduler)
8. [WebSocket Real-Time Updates](#websocket-real-time-updates)
9. [HDMI CEC Control](#hdmi-cec-control-optional)

---

## Image Management

### Smart Upload System

**Drag-and-Drop Upload:**
- Modern web interface with drag-and-drop support
- Batch uploads (multiple files at once)
- Real-time progress tracking
- Parallel upload processing

**Automatic Duplicate Detection:**
- MD5 hash checking prevents duplicate uploads
- Detects identical files even with different names
- Saves storage space and reduces clutter
- Shows warning: "Image already exists"

**How it works:**
```
1. User uploads image.jpg
2. System calculates MD5 hash: a1b2c3d4e5f6...
3. Checks database for matching hash
4. If exists: Show warning, skip upload
5. If unique: Accept upload, store hash
```

**Supported Formats:**
- ✅ JPEG (.jpg, .jpeg) - Universal support
- ✅ PNG (.png) - Transparency preserved
- ✅ HEIC (.heic) - iPhone photos, auto-converted to JPEG
- ✅ MPO (.mpo) - Stereoscopic photos, auto-converted
- ✅ GIF (.gif) - Animated (first frame used)
- ✅ WebP (.webp) - Modern format
- ✅ AVIF (.avif) - Next-gen format

---

### Automatic EXIF Extraction

**Metadata automatically extracted:**
- **Date Taken** - Original photo timestamp
- **Camera Make/Model** - "Canon EOS 5D Mark IV"
- **GPS Location** - Latitude/longitude (if available)
- **Exposure Settings** - ISO, aperture, shutter speed
- **Orientation** - Portrait vs landscape
- **Dimensions** - Width × height in pixels

**Uses:**
- Auto-sort playlists by date
- Display EXIF date on slideshow
- Organize photos chronologically
- Find photos by camera/date

---

### Thumbnail Generation

**Automatic thumbnail creation:**
- Generated immediately on upload
- Size: 400×400 pixels
- Quality: 85% JPEG compression
- Used in admin panel galleries
- Fast loading for browsing large libraries

**Regenerate thumbnails:**
```bash
# If corrupted or need to change size
docker compose exec backend python scripts/regenerate_thumbnails.py
```

---

### Album Organization

**Create Albums:**
- Group images by theme, event, or date
- Unlimited albums
- Images can belong to multiple albums
- Rename/delete albums anytime

**Album Operations:**
- Move images between albums
- Bulk add to playlists from album
- Download entire album as ZIP
- Delete album (images preserved)

---

### Bulk Operations

**Multi-select images:**
- Checkbox selection
- "Select All" for batch operations
- Keyboard shortcuts (Ctrl+Click)

**Available Operations:**
- **Download as ZIP** - Archive selected images
- **Move to Album** - Bulk organization
- **Add to Playlist** - Quick playlist building
- **Delete** - Batch deletion (permanent!)

---

## Smart Image Optimization

### Resolution-Aware Variants

**Automatic variant generation:**

System creates optimized versions for different display resolutions:

| Variant Type | Target Resolution | Use Case |
|--------------|-------------------|----------|
| Portrait 2K | 1080×1920 | Most portrait displays |
| Portrait 4K | 2160×3840 | High-res portrait |
| Landscape 1080p | 1920×1080 | HD TVs, monitors |
| Landscape 2K | 2560×1440 | QHD displays |
| Custom | Variable | Auto-detected resolutions |

**Benefits:**
- **Bandwidth Savings:** 70% less data for 1080p vs 4K
- **Faster Loading:** Smaller files load quicker
- **Better Quality:** Resolution-matched (not upscaled/downscaled)
- **Automatic:** System picks optimal variant per device

---

### Smart Endpoint

**Dynamic image optimization:**

URL pattern: `/api/images/{id}/smart?device_token=TOKEN`

**What it does:**
1. Detects device resolution from request
2. Selects optimal variant for that resolution
3. Returns appropriately-sized image
4. Caches result for future requests

**Example:**
```
Display A (1080p): GET /api/images/665/smart → Returns 1080p variant
Display B (4K):    GET /api/images/665/smart → Returns 4K variant
Same image ID, different optimizations!
```

---

### Format Conversion

**Automatic conversion:**
- **HEIC → JPEG** - iPhone photos to universal format
- **MPO → JPEG** - Stereoscopic to standard
- **AVIF → JPEG** - Next-gen to compatible
- **PNG → JPEG** - For smaller file sizes (lossy)

**Preserves:**
- EXIF metadata
- Image quality (configurable compression)
- Orientation

---

## Playlist System

### Creating Playlists

**Simple workflow:**
1. Create playlist (name + settings)
2. Add images from library
3. Order images (auto or manual)
4. Assign to displays
5. ✅ Slideshow starts!

---

### Ordering Methods

**Auto-Sort by Date:**
- Uses EXIF date (date taken)
- Chronological order (oldest → newest)
- Perfect for event timelines
- Click "Auto-Sort" button anytime

**Manual Ordering:**
- Drag-and-drop reordering
- Custom sequence
- Visual pairing indicators
- Full control over flow

---

### Smart Image Pairing

**Automatic landscape pairing:**

System detects consecutive landscape images and pairs them for split-screen display:

```
Images in playlist:
1. portrait.jpg     → Full screen
2. landscape1.jpg   → Left half  ┐
3. landscape2.jpg   → Right half ┘ Paired!
4. landscape3.jpg   → Left half  ┐
5. landscape4.jpg   → Right half ┘ Paired!
6. portrait.jpg     → Full screen
```

**Visual Indicators:**
- Green brackets `[ ]` show paired images
- Helps plan visual flow
- Works best with Ken Burns Plus mode

---

### Playlist Settings

**Per-Playlist Configuration:**
- **Display Time:** Seconds per image (5-300)
- **Display Mode:** Animation style (see below)
- **Show Image Info:** Overlay filename/dimensions
- **Show EXIF Date:** Display photo date

**Global Defaults:**
- Set in System → General
- Apply to new playlists
- Existing playlists keep their settings

---

## Display Modes

> **See:** [Display Modes Guide](Display-Modes-Guide) for detailed visual examples

### Default Mode

**Simple fade transitions**
- Clean, professional look
- Excellent performance on all devices
- Portrait images: Full screen
- Landscape pairs: Split screen (if consecutive)

**Best for:**
- Maximum compatibility
- Low-power devices
- Battery-operated displays
- When simplicity is key

---

### Ken Burns Plus

**Gentle zoom and pan with dual-image split screen**

**Features:**
- Subtle zoom effect (1.05-1.3x)
- Slow pan across image
- Automatic landscape pairing
- Smooth transitions

**Performance:**
- Good on Pi 4 (4GB+)
- Excellent on Pi 5
- May be slow on Pi 3

**Best for:**
- Professional presentations
- Modern aesthetic
- Landscape-heavy collections
- Art galleries

---

### Soft Glow

**Subtle luminosity transitions**
- Gentle brightness changes
- Calming effect
- Minimal CPU usage
- Works on all devices

**Best for:**
- Bedrooms
- Relaxation spaces
- Low-distraction environments

---

### Ambient Pulse

**Breathing light effect**
- Rhythmic brightness cycling
- Meditative quality
- Low performance impact

**Best for:**
- Ambient displays
- Background displays
- Meditation spaces

---

### Dreamy Reveal

**Elegant fade-in animations**
- Slow reveal effect
- Artistic presentation
- Smooth transitions

**Best for:**
- Art displays
- Photography showcases
- Gallery presentations

---

### Stacked Reveal

**Synchronized dual-image transitions**
- Complex transition effects
- Layered reveal
- High visual impact

**Performance:**
- Best on Pi 5
- May struggle on Pi 3/4

**Best for:**
- High-end displays
- Impressive presentations
- Event displays

---

## Display Device Management

### Registration Workflow

**Simple 4-character code system:**

```
1. Display opens: http://SERVER:3003/display
2. System generates random 4-char code: "K7M2"
3. Admin sees code in "Pending Devices"
4. Admin authorizes device
5. Device receives authorization via WebSocket
6. Slideshow starts immediately
```

**Security:**
- Codes expire after 24 hours
- Must be authorized by admin
- Token-based auth after authorization
- Can revoke access anytime

---

### Real-Time Status Monitoring

**Display status indicators:**
- 🟢 **Green:** Connected and healthy
- 🟡 **Yellow:** Connected with warnings
- 🔴 **Red:** Disconnected or error
- ⚪ **Gray:** Offline

**Status Information:**
- Last seen timestamp
- Assigned playlist
- Screen resolution
- Browser type/version
- Connection duration

---

### Remote Control

**Available Commands:**

**Refresh Browser:**
- Forces browser reload on display
- Useful after configuration changes
- Uses WebSocket for instant execution

**Clear Cache:**
- Clears IndexedDB cache on display
- Forces re-download of all images
- Useful for troubleshooting or forcing updates

**Future Commands (Planned):**
- Screenshot capture
- Log retrieval
- Diagnostic reports

---

### Multi-Display Support

**Unlimited displays:**
- Manage 1 or 100+ displays
- Individual playlist assignment
- Bulk operations (planned)
- Group management (planned)

**Use Cases:**
- Home: Multiple rooms, different playlists
- Business: Multiple locations, centralized control
- Events: Coordinated displays

---

## Image Cache System

> **See:** [Image Cache System](Image-Cache-System) for complete technical details

### 99.9%+ Load Reliability

**Problem solved:**
- Network hiccups causing blank screens
- Slow image loading
- Broken image icons
- Bandwidth waste on re-loads

**Solution:**
- Client-side IndexedDB caching
- Cache-first serving via Service Worker
- Automatic preload on playlist assignment
- Offline capability after first load

---

### How It Works

**First Load:**
```
1. Display assigned playlist → Fetches manifest
2. Manifest: 88 images, 381.6MB total
3. Downloads all images (3 concurrent, ~17 seconds)
4. Stores in IndexedDB (local browser storage)
5. Slideshow plays while caching continues in background
```

**Subsequent Loads:**
```
1. Display loads → Fetches manifest
2. Validates cached checksums
3. All match → Uses cache (0 downloads!)
4. Load time: 0ms (instant!)
5. Network traffic: ~10KB (manifest only)
```

**After Image Update:**
```
1. Fetches manifest → Checksum changed for image 665
2. Validates → Mismatch detected
3. Removes stale cache entry
4. Re-downloads only image 665
5. Stores with new checksum
6. All other images: Use cache ✅
```

---

### Cache Invalidation

**Three methods:**

**1. Automatic (Checksum-Based):**
- Zero configuration required
- Detects server-side image changes
- Only downloads changed images
- Bandwidth-efficient

**2. Manual (WebSocket):**
- Admin sends `clear_cache` command
- Instant cache wipe
- Forces complete re-download
- Useful for troubleshooting

**3. TTL (Time-Based):**
- Optional expiration timestamps
- Automatic cleanup of old entries
- Configurable per-image

---

### Storage Capacity

**IndexedDB Quotas:**

| Device | Typical Quota | Images |
|--------|---------------|---------|
| Raspberry Pi | 10-12GB | ~2,500-3,000 images |
| Linux Desktop | 50GB+ | 10,000+ images |
| Windows Desktop | 50GB+ | 10,000+ images |
| macOS | 50GB+ | 10,000+ images |

**Per-image sizes:**
- Portrait 2K: ~3-5MB
- Landscape 1080p: ~2-4MB
- Average: ~4MB per optimized image

**Typical playlist:**
- 88 images = ~380MB cached
- 200 images = ~800MB cached
- 500 images = ~2GB cached

---

## Scheduler

> **See:** [Scheduler](Scheduler) for complete scheduling guide

### Playlist Scheduling

**Automate playlist rotation:**

**Use cases:**
- **Workday vs Weekend:** Different photos during work week
- **Seasonal:** Summer photos in summer, winter photos in winter
- **Events:** Special photos on anniversaries, birthdays
- **Time of Day:** Energetic photos in morning, calming photos at night

**Schedule Types:**
- **Recurring:** Daily patterns (Mon-Fri 9-5)
- **Specific Date:** One-time or annual (Dec 25)

**Example:**
```
Schedule: "Workday Photos"
- Days: Mon, Tue, Wed, Thu, Fri
- Time: 08:00 - 18:00
- Playlist: "Professional Collection"
- Devices: "Office Display"
- Priority: 1

Schedule: "Weekend Fun"
- Days: Sat, Sun
- Time: 00:00 - 23:59
- Playlist: "Family & Adventures"
- Devices: "Office Display"
- Priority: 1
```

---

### Device Action Scheduling

**Automate display control:**

**Requires:** [Display Daemon](Display-Daemon-and-CEC-Control) installed on Raspberry Pi

**Actions Available:**
- **Power On** - Turn display on via HDMI CEC
- **Power Off** - Turn display off via HDMI CEC
- **Switch Input** - Change HDMI input source

**Use Cases:**
- **Energy Saving:** Auto power-off at night
- **Business Hours:** Power on Mon-Fri 8 AM, off at 6 PM
- **Input Switching:** Switch to Pi for photos, back to cable TV at night

**Example:**
```
Schedule: "Office Display On"
- Action: Power On
- Days: Mon-Fri
- Time: 08:00
- Devices: "Office Display"
- Priority: 1

Schedule: "Office Display Off"
- Action: Power Off
- Days: Mon-Fri
- Time: 18:00
- Devices: "Office Display"
- Priority: 1
```

---

### Persistent Execution with Catch-Up

**Handles server downtime gracefully:**

**Problem:**
- Server scheduled to power on display at 8:00 AM
- Server was offline at 8:00 AM (power outage, maintenance)
- Server comes online at 8:15 AM
- Should the action still run?

**Solution: Catch-Up Window**
- Default: 10 minutes
- Action scheduled for 8:00 AM
- Server restarts at 8:05 AM
- Within window → Action executes
- Server restarts at 8:15 AM
- Outside window → Action skipped

**Configurable per schedule:**
```
Catch-up window: 10 minutes  (default)
Catch-up window: 0 minutes   (strict, no catch-up)
Catch-up window: 60 minutes  (flexible, 1 hour)
```

---

## Display Modes

> **See:** [Display Modes Guide](Display-Modes-Guide) for visual examples and detailed comparison

### Mode Comparison

| Mode | CPU Usage | Best Device | Visual Style | Pairing Support |
|------|-----------|-------------|--------------|-----------------|
| Default | Low | All | Clean fades | ✅ Yes |
| Ken Burns Plus | Medium | Pi 4+, Pi 5 | Zoom + pan | ✅ Yes |
| Soft Glow | Low | All | Luminosity | ✅ Yes |
| Ambient Pulse | Low | All | Breathing | ✅ Yes |
| Dreamy Reveal | Medium | Pi 4+, Pi 5 | Fade reveal | ✅ Yes |
| Stacked Reveal | High | Pi 5 | Layered | ✅ Yes |

---

### Animation Customization

**Display time:**
- Controls how long each image shows
- Set per-playlist (5-300 seconds)
- Animations automatically scale to display time

**Transition duration:**
- Fade duration: ~1 second (Default, Soft Glow)
- Ken Burns animation: Scales to display time
- Stacked Reveal: ~2 seconds

---

## Display Device Management

### Authorization Workflow

**Security-focused device registration:**

```
1. Display requests access (shows code)
   ↓
2. Admin reviews in "Pending Devices"
   ↓
3. Admin authorizes or rejects
   ↓
4. Device receives decision via WebSocket
   ↓
5. If authorized: Starts slideshow
   If rejected: Shows "Access Denied"
```

**Token-Based Authentication:**
- Each device gets unique token
- Token stored in browser cookie
- Survives page reloads
- Expires if device deleted

---

### Device Information

**Tracked per device:**
- Device name (admin-assigned)
- Device token (unique ID)
- Screen resolution (auto-detected)
- Browser type and version
- Last seen timestamp
- Connection status
- Assigned playlist
- Daemon status (if installed)

---

### Remote Commands

**Via WebSocket (instant execution):**

**Refresh Browser:**
```javascript
// Admin sends:
{type: 'command', command: 'refresh_browser'}

// Display receives and executes:
window.location.reload();
```

**Clear Cache:**
```javascript
// Admin sends:
{type: 'clear_cache'}

// Display receives and executes:
await imageCacheService.clearCache();
// Then re-downloads all images
```

---

## Image Cache System

> **See:** [Image Cache System](Image-Cache-System) for complete technical deep-dive

### Key Benefits

**Reliability:**
- ✅ 99.9%+ image load success rate
- ✅ No blank screens or broken images
- ✅ Works offline after first load
- ✅ Automatic recovery from network issues

**Performance:**
- ✅ 0ms load time (cached images)
- ✅ Instant slideshow start
- ✅ No network traffic after first load
- ✅ Bandwidth-efficient delta updates

**Storage:**
- ✅ 10-12GB capacity on Raspberry Pi
- ✅ Smart LRU eviction (least recently used)
- ✅ Automatic quota management
- ✅ No manual configuration needed

---

### Technologies Used

**IndexedDB:**
- Browser-native local database
- Stores actual image blobs (not just URLs)
- Survives page reloads
- Persistent storage

**Service Worker:**
- Intercepts image requests
- Serves from IndexedDB first
- Falls back to network if needed
- Transparent to slideshow code

**Preload Manager:**
- Orchestrates downloads
- Parallel fetching (3 concurrent)
- Rate limiting (5 images/second)
- Exponential backoff retry

---

### Cache Statistics

**Monitor cache usage:**

```javascript
// Browser console on display device
const stats = await imageCacheService.getCacheStats();
console.log(stats);
```

**Output:**
```javascript
{
  imageCount: 88,
  totalSize: 400000000,  // ~380MB in bytes
  quota: {
    quota: 12000000000,  // ~12GB
    usage: 400000000,    // ~380MB
    available: 11600000000,  // ~11.6GB
    percentUsed: 3.3
  },
  playlistCount: 1,
  oldestCachedAt: 1699564800000,
  newestCachedAt: 1699565200000
}
```

---

## WebSocket Real-Time Updates

### Instant Synchronization

**No page refresh needed:**

**Playlist Updates:**
```
Admin changes playlist → WebSocket → Display updates instantly
No manual refresh required!
```

**Device Authorization:**
```
Admin authorizes → WebSocket → Display starts slideshow
Happens in real-time (< 1 second)
```

**Remote Commands:**
```
Admin clicks "Refresh" → WebSocket → Display reloads
Instant execution!
```

---

### Connection Types

**Device WebSocket:**
- Endpoint: `ws://SERVER:3003/api/ws/device`
- Authentication: Device token
- Purpose: Receive commands, status updates
- Heartbeat: Every 30 seconds

**Admin WebSocket:**
- Endpoint: `ws://SERVER:3003/api/ws/admin`
- Authentication: Admin session cookie
- Purpose: Send commands, monitor devices
- Heartbeat: Every 30 seconds

---

### Automatic Reconnection

**Handles network interruptions:**
- Detects disconnection
- Waits 5 seconds
- Attempts reconnect
- Max attempts: 10
- Exponential backoff

**No user intervention required** - just works!

---

## HDMI CEC Control (Optional)

> **See:** [Display Daemon & CEC Control](Display-Daemon-and-CEC-Control) for installation and setup

### What is HDMI CEC?

**Consumer Electronics Control:**
- HDMI standard for device control
- Send commands over HDMI cable
- Control TVs from connected devices
- No additional wiring needed

**Commands Supported:**
- Power On/Off
- Input switching
- Volume control (future)

---

### Features

**Remote Display Power Control:**
- Turn displays on/off from admin panel
- Schedule automatic power actions
- No physical access required
- Energy savings (auto power-off)

**HDMI Input Switching:**
- Switch between inputs programmatically
- Example: Raspberry Pi ↔ Fire TV ↔ Cable Box
- Schedule input changes
- Quick-action buttons in admin panel

**Device Detection:**
- Automatic TV/display detection
- Lists available HDMI devices
- Shows device addresses
- Compatibility checking

---

### Requirements

**Hardware:**
- Raspberry Pi with HDMI output
- CEC-capable TV or monitor
- Direct HDMI connection (no adapters)

**Software:**
- Display daemon installed on Pi
- Systemd service configured
- `cec-utils` package

**Compatibility:**
- Most modern TVs (2015+) support CEC
- Implementation varies by manufacturer
- Test to verify your TV works

---

## Additional Features

### Background Processing

**Celery worker handles:**
- Thumbnail generation (parallel processing)
- Variant generation (resolution-specific versions)
- Schedule evaluation (every minute)
- Daemon command queue
- Image optimization

**Redis task queue:**
- Reliable task distribution
- Failed task retry
- Task prioritization

---

### API Access

**RESTful API for automation:**
- Upload images programmatically
- Create playlists via script
- Manage displays remotely
- Query system status

**See:** [API Reference](API-Reference) for endpoint documentation

---

### User Management

**Multi-user support:**
- Multiple admin accounts
- Role-based access control
- Individual login sessions
- Password management

**Roles:**
- **Super Admin** - Full system access
- **Admin** - Manage content and displays
- **User** - View-only (planned)

---

### System Logging

**Comprehensive logging:**
- Backend API requests
- Image processing
- Scheduler evaluations
- Daemon commands
- WebSocket connections

**Access logs:**
```bash
docker compose logs <service>
```

---

## Feature Roadmap

### Planned Features

**Image Management:**
- [ ] Facial recognition and tagging
- [ ] Geo-tagging with map view
- [ ] Advanced search and filters
- [ ] Smart albums (auto-populated)

**Display:**
- [ ] Synchronized multi-display playback
- [ ] Video support (MP4, WebM)
- [ ] Audio support (slideshow soundtracks)
- [ ] QR code display (share links)

**Scheduler:**
- [ ] Cron-like expressions
- [ ] Conditional schedules (if/then logic)
- [ ] Weather-based schedules
- [ ] Event-triggered schedules

**Admin:**
- [ ] Mobile app (iOS, Android)
- [ ] Multi-language support
- [ ] Themes and customization
- [ ] Advanced analytics

**Integration:**
- [ ] Google Photos import
- [ ] Dropbox sync
- [ ] Home Assistant integration
- [ ] MQTT support

---

## Summary

Glowworm provides:

✅ **Complete image management** - Upload, organize, process  
✅ **Intelligent playlists** - Smart pairing, ordering, optimization  
✅ **Reliable displays** - 99.9%+ uptime with caching  
✅ **Flexible scheduling** - Automate everything  
✅ **Real-time control** - WebSocket instant updates  
✅ **Optional hardware control** - HDMI CEC power and input  

**Next Steps:**
- **[User Guide](User-Guide)** - Learn how to use these features
- **[Configuration](Configuration)** - Customize behavior
- **[Scheduler](Scheduler)** - Advanced scheduling
- **[Display Modes](Display-Modes-Guide)** - Visual style guide

