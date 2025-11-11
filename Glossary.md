# Glossary

Definitions of technical terms used throughout Glowworm documentation.

---

## A

**Album**  
A collection of images organized by theme, event, or date. Images can belong to multiple albums. Albums help organize your photo library before creating playlists.

**API (Application Programming Interface)**  
Interface for programmatic access to Glowworm. Allows automation, integrations, and custom applications to interact with the system.

**Alembic**  
Database migration tool used by Glowworm. Manages schema changes and version upgrades. Run `alembic upgrade head` to apply pending migrations.

**Aspect Ratio**  
Proportional relationship between width and height of an image or display. Common ratios: 16:9 (landscape), 9:16 (portrait), 4:3 (older displays).

---

## B

**Backend**  
Python FastAPI server that provides the API, handles image processing, manages database, and coordinates background tasks. Runs on port 8001 by default.

**Blob**  
Binary Large Object - the actual image data stored in IndexedDB. Allows browsers to store complete images locally for offline access.

**Blob URL**  
Temporary URL created from a Blob object (e.g., `blob:http://localhost/abc123`). Used to display cached images from IndexedDB in the browser.

---

## C

**Cache**  
Local storage of images on display devices using IndexedDB. Enables instant loading (0ms), offline capability, and 99.9%+ reliability.

**Cache-First**  
Serving strategy where cached content is used first, falling back to network only if needed. Implemented via Service Worker.

**Catch-Up Window**  
Time period after a scheduled action where it will still execute if server was offline. Default: 10 minutes. Prevents missed actions due to downtime.

**CEC (Consumer Electronics Control)**  
HDMI standard for device communication. Allows Raspberry Pi to control TV power and input switching over HDMI cable. Brand names: Anynet+ (Samsung), SimpLink (LG), BRAVIA Sync (Sony).

**Celery**  
Distributed task queue for background processing. Handles thumbnail generation, schedule evaluation, and daemon commands in Glowworm.

**Checksum**  
MD5 hash of image file used for duplicate detection and cache invalidation. Changes when file content changes, enabling automatic cache updates.

---

## D

**Daemon**  
Background service that runs on Raspberry Pi display devices. Enables HDMI CEC control (power, input switching). Optional component.

**Display Device**  
Browser-based client that shows the slideshow. Can be Raspberry Pi, laptop, tablet, or any device with a modern browser.

**Display Mode**  
Animation style for slideshow transitions. Options: Default, Ken Burns Plus, Soft Glow, Ambient Pulse, Dreamy Reveal, Stacked Reveal.

**Display Time**  
How long each image shows during slideshow, measured in seconds. Default: 30 seconds. Configurable per-playlist (5-300 seconds).

**Docker**  
Containerization platform used to package and deploy Glowworm. Simplifies installation and ensures consistent environments.

**Docker Compose**  
Tool for defining and running multi-container Docker applications. Glowworm uses 4 containers: frontend, backend, MySQL, Celery.

---

## E

**EXIF (Exchangeable Image File Format)**  
Metadata embedded in image files by cameras. Includes: date taken, camera model, GPS location, exposure settings. Automatically extracted by Glowworm.

**Expiration / expiresAt**  
Optional timestamp indicating when cached image should be removed. Part of TTL-based cache invalidation.

---

## F

**Frontend**  
React-based web application providing admin interface and display client. Runs on port 3003 by default. Built with TypeScript, Vite, TailwindCSS.

**FullPageOS**  
Raspberry Pi operating system designed for kiosk displays. Pre-configured Chromium in fullscreen mode. Alternative to standard Raspberry Pi OS.

---

## H

**Heartbeat**  
Periodic ping sent over WebSocket to verify connection is alive. Default: every 30 seconds. Prevents stale connections.

**HEIC (High Efficiency Image Container)**  
Image format used by iPhones. Glowworm automatically converts HEIC to JPEG for universal compatibility.

---

## I

**IndexedDB**  
Browser-native database for storing large amounts of structured data. Used by Glowworm to cache images locally on display devices. Supports 10-12GB on Raspberry Pi.

---

## K

