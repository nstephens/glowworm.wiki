# Architecture Overview

Understand how Glowworm's components fit together.

---

## Table of Contents

1. [High-Level Architecture](#high-level-architecture)
2. [Component Details](#component-details)
3. [Data Flow](#data-flow)
4. [Technology Stack](#technology-stack)
5. [Communication Patterns](#communication-patterns)

---

## High-Level Architecture

### System Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                     Admin User (Browser)                     │
└────────────────────────┬────────────────────────────────────┘
                         │ HTTP/WebSocket
                         │
┌────────────────────────▼────────────────────────────────────┐
│                  Frontend Container                          │
│  React + Vite + TypeScript                                   │
│  - Admin Panel UI                                            │
│  - Display Client                                            │
│  - Service Worker (cache)                                    │
└────────────────────────┬────────────────────────────────────┘
                         │ HTTP (proxied)
                         │
┌────────────────────────▼────────────────────────────────────┐
│                   Backend Container                          │
│  Python + FastAPI + SQLAlchemy                               │
│  - REST API                                                  │
│  - Image Processing                                          │
│  - WebSocket Server                                          │
└─────┬────────────┬──────────────────────┬───────────────────┘
      │            │                      │
      │            │                      │
  ┌───▼────┐  ┌───▼────┐          ┌──────▼────────┐
  │ MySQL  │  │ Celery │          │Display Devices│
  │Database│  │ Worker │          │  (Browsers +  │
  │        │  │        │          │   Daemons)    │
  └────────┘  └───┬────┘          └───────────────┘
                  │
              ┌───▼────┐
              │ Redis  │
              │ Broker │
              └────────┘
```

---

### Component Responsibilities

**Frontend (Port 3003):**
- Serves web interface (admin + display)
- Proxies API requests to backend
- Manages client-side cache (IndexedDB)
- Handles WebSocket connections

**Backend (Port 8001):**
- REST API endpoints
- Business logic
- Image processing
- Database operations
- WebSocket server

**MySQL (Port 3306, internal):**
- Persistent data storage
- Image metadata
- Playlists, users, schedules

**Celery (Background Tasks):**
- Thumbnail generation
- Variant generation
- Schedule evaluation
- Daemon command processing

**Redis (Message Broker):**
- Task queue for Celery
- Inter-process communication

**Display Devices:**
- Browser-based slideshow clients
- Optional daemon for CEC control

---

## Component Details

### Frontend Container

**Technology:**
- React 18
- TypeScript
- Vite (build tool)
- TailwindCSS (styling)
- React Router (routing)

**Key Features:**
- Single Page Application (SPA)
- Code splitting (fast loading)
- Hot Module Replacement (development)
- Service Worker (offline support)

**Build Output:**
- Static files (HTML, CSS, JS)
- Served by Vite preview server
- Production-optimized bundles

---

### Backend Container

**Technology:**
- Python 3.10+
- FastAPI (web framework)
- SQLAlchemy (ORM)
- Alembic (migrations)
- Uvicorn (ASGI server)

**API Design:**
- RESTful endpoints
- JSON request/response
- OpenAPI/Swagger documentation
- Automatic validation (Pydantic)

**Key Services:**
- `ImageProcessor` - Upload, resize, convert
- `PlaylistService` - Playlist logic
- `CacheService` - Application-level caching
- `WebSocketManager` - Real-time connections

---

### Database Container

**MySQL 8.0:**
- Relational database
- ACID transactions
- Full-text search support
- JSON column support

**Key Tables:**
- `images` - Image metadata
- `playlists` - Playlist configurations
- `display_devices` - Display registrations
- `scheduled_playlists` - Playlist schedules
- `scheduled_actions` - Device action schedules
- `users` - Admin accounts
- `albums` - Image organization
- `playlist_variants` - Resolution-specific versions
- `device_commands` - Daemon command queue
- `device_daemon_status` - Daemon health tracking

---

### Celery Worker

**Background task processing:**

**Tasks:**
- `generate_thumbnail` - Create thumbnail images
- `generate_variants` - Create resolution-specific versions
- `evaluate_schedules` - Run every 60 seconds
- `process_daemon_commands` - Execute CEC commands
- `cleanup_old_data` - Periodic maintenance

**Execution:**
- Parallel processing (multiple workers)
- Retry logic for failed tasks
- Result storage in Redis
- Task prioritization

---

### Display Device Architecture

**Browser Client:**
```
┌─────────────────────────────────┐
│  DisplayView Component (React)  │
└────────┬────────────────────────┘
         │
    ┌────┴─────┐
    │          │
┌───▼───┐ ┌───▼──────┐
│Cache  │ │WebSocket │
│System │ │ Client   │
└───┬───┘ └───┬──────┘
    │          │
┌───▼──────────▼───┐
│ Service Worker   │
│ (Cache-First)    │
└──────────────────┘
```

**Optional Daemon (Raspberry Pi):**
```
┌──────────────────┐
│  Python Daemon   │
│  (Systemd)       │
└────┬─────────────┘
     │
 ┌───▼────┐
 │  CEC   │
 │ Client │
 └───┬────┘
     │ HDMI
 ┌───▼────┐
 │   TV   │
 └────────┘
```

---

## Data Flow

### Image Upload Flow

```
1. User drags photo into admin panel (browser)
   ↓
2. Frontend sends multipart POST to /api/images
   ↓
3. Backend receives file
   ├─→ Calculate MD5 hash (duplicate check)
   ├─→ Check if hash exists in database
   │   └─→ If yes: Return "duplicate" error
   ├─→ Save original file to uploads/
   ├─→ Extract EXIF metadata
   ├─→ Create database record
   ├─→ Queue Celery task: generate_thumbnail
   └─→ Queue Celery task: generate_variants
   ↓
4. Celery processes background tasks
   ├─→ Generate thumbnail (400×400, 85% quality)
   ├─→ Generate variants (resolution-specific versions)
   └─→ Update database with task status
   ↓
5. Frontend receives success response
   ↓
6. Admin panel shows uploaded image with thumbnail
```

**Time:**
- Upload: 2-5 seconds (depends on file size, network)
- Thumbnail generation: 1-2 seconds
- Variant generation: 5-10 seconds per resolution
- Total: 10-20 seconds until fully processed

---

### Playlist Display Flow

```
1. Display device opens /display endpoint
   ↓
2. Device registration/authorization
   ├─→ Generate random 4-char code
   ├─→ Create pending device record
   ├─→ Wait for admin authorization
   └─→ Receive token via WebSocket
   ↓
3. Display assigned playlist (via admin panel or schedule)
   ↓
4. Fetch playlist metadata
   ├─→ GET /api/playlists/{id}
   └─→ Receives: images list, sequence, settings
   ↓
5. Cache preload starts (background)
   ├─→ Fetch manifest (IDs, URLs, checksums)
   ├─→ Check IndexedDB for cached images
   ├─→ Download uncached images (parallel)
   └─→ Store in IndexedDB with metadata
   ↓
6. Slideshow starts immediately (uses network initially)
   ↓
7. As cache populates, switches to cached images
   ├─→ Service Worker intercepts requests
   ├─→ Serves from IndexedDB (instant)
   └─→ Zero network traffic
   ↓
8. WebSocket monitors for updates
   ├─→ Playlist changed → Refresh automatically
   ├─→ Command received → Execute (refresh, clear cache)
   └─→ Schedule triggered → Switch playlist
```

---

### Schedule Evaluation Flow

```
1. Celery beat scheduler triggers (every 60 seconds)
   ↓
2. Task: evaluate_schedules()
   ├─→ Get current timestamp
   ├─→ Query all enabled schedules
   ├─→ Check which schedules match current time
   ├─→ Resolve conflicts by priority (higher wins)
   └─→ Determine action to take
   ↓
3. For playlist schedules:
   ├─→ Update device's assigned_playlist_id in database
   ├─→ Send WebSocket message to device
   └─→ Device receives and switches playlist (instant)
   ↓
4. For device action schedules:
   ├─→ Create device_command record (pending)
   ├─→ Set catch-up deadline (scheduled_time + window)
   └─→ Daemon polls and executes
   ↓
5. Log execution
   ├─→ Update last_executed_at timestamp
   └─→ Prevent duplicate execution
```

---

### Cache Invalidation Flow

```
1. Admin uploads new version of image (same ID)
   ↓
2. File saved to disk with new MD5 hash
   ├─→ Database updated: file_hash = new_md5
   └─→ Checksum changed!
   ↓
3. Display fetches manifest (on next page load or schedule update)
   ├─→ GET /api/playlists/1/images/manifest
   └─→ Receives new checksum for image 665
   ↓
4. Preload Manager validates cache
   ├─→ For each image in manifest:
   │   ├─→ Get cached image from IndexedDB
   │   ├─→ Compare cached_checksum vs manifest_checksum
   │   └─→ If mismatch: Mark for re-download
   ↓
5. Invalidated image re-downloaded
   ├─→ Remove stale cache entry
   ├─→ Download new version from server
   ├─→ Store with new checksum
   └─→ Log: "Cache invalidation: Image 665 checksum mismatch"
   ↓
6. Display uses updated image
   └─→ Automatic, transparent, no admin intervention!
```

---

## Technology Stack

### Frontend Stack

**Core:**
- **React 18** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool & dev server
- **React Router** - Client-side routing

**Styling:**
- **TailwindCSS** - Utility-first CSS
- **shadcn/ui** - Component library
- **Radix UI** - Headless components

**State Management:**
- React Context API
- Local component state (useState)
- No Redux (not needed)

**Data Fetching:**
- Axios for HTTP requests
- Custom API service wrapper

**Real-Time:**
- WebSocket (native API)
- Custom WebSocket client wrapper

**Caching:**
- IndexedDB (native API)
- Custom ImageCacheService
- Service Worker (native API)

---

### Backend Stack

**Core:**
- **Python 3.10+** - Language
- **FastAPI** - Web framework
- **Uvicorn** - ASGI server
- **SQLAlchemy 2.0** - ORM
- **Alembic** - Database migrations

**Database:**
- **MySQL 8.0** - Relational database
- **PyMySQL** - MySQL driver

**Background Tasks:**
- **Celery** - Task queue
- **Redis** - Message broker

**Image Processing:**
- **Pillow (PIL)** - Image manipulation
- **ImageHash** - Perceptual hashing (future)

**Validation:**
- **Pydantic** - Data validation
- **FastAPI** integration (automatic)

---

### Infrastructure Stack

**Containerization:**
- **Docker** - Container runtime
- **Docker Compose** - Multi-container orchestration

**Web Servers:**
- **Uvicorn** - ASGI server (backend)
- **Vite** - Development server (frontend)

**Reverse Proxy (Optional):**
- **Nginx** - Traditional option
- **Nginx Proxy Manager** - GUI-based
- **Caddy** - Auto-SSL alternative
- **Traefik** - Cloud-native option

**Networking:**
- Docker networks (bridge mode)
- Internal communication via service names

---

### Display Device Stack

**Browser:**
- **Chromium** - Default on Raspberry Pi OS
- **Firefox, Safari, Edge** - Also supported
- Any modern browser works

**APIs Used:**
- **IndexedDB** - Local storage
- **Service Worker** - Cache-first serving
- **WebSocket** - Real-time updates
- **Fetch API** - HTTP requests

**Optional Daemon:**
- **Python 3.10+** - Language
- **cec-client** - HDMI CEC control
- **Systemd** - Service management
- **Requests** - HTTP client (API communication)

---

## Communication Patterns

### HTTP/REST

**Admin Panel ↔ Backend:**

```
Admin Panel                Backend
    │                         │
    ├─ POST /api/images ─────▶│
    │                         ├─ Process upload
    │                         ├─ Store in database
    │◀─── 200 OK with data ──┤
    │                         │
    ├─ GET /api/playlists ───▶│
    │                         ├─ Query database
    │◀─── 200 OK with data ──┤
```

**Frontend proxies** `/api/*` requests to backend internally.

---

### WebSocket

**Real-Time Updates:**

```
Backend WebSocket Server
         │
         ├─────────────┬─────────────┐
         │             │             │
    ┌────▼───┐    ┌───▼────┐   ┌───▼────┐
    │Admin UI│    │Display1│   │Display2│
    └────┬───┘    └───┬────┘   └───┬────┘
         │             │             │
         │             │             │
    Send command ──────┼─────────────┤
         │             │             │
         │        Execute      Execute
         │             │             │
         ◀─── Status ──┴─────────────┘
```

**Message types:**
- `playlist_update` - Playlist changed
- `command` - Execute command (refresh, etc.)
- `clear_cache` - Clear IndexedDB
- `device_registered` - New device pending
- `authorization_update` - Device authorized

---

### Background Tasks (Celery)

```
Backend API                Celery Worker
    │                           │
    ├─ Upload image            │
    ├─ Create DB record        │
    ├─ Queue task ────────────▶│
    │                           ├─ Generate thumbnail
    │                           ├─ Generate variants
    │                           ├─ Update database
    │◀─── Task complete ───────┤
```

**Task queue:**
- Backend queues tasks in Redis
- Celery worker picks up tasks
- Executes in parallel (if multiple workers)
- Updates database with results

---

### Daemon Communication

```
Display Device (Pi)         Backend API
    │                           │
    │                           │
┌───▼───────┐                  │
│  Browser  │                  │
│(Slideshow)│                  │
└───────────┘                  │
                                │
┌───────────┐                  │
│  Daemon   │                  │
│ (Systemd) │                  │
└───┬───────┘                  │
    │                           │
    ├─ Poll for commands ──────▶│
    │                           ├─ Check device_commands table
    │◀──── Pending command ────┤
    │                           │
    ├─ Execute CEC command      │
    │  (power on, input switch) │
    │                           │
    ├─ Report status ──────────▶│
    │                           ├─ Update command status
    │◀──── Acknowledged ────────┤
```

**Polling interval:** 30 seconds (configurable)

---

## Data Flow

### Upload to Display Flow

```
1. User uploads image (admin panel)
   ↓
2. Backend stores file
   ├─ uploads/originals/abc123.jpg
   ├─ Database metadata
   └─ Celery tasks queued
   ↓
3. Celery generates assets
   ├─ uploads/thumbnails/abc123.jpg (400×400)
   ├─ uploads/variants/portrait_2k/abc123.jpg (1080×1920)
   └─ uploads/variants/landscape_1080p/abc123.jpg (1920×1080)
   ↓
4. Admin adds image to playlist
   ├─ Updates playlist.sequence
   └─ Calculates computed_sequence (pairing)
   ↓
5. Admin assigns playlist to display
   ├─ Updates device.playlist_id
   └─ WebSocket: playlist_update message sent
   ↓
6. Display receives WebSocket message
   ├─ Fetches new playlist metadata
   └─ Starts cache preload
   ↓
7. Cache preload
   ├─ GET /api/playlists/1/images/manifest
   ├─ Downloads uncached images
   ├─ Stores in IndexedDB
   └─ Progress logged to console
   ↓
8. Slideshow displays images
   ├─ Service Worker intercepts requests
   ├─ Serves from IndexedDB (instant!)
   └─ Fallback to network if cache miss
```

---

### Schedule Execution Flow

```
Every 60 seconds:
   ↓
1. Celery Beat triggers evaluate_schedules task
   ↓
2. Celery worker executes task
   ├─ Get current time (server timezone)
   ├─ Query all enabled schedules
   ├─ Filter matching schedules (time + day)
   ├─ Resolve conflicts (highest priority wins)
   └─ Determine action
   ↓
3a. If playlist schedule:
    ├─ Update display_devices.playlist_id
    ├─ WebSocket broadcast to affected devices
    └─ Devices reload playlist immediately
    ↓
3b. If device action schedule:
    ├─ Create device_commands record (pending)
    ├─ Set catch-up deadline
    └─ Wait for daemon to poll
    ↓
4. Daemon polls (every 30s)
   ├─ GET /api/device-daemon/commands
   ├─ Retrieves pending commands
   ├─ Executes CEC command locally
   ├─ POST status update
   └─ Backend marks command completed
   ↓
5. Log execution
   ├─ Update schedule.last_executed_at
   └─ Prevent duplicate execution
```

---

## Technology Stack

### Frontend Technologies

**Build & Development:**
- **Vite 5** - Fast build tool, HMR
- **TypeScript 5** - Static typing
- **ESBuild** - Fast bundling
- **PostCSS** - CSS processing

**UI Framework:**
- **React 18** - Component library
- **React DOM** - Browser rendering
- **React Router 6** - Client routing

**Styling:**
- **TailwindCSS 3** - Utility CSS
- **shadcn/ui** - Pre-built components
- **Radix UI Primitives** - Accessible components
- **Lucide Icons** - Icon library

**HTTP Client:**
- **Axios** - Promise-based requests
- Custom API service wrapper

**WebSocket:**
- Native WebSocket API
- Custom client with auto-reconnect

**Storage:**
- IndexedDB (native API)
- Service Worker (native API)

---

### Backend Technologies

**Web Framework:**
- **FastAPI** - Modern async framework
- **Pydantic** - Data validation
- **Starlette** - ASGI toolkit
- **Uvicorn** - ASGI server

**Database:**
- **SQLAlchemy 2.0** - ORM
- **Alembic** - Migrations
- **PyMySQL** - MySQL driver
- **MySQL 8.0** - Database engine

**Background Jobs:**
- **Celery** - Distributed task queue
- **Redis** - Message broker
- **Kombu** - Messaging library

**Image Processing:**
- **Pillow (PIL)** - Image manipulation
- **ExifRead** - EXIF extraction
- **ImageHash** - Perceptual hashing (future)

**Utilities:**
- **python-dotenv** - Environment variables
- **requests** - HTTP client
- **websockets** - WebSocket server

---

### Infrastructure Technologies

**Containers:**
- **Docker 24+** - Containerization
- **Docker Compose 2+** - Multi-container orchestration

**Operating Systems:**
- **Raspberry Pi OS** - Raspberry Pi devices
- **Ubuntu Server** - Linux servers
- **Debian** - Alternative Linux

**Networking:**
- **Nginx** - Reverse proxy (optional)
- **Let's Encrypt** - SSL certificates
- **WireGuard** - VPN (optional)
- **UFW** - Firewall

**Monitoring:**
- **Systemd Journal** - Logging
- **Docker logs** - Container output

---

## Design Patterns

### Frontend Patterns

**Component Architecture:**
- Functional components (React Hooks)
- Custom hooks for reusable logic
- Context API for global state
- Composition over inheritance

**State Management:**
- Local state (useState) for component-specific
- Context for shared state (auth, settings)
- No global store (Redux not needed)

**Code Organization:**
```
frontend/src/
├── components/     # Reusable UI components
├── pages/          # Route components
├── services/       # API clients, cache service
├── hooks/          # Custom React hooks
├── types/          # TypeScript interfaces
└── utils/          # Helper functions
```

---

### Backend Patterns

**API Design:**
- RESTful resource-based URLs
- CRUD operations (Create, Read, Update, Delete)
- HTTP method semantics (GET, POST, PUT, DELETE)
- Consistent response formats

**Service Layer:**
```
API Endpoint (playlists.py)
      ↓
Service (PlaylistService)
      ↓
Model (Playlist, Image)
      ↓
Database (SQLAlchemy ORM)
```

**Dependency Injection:**
- FastAPI's Depends() for services
- Database session injection
- Authentication dependency

**Code Organization:**
```
backend/
├── api/           # API endpoints (routes)
├── models/        # SQLAlchemy models
├── services/      # Business logic
├── schemas/       # Pydantic validation
└── utils/         # Helper functions
```

---

## Scalability Considerations

### Horizontal Scaling

**Current limitations:**
- Single backend instance (no load balancing yet)
- Single MySQL instance (no replication)
- Single Celery worker (can add more)

**To scale horizontally (future):**
- Multiple backend instances behind load balancer
- MySQL replication (read replicas)
- Multiple Celery workers
- Redis Sentinel (high availability)

---

### Vertical Scaling

**Easier and currently supported:**

**Server:**
- Add more RAM (8GB → 16GB → 32GB)
- Add more CPU cores (2 → 4 → 8)
- Use faster storage (HDD → SSD → NVMe)

**Database:**
- Increase `innodb_buffer_pool_size`
- Add more connections (`max_connections`)
- Use faster disk

**Celery:**
- Add more worker processes (`--concurrency=8`)
- Use more powerful server

---

### Current Capacity

**Tested limits:**
- **Images:** 100,000+ (no issues)
- **Playlists:** 1,000+ (no issues)
- **Displays:** 20+ simultaneous (smooth)
- **Concurrent uploads:** 10+ (parallel processing)
- **Concurrent users:** 50+ admin users

**Bottlenecks:**
- Disk I/O (use SSD)
- Network bandwidth (use Gigabit)
- Database queries (add indexes for very large libraries)

---

## Summary

Glowworm is optimized for:

**🎯 Raspberry Pi:**
- GPU-accelerated animations
- Efficient memory usage
- Low power consumption
- Quality experience even on Pi 3

**💾 Storage:**
- Efficient image storage (variants, compression)
- IndexedDB caching (10-12GB on Pi)
- Automatic cleanup (LRU eviction)

**🌐 Network:**
- Bandwidth-efficient (cache-first)
- Delta updates (only changed images)
- Variant optimization (70% savings)

**⚡ Performance:**
- Fast admin panel (<2s loads)
- Instant slideshow (after cache)
- Smooth animations (60 FPS target)

**💡 Quick Wins:**
- Generate variants (biggest bandwidth savings)
- Use 1080p resolution on Pi 4 (biggest performance boost)
- Use SSD storage (biggest I/O improvement)
- Enable cache (automatic, verify working)

---

## Related Documentation

- **[Hardware Requirements](Hardware-Requirements)** - Choosing performant hardware
- **[Configuration](Configuration)** - Performance settings
- **[Display Modes](Display-Modes-Guide)** - Mode performance comparison
- **[Image Cache](Image-Cache-System)** - Cache performance
- **[Troubleshooting](Troubleshooting-and-FAQ)** - Performance issues

**Optimize for your needs!** ⚡🎯
