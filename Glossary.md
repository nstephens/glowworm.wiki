# Glossary

Technical terms and definitions used throughout Glowworm documentation.

---

## A

**Album**  
A collection of images grouped by theme, event, or date. Albums help organize your photo library before creating playlists. Images can belong to multiple albums. Deleting an album doesn't delete the images.

**API (Application Programming Interface)**  
Programmatic access to Glowworm's functionality. Allows automation, integrations, and custom frontends. See: [API Reference](API-Reference)

**API Endpoint**  
A specific URL path that performs an action. Example: `/api/playlists` lists playlists, `/api/images/{id}` gets a specific image.

**Aspect Ratio**  
The proportional relationship between width and height. Common ratios:
- 16:9 (landscape) - Most TVs
- 9:16 (portrait) - Vertical displays
- 4:3 (older displays)

**Auto-Sort**  
Automatic playlist ordering by EXIF date (chronological). Click "Auto-Sort" button to order images from oldest to newest based on date taken.

---

## B

**Backend**  
The Python FastAPI server that handles API requests, database operations, and business logic. Runs on port 8001 (default). Separate from the frontend.

**Blob**  
Binary Large Object. The actual image file data stored in IndexedDB. Blobs are converted to blob URLs for display in the browser.

**Blob URL**  
A temporary URL (blob:http://...) created from a Blob object. Allows cached images to be displayed without network requests. Cleaned up to prevent memory leaks.

---

## C

**Cache**  
Local storage of images for faster loading and offline capability. Glowworm uses IndexedDB for client-side caching on display devices.

**Cache API**  
Browser-native caching system. Glowworm uses this as a fallback to IndexedDB. Managed by the Service Worker.

**Cache-First**  
A serving strategy where the system checks the cache before making network requests. If image is cached, serve from cache (instant). If not, fetch from network.

**Catch-Up Window**  
The time period after a scheduled action's designated time during which the action will still execute if the server was offline. Default: 10 minutes. Prevents late/unwanted executions hours after scheduled time.

**CEC (Consumer Electronics Control)**  
HDMI standard that allows devices to control each other over HDMI cable. Enables power on/off and input switching from Raspberry Pi to TV. See: HDMI CEC.

**Celery**  
Python task queue system for background processing. Handles thumbnail generation, variant creation, and schedule evaluation. Requires Redis as message broker.

**Checksum**  
A hash value (MD5) calculated from file content. Used to detect if image files have changed on the server. Different file content = different checksum. Used for cache invalidation.

**Computed Sequence**  
The optimized ordering and pairing structure for a playlist. Includes pairing information for landscape images. Used by Ken Burns Plus mode.

---

## D

**Daemon**  
Background service that runs continuously on Raspberry Pi display devices. Enables HDMI CEC control (power, input switching) and remote management. Optional - Glowworm works without it.

**Device Token**  
A unique 4-character identifier for each display device (e.g., "9P9P"). Used for authentication and device-specific commands. Shown during registration and in admin panel.

**Display Mode**  
The visual animation style for slideshows. Options: Default, Ken Burns Plus, Soft Glow, Ambient Pulse, Dreamy Reveal, Stacked Reveal. Set per-playlist.

**Display Time**  
How long each image shows before transitioning to the next (in seconds). Configurable per-playlist (5-300 seconds). Default: 30 seconds.

**Docker**  
Containerization platform used to package and run Glowworm. Includes all dependencies in isolated containers. Recommended installation method.

**Docker Compose**  
Tool for defining and running multi-container Docker applications. Glowworm uses 4 containers: frontend, backend, MySQL, Celery.

---

## E

**EXIF (Exchangeable Image File Format)**  
Metadata embedded in images by cameras. Includes date taken, camera model, exposure settings, GPS location. Extracted automatically on upload.

**Expiration (TTL)**  
Time-To-Live. Optional timestamp after which a cached image expires and is removed. Used for gradual cache rotation. Default: No expiration (cache forever).

---

## F

**Frontend**  
The React web application (admin panel and display interface). Runs on port 3003 (default). Users interact with this, which communicates with the backend API.

**FullPageOS**  
A Raspberry Pi OS variant designed for kiosk displays. Pre-configured for fullscreen browser operation. Alternative to manual Raspberry Pi setup.

---

## G

**GPU (Graphics Processing Unit)**  
Dedicated graphics hardware for rendering. Raspberry Pi has VideoCore GPU. Allocating more GPU memory (`gpu_mem=128`) improves slideshow performance.

---

## H

**Hash (File Hash)**  
A unique fingerprint calculated from file content (MD5 algorithm). Used for duplicate detection and cache invalidation. Same file = same hash. Different files = different hashes.

**HDMI CEC**  
See: CEC. The "CEC" part of the HDMI standard that enables device control over HDMI cables.

**Heartbeat**  
Periodic "I'm alive" messages sent over WebSocket connections (every 30 seconds). Keeps connection open and detects disconnections.

---

## I

**IndexedDB**  
Browser-native database for storing large amounts of data locally. Glowworm uses it to cache images (10-12GB capacity on Pi). Survives page reloads and works offline.

**Input (HDMI Input)**  
The HDMI port on a TV. Example: HDMI 1, HDMI 2, HDMI 3. CEC can switch between inputs remotely.

---

## J

**JWT (JSON Web Token)**  
Token-based authentication format. Used for API authentication in future versions. Currently uses session cookies.

---

## K

**Ken Burns Effect**  
Slow zoom and pan animation popularized by filmmaker Ken Burns. Creates sense of motion on static images. "Ken Burns Plus" in Glowworm adds dual-image split screen.

**Kiosk Mode**  
Fullscreen browser mode with UI hidden (no address bar, tabs, etc.). Used on display devices for clean presentation. Chromium flag: `--kiosk`

---

## L

**Landscape**  
Image orientation where width > height. Example: 1920×1080. Horizontal images. Common for most photos from cameras.

**LRU (Least Recently Used)**  
Cache eviction strategy. When cache is full, removes oldest/least-accessed items first to make room for new items.

---

## M

**Manifest**  
A lightweight list of image metadata (ID, URL, size, checksum) provided by backend. Used by display devices to know what images to cache. Much smaller than downloading all images (~10KB vs 380MB).

**MD5 (Message Digest Algorithm 5)**  
Hash algorithm that creates a unique 128-bit fingerprint from file content. Used for duplicate detection and cache invalidation. Different content = different MD5.

**MIME Type**  
File format identifier. Examples: `image/jpeg`, `image/png`, `image/heic`. Used to validate downloaded content is actually an image (not an HTML error page).

**MPO (Multi Picture Object)**  
File format for stereoscopic (3D) photos. Common on 3D cameras. Glowworm automatically converts MPO to JPEG for display.

---

## O

**Orientation**  
Whether image is portrait (vertical) or landscape (horizontal). Detected from dimensions and EXIF data. Affects pairing behavior in Ken Burns Plus mode.

---

## P

**Pairing**  
Displaying two landscape images side-by-side in split-screen. Automatic in Ken Burns Plus mode when consecutive landscape images detected. Visual indicators: green brackets `[ ]` in admin panel.

**Perceptual Hashing**  
Future feature: Detect visually similar images (not just identical files). Would catch near-duplicates, edited versions, etc.

**Playlist**  
An ordered collection of images for display in a slideshow. Includes display settings (mode, time, overlays). Assigned to display devices.

**Portrait**  
Image orientation where height > width. Example: 1080×1920. Vertical images. Common for phone photos, portraits, vertical displays.

**Preload / Prefetch**  
Downloading images in advance before they're needed. Glowworm preloads entire playlists into IndexedDB cache for instant display.

**Priority**  
Numeric value (1-10) used to resolve schedule conflicts. Higher number = higher priority. Schedule with priority 10 overrides schedule with priority 1.

---

## Q

**Quota (Storage Quota)**  
The maximum amount of storage allowed for IndexedDB. Varies by browser and OS. Typically 10-12GB on Raspberry Pi, 50GB+ on desktops.

---

## R

**Redis**  
In-memory data store used as message broker for Celery. Handles background task queue. Runs in separate Docker container.

**Resolution**  
Display dimensions in pixels. Format: width×height. Examples: 1920×1080 (1080p), 3840×2160 (4K). Auto-detected by Glowworm.

**REST (REpresentational State Transfer)**  
API architecture style using standard HTTP methods (GET, POST, PUT, DELETE). Glowworm's API is RESTful.

---

## S

**Schedule**  
Automated action that triggers at specific times. Two types:
- Playlist schedule: Changes which playlist displays
- Device action schedule: Controls display power/input

**Sequence**  
The custom order of images in a playlist. Can be manually arranged (drag-and-drop) or auto-sorted by EXIF date. Stored as array of image IDs.

**Service Worker**  
Background JavaScript script that intercepts network requests. Enables cache-first serving and offline capability. Registered automatically by Glowworm.

**Session Cookie**  
HTTP cookie that identifies authenticated user. Created on login, expires after 24 hours (default). Used for API authentication.

**Slug**  
URL-friendly version of a name. Example: "Family Photos" → "family-photos". Used in URLs and identifiers.

**Smart Endpoint**  
`/api/images/{id}/smart` endpoint that returns device-optimized images. Automatically selects correct variant based on requesting device's resolution.

**Split Screen**  
Displaying two images side-by-side. Used in Ken Burns Plus mode for paired landscape images. Each image occupies half the screen (left/right).

---

## T

**Thumbnail**  
Small preview image (400×400 pixels). Generated automatically on upload. Used in admin panel galleries for fast loading.

**Token**  
See: Device Token

**TTL (Time-To-Live)**  
How long data should be kept before expiration. Optional for cached images. Example: 7-day TTL = image auto-deleted from cache after 7 days.

---

## U

**Upload Directory**  
Server directory where uploaded images are stored. Default: `uploads/`. Configurable via environment variable.

---

## V

**Variant**  
Resolution-specific optimized version of images or playlists. Examples:
- Portrait 2K variant (1080×1920)
- Landscape 1080p variant (1920×1080)

Generated to improve performance and reduce bandwidth for specific display resolutions.

---

## W

**WebSocket**  
Protocol for real-time bidirectional communication between server and clients. Enables instant updates without polling. Used for:
- Playlist updates
- Device commands (refresh, cache clear)
- Real-time status monitoring

---

## Technical Terms

### Backend Technologies

**Alembic**  
Database migration tool for Python/SQLAlchemy. Manages schema changes and upgrades. Commands: `alembic upgrade head`, `alembic downgrade -1`.

**FastAPI**  
Modern Python web framework for building APIs. Fast, automatic docs, type-safe. Glowworm's backend is built on FastAPI.

**SQLAlchemy**  
Python ORM (Object-Relational Mapping) for database access. Maps Python classes to database tables.

**MySQL**  
Relational database management system. Stores all Glowworm data (users, playlists, images metadata, schedules). Note: Image files stored on disk, not in database.

**Uvicorn**  
ASGI server that runs FastAPI. Handles HTTP requests and WebSocket connections.

---

### Frontend Technologies

**React**  
JavaScript library for building user interfaces. Glowworm's frontend (admin panel and display interface) is built with React.

**TypeScript**  
Typed superset of JavaScript. Provides type safety and better developer experience. All Glowworm frontend code is TypeScript.

**Vite**  
Modern build tool for frontend development. Fast dev server, optimized production builds. Replaced older tools like Webpack.

**TailwindCSS**  
Utility-first CSS framework. Used for styling throughout Glowworm. Enables consistent, responsive design.

---

### Infrastructure

**Container**  
Isolated environment for running applications. Glowworm uses 4 containers: frontend, backend, MySQL, Celery. Managed by Docker.

**Volume (Docker Volume)**  
Persistent storage for Docker containers. Data in volumes survives container restarts. Glowworm uses volumes for database (`data/mysql`) and images (`data/uploads`).

**Network (Docker Network)**  
Virtual network connecting Docker containers. Glowworm containers communicate via `glowworm-network`. Isolated from host network for security.

---

### Display Concepts

**DPR (Device Pixel Ratio)**  
Ratio of physical pixels to CSS pixels. High-DPI displays have DPR > 1. Example: Retina displays have DPR of 2. Affects image quality and resolution detection.

**Letterboxing**  
Black bars on top/bottom of image when aspect ratio doesn't match display. Occurs when showing landscape images on portrait displays.

**Pillarboxing**  
Black bars on left/right of image when aspect ratio doesn't match display. Occurs when showing portrait images on landscape displays.

**Viewport**  
The visible area of the browser window. Display devices use fullscreen viewport. Resolution detection based on viewport size.

---

## Acronyms

**CORS** - Cross-Origin Resource Sharing  
Security feature controlling which domains can access API. Configure via `CORS_ORIGINS` environment variable.

**CSRF** - Cross-Site Request Forgery  
Security attack prevented by CSRF tokens. Glowworm includes CSRF protection on state-changing operations.

**HEIC** - High Efficiency Image Container  
Image format used by iPhones. Glowworm automatically converts HEIC to JPEG for universal compatibility.

**HTTPS** - HTTP Secure  
Encrypted version of HTTP protocol. Required for production deployments. Enabled via reverse proxy with SSL certificates.

**LAN** - Local Area Network  
Your home or office network. Glowworm devices should be on same LAN for best performance.

**NAS** - Network Attached Storage  
Dedicated storage device on network. Can run Glowworm Docker containers. Popular brands: Synology, QNAP.

**REST** - REpresentational State Transfer  
API architectural style. Glowworm's API is RESTful (uses standard HTTP methods).

**SSL** - Secure Sockets Layer  
Encryption protocol for HTTPS. Technically TLS now, but SSL term still used. Certificates from Let's Encrypt (free).

**TLS** - Transport Layer Security  
Current encryption protocol (replaced SSL). Provides HTTPS. Same practical meaning as SSL.

**VPN** - Virtual Private Network  
Encrypted network connection. Recommended method for remote access to Glowworm. Options: WireGuard, Tailscale, OpenVPN.

---

## Database Terms

**Migration**  
Database schema change script. Applied via Alembic to update database structure (add tables, columns, indexes). Versioned and tracked.

**ORM** - Object-Relational Mapping  
Technique for interacting with database using objects instead of SQL. SQLAlchemy is the ORM Glowworm uses.

**Primary Key**  
Unique identifier for database records. Example: Image ID, Playlist ID. Auto-incremented integers in Glowworm.

**Schema**  
Database structure definition. Tables, columns, relationships, constraints. Managed via Alembic migrations.

**Transaction**  
Atomic database operation. All changes succeed together or all fail (rollback). Ensures data consistency.

---

## Image Processing Terms

**Dominant Colors**  
The main colors in an image. Extracted during processing. Future use: Color-based filtering, matching, theming.

**EXIF (Exchangeable Image File Format)**  
Metadata embedded in images. Includes date, time, camera settings, GPS location. Extracted and displayed by Glowworm.

**Format Conversion**  
Transforming image from one format to another. Glowworm converts HEIC/MPO → JPEG for compatibility.

**Variant**  
Resolution-specific version of an image optimized for particular display size. Smaller file size, faster loading, better quality for target resolution.

---

## Scheduling Terms

**Recurring Schedule**  
Schedule that repeats daily based on day-of-week pattern. Example: Mon-Fri 9-5. Evaluates continuously.

**Specific Date Schedule**  
Schedule that triggers on a particular date. Can be one-time or recurring annually. Example: December 25 (annual).

**Schedule Conflict**  
When multiple schedules overlap in time. Resolved by priority (higher wins). Example: Regular schedule (priority 1) vs Holiday schedule (priority 10).

---

## Network Terms

**Dynamic DNS (DDNS)**  
Service that tracks changing public IP addresses. Allows access via domain name even if IP changes. Providers: No-IP, DuckDNS, Cloudflare.

**Reverse Proxy**  
Server that forwards requests to backend servers. Provides SSL, clean URLs, load balancing. Examples: Nginx, Caddy, Nginx Proxy Manager.

**Static IP**  
IP address that doesn't change. Recommended for Glowworm server. Configure via DHCP reservation in router or system network settings.

**WebSocket**  
Communication protocol for real-time bidirectional data transfer. Used for instant updates (playlist changes, device commands) without page refresh.

---

## Storage Terms

**IndexedDB**  
Browser-native client-side database. Stores large amounts of data (10-12GB on Pi). Used for image caching. Persistent across page reloads.

**LRU Eviction**  
See: LRU (Least Recently Used). Cache management strategy that removes oldest items first when storage limit reached.

**Object Store**  
A key-value store within IndexedDB. Glowworm uses `cached_images` object store for image data.

**Persistent Storage**  
Data that survives app closure and device restart. IndexedDB requests persistent storage to avoid automatic eviction by browser.

**Quota**  
See: Quota (Storage Quota). Maximum storage allocation for browser data.

---

## User Interface Terms

**Admin Panel**  
The web interface for managing Glowworm. Access at `http://SERVER:3003`. Used for uploading images, creating playlists, authorizing displays, scheduling.

**Dashboard**  
The main landing page after login. Shows system overview, quick stats, shortcuts to common tasks.

**Device Controls**  
Section of Displays page for CEC commands (power, input switching). Only visible if daemon installed and connected.

**Display View**  
The `/display` URL path that shows the slideshow interface. Accessed by display devices (Raspberry Pi browsers, tablets, etc.).

---

## Related Documentation

**For more information on specific topics:**

- [Image Cache System](Image-Cache-System) - Cache terminology in depth
- [Display Daemon](Display-Daemon-and-CEC-Control) - CEC and daemon terms
- [Scheduler](Scheduler) - Scheduling terminology
- [Hardware Requirements](Hardware-Requirements) - Hardware terminology
- [Network & Remote Access](Network-and-Remote-Access) - Network terms
- [API Reference](API-Reference) - API concepts

---

**Contributing:**  
If you encounter a term not defined here, please open an issue on GitHub!