**Ken Burns Effect**  
Slow zoom and pan animation across images, popularized by documentary filmmaker Ken Burns. Creates dynamic, professional-looking slideshows.

**Ken Burns Plus**  
Glowworm's enhanced version with dual-image split screen support. Automatically pairs consecutive landscape images for side-by-side display with independent animations.

---

## L

**LRU (Least Recently Used)**  
Eviction strategy for cache management. When storage quota is reached, least recently accessed images are removed first. Ensures most-used images stay cached.

---

## M

**Manifest**  
Lightweight metadata list of images in a playlist. Includes: ID, URL, filename, file size, MIME type, checksum. Used by display devices to know what to cache (~10KB vs ~380MB of actual images).

**MIME Type**  
File format identifier (e.g., `image/jpeg`, `image/png`). Used to validate downloaded images are actually images (not error pages).

**MPO (Multi-Picture Object)**  
Stereoscopic/3D image format. Glowworm automatically converts to standard JPEG using first view.

---

## P

**Pairing**  
Automatic detection and grouping of consecutive landscape images for split-screen display. Used by Ken Burns Plus mode. Visual indicator: green brackets `[ ]` in admin panel.

**Playlist**  
Ordered collection of images for display. Can be manually sequenced or auto-sorted by EXIF date. Each playlist has settings for display time and mode.

**Polling**  
Periodic checking for updates. Daemon polls backend every 30 seconds for pending commands. Alternative to WebSocket push notifications.

**Preload**  
Downloading and caching images before they're needed. Glowworm preloads entire playlist on first load to ensure instant subsequent displays.

**Priority**  
Numeric value (1-10) used to resolve schedule conflicts. Higher number wins when multiple schedules overlap. Example: Holiday schedule (priority 10) overrides daily schedule (priority 1).

---

## Q

**Quota**  
Storage limit for IndexedDB cache. Varies by browser and OS. Raspberry Pi typically has 10-12GB quota. Glowworm automatically manages quota with LRU eviction.

---

## R

**Redis**  
In-memory data store used as message broker for Celery task queue. Handles background job distribution and result storage.

**Resolution**  
Display dimensions in pixels (width × height). Examples: 1920×1080 (1080p), 1080×1920 (portrait 2K), 3840×2160 (4K).

---

## S

**Schedule**  
Automated rule for changing playlists or controlling displays at specific times. Two types: recurring (daily pattern) and specific date (one-time or annual).

**Sequence**  
Custom order of images in a playlist. Can be manually arranged (drag-and-drop) or auto-generated (sorted by EXIF date).

**Service Worker**  
Background script that runs in the browser. Intercepts network requests and implements cache-first serving for images. Enables offline capability.

**Slug**  
URL-friendly version of a name. Example: "Family Photos" → "family-photos". Used in URLs and identifiers.

**Smart Endpoint**  
API endpoint (`/api/images/{id}/smart`) that returns device-optimized images. Automatically selects appropriate resolution variant based on display device.

**Split Screen**  
Display mode where two landscape images are shown side-by-side (50/50 split). Used by Ken Burns Plus mode for consecutive landscape pairs.

---

## T

**Thumbnail**  
Small preview image (400×400 pixels) generated automatically on upload. Used in admin panel galleries for fast browsing.

**Token**  
Unique identifier for display devices (e.g., "9P9P"). Used for authentication and command targeting. Generated during device registration.

**TTL (Time To Live)**  
Expiration time for cached data. Optional feature in Glowworm's cache system for automatic cleanup of old images.

---

## V

**Variant**  
Resolution-specific optimized version of a playlist or image. Glowworm generates variants for common resolutions (1080p, 2K, 4K) to improve performance and quality.

**Examples:**
- Portrait 2K variant: Optimized for 1080×1920 displays
- Landscape 1080p variant: Optimized for 1920×1080 displays

**Benefits:**
- Smaller file sizes (faster loading)
- Better quality (not upscaled/downscaled)
- Bandwidth savings (~70% for 1080p vs 4K)

---

## W

**WebSocket**  
Persistent two-way communication channel between browser and server. Enables real-time updates without polling. Used for instant playlist changes, device commands, status updates.

**WebSocket URL patterns:**
- Display devices: `ws://SERVER:3003/api/ws/device`
- Admin panel: `ws://SERVER:3003/api/ws/admin`

---

## Technical Acronyms

**API** - Application Programming Interface  
**CEC** - Consumer Electronics Control  
**CORS** - Cross-Origin Resource Sharing  
**CPU** - Central Processing Unit  
**DNS** - Domain Name System  
**EXIF** - Exchangeable Image File Format  
**GPU** - Graphics Processing Unit  
**HDMI** - High-Definition Multimedia Interface  
**HTTP** - Hypertext Transfer Protocol  
**HTTPS** - HTTP Secure (encrypted)  
**JSON** - JavaScript Object Notation  
**JWT** - JSON Web Token  
**LAN** - Local Area Network  
**LRU** - Least Recently Used  
**MD5** - Message Digest Algorithm 5 (hash function)  
**MIME** - Multipurpose Internet Mail Extensions  
**mDNS** - Multicast DNS  
**NAS** - Network Attached Storage  
**ORM** - Object-Relational Mapping  
**REST** - Representational State Transfer  
**SQL** - Structured Query Language  
**SSL** - Secure Sockets Layer  
**TLS** - Transport Layer Security  
**TTL** - Time To Live  
**UUID** - Universally Unique Identifier  
**VPN** - Virtual Private Network  
**WSGI** - Web Server Gateway Interface  

---

## File Formats

**JPEG/JPG** - Standard compressed image format. Universal support, good compression.

**PNG** - Lossless image format. Supports transparency. Larger files than JPEG.

**HEIC** - High Efficiency Image Container. iPhone default format. Auto-converted to JPEG by Glowworm.

**MPO** - Multi-Picture Object. Stereoscopic/3D images. Auto-converted to JPEG.

**GIF** - Graphics Interchange Format. Supports animation (Glowworm shows first frame).

**WebP** - Modern image format from Google. Better compression than JPEG. Supported by most browsers.

**AVIF** - Next-generation image format. Excellent compression. Growing browser support.

---

## Network Terms

**Reverse Proxy**  
Server that sits in front of web servers and forwards requests. Provides SSL termination, load balancing, clean URLs. Example: Nginx Proxy Manager.

**Port Forwarding**  
Router configuration to forward external traffic to internal server. Enables remote access. Security risk if not properly configured.

**Static IP**  
Fixed IP address that doesn't change. Recommended for Glowworm server for reliable display connectivity.

**DHCP Reservation**  
Router feature to assign same IP address to device every time. Effectively creates static IP without configuring device itself.

**Firewall**  
Security system that controls incoming/outgoing network traffic. Used to block unauthorized access to Glowworm server.

---

## Database Terms

**Schema**  
Structure of database (tables, columns, relationships). Glowworm schema includes: images, playlists, devices, schedules, users.

**Migration**  
Database schema change managed by Alembic. Allows upgrading database structure without losing data.

**ORM (Object-Relational Mapping)**  
Technique for accessing database using object-oriented code instead of SQL. Glowworm uses SQLAlchemy ORM.

**Transaction**  
Group of database operations that succeed or fail together. Ensures data consistency.

**Index**  
Database optimization structure for fast lookups. Glowworm indexes: image ID, playlist ID, device token, schedule dates.

---

## Display Terms

**Kiosk Mode**  
Fullscreen browser mode without UI elements (address bar, tabs, bookmarks). Used on display devices for immersive slideshow experience.

**Pillarboxing**  
Black bars on sides of display when showing portrait image on landscape screen.

**Letterboxing**  
Black bars on top/bottom of display when showing landscape image on portrait screen.

**Device Pixel Ratio (DPR)**  
Ratio between physical pixels and CSS pixels. High DPI displays have DPR > 1. Example: Retina displays have DPR = 2.

**Viewport**  
Visible area of web page in browser. Used to determine display resolution for variant selection.

---

## Storage Terms

**Persistent Storage**  
Data that survives browser restarts and system reboots. IndexedDB provides persistent storage for image cache.

**Quota**  
Maximum storage allowed for web application. Browser-specific. Raspberry Pi: ~10-12GB for IndexedDB.

**Object Store**  
Table-like structure in IndexedDB. Glowworm uses `cached_images` object store within `glowworm_image_cache` database.

**Compound Index**  
Database index on multiple columns. Glowworm uses compound indexes for efficient queries (by_playlist, by_cached_at, etc.).

---

## Security Terms

**Session**  
Authenticated user's interaction with system. Maintained via session cookie. Expires after period of inactivity (default: 24 hours).

**Cookie**  
Small piece of data stored in browser. Glowworm uses cookies for session authentication and device token storage.

**CORS (Cross-Origin Resource Sharing)**  
Security mechanism that controls which domains can access API. Configured in backend to allow frontend access.

**SSL/TLS**  
Encryption protocols for secure HTTPS communication. Required for production deployments with internet access.

**Fail2Ban**  
Intrusion prevention software that bans IPs after failed login attempts. Protects against brute-force attacks.

---

## Animation Terms

**Transition**  
Visual change between images. Can be simple fade, cross-fade, or complex animations depending on display mode.

**Easing**  
Animation speed curve (how it accelerates/decelerates). Examples: linear (constant speed), ease-in (starts slow), ease-out (ends slow).

**CSS Transform**  
GPU-accelerated CSS property for manipulating elements. Used for zoom/pan in Ken Burns effect. Better performance than animating position/size directly.

**Opacity**  
Transparency level (0 = invisible, 1 = fully visible). Used for fade transitions.

**Z-Index**  
Stacking order of overlapping elements. Higher z-index appears on top. Used in Stacked Reveal mode for layered effects.

---

## Common Abbreviations

**Pi** - Raspberry Pi (single-board computer)

**KB** - Kilobyte (1,000 bytes)  
**MB** - Megabyte (1,000,000 bytes)  
**GB** - Gigabyte (1,000,000,000 bytes)

**ms** - Milliseconds (1/1000 second)

**1080p** - 1920×1080 resolution (Full HD)  
**2K** - 2560×1440 resolution (QHD)  
**4K** - 3840×2160 resolution (Ultra HD)

**CRUD** - Create, Read, Update, Delete (basic database operations)

**CLI** - Command Line Interface

**GUI** - Graphical User Interface

**OS** - Operating System

**RAM** - Random Access Memory

**SSD** - Solid State Drive

**HDD** - Hard Disk Drive

**NAS** - Network Attached Storage

**VM** - Virtual Machine

---

## Glowworm-Specific Terms

**Computed Sequence**  
Backend-generated pairing structure for playlists. Determines which images show together in split-screen mode. Auto-calculated from manual sequence.

**Device Token**  
4-character code identifying display devices. Example: "9P9P". Used for authentication and command targeting.

**Smart Pairing**  
Automatic detection and grouping of consecutive landscape images for dual-image split-screen display. Only in Ken Burns Plus mode.

**Variant Type**  
Classification of display resolution. Types: portrait_2k, portrait_4k, landscape_1080p, landscape_2k, custom.

**Preload Manager**  
Frontend service that orchestrates intelligent image downloading. Handles parallel downloads, rate limiting, retry logic, progress tracking.

**Image Cache Service**  
Frontend service managing IndexedDB operations. Provides API for storing, retrieving, and managing cached images.

**Display Daemon Status**  
Health indicator for daemon connection. Values: connected (green), warning (yellow), offline (red).

---

## Related Documentation

**For more details on specific terms:**

- **Cache terms:** [Image Cache System](Image-Cache-System)
- **CEC terms:** [Display Daemon](Display-Daemon-and-CEC-Control)
- **Schedule terms:** [Scheduler](Scheduler)
- **Display terms:** [Display Modes Guide](Display-Modes-Guide)
- **Network terms:** [Network & Remote Access](Network-and-Remote-Access)
- **API terms:** [API Reference](API-Reference)

**Still confused?** → [Troubleshooting & FAQ](Troubleshooting-and-FAQ)
