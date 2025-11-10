# Architecture Overview

Understand how Glowworm's components fit together.

---

## Table of Contents

1. [High-Level Architecture](#high-level-architecture)
2. [Component Breakdown](#component-breakdown)
3. [Data Flow](#data-flow)
4. [Technology Stack](#technology-stack)
5. [Deployment Architecture](#deployment-architecture)

---

## High-Level Architecture

### System Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                     Admin Users                             │
│           (Web Browser - Desktop/Mobile)                    │
└──────────────────┬──────────────────────────────────────────┘
                   │ HTTP(S)
                   ↓
┌──────────────────────────────────────────────────────────────┐
│                   Frontend Container                         │
│         React + TypeScript + Vite (Port 3003)               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Admin Panel   │ Display Interface │ Service Worker  │   │
│  └─────────────────────────────────────────────────────┘   │
└──────────────────┬──────────────────────────────────────────┘
                   │ HTTP API / WebSocket
                   ↓
┌──────────────────────────────────────────────────────────────┐
│                   Backend Container                          │
│         Python FastAPI + SQLAlchemy (Port 8001)             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ REST API  │  WebSocket  │  Image Processing         │   │
│  └─────────────────────────────────────────────────────┘   │
└──────┬───────────────────────────────┬───────────────────────┘
       │                               │
       │                               ↓
       │                    ┌─────────────────────┐
       │                    │  Celery Container   │
       │                    │  Background Tasks   │
       │                    └──────────┬──────────┘
       │                               │
       ↓                               ↓
┌─────────────────┐           ┌──────────────────┐
│ MySQL Container │←─────────→│ Redis Container  │
│  Database       │           │  Task Queue      │
│  (Port 3306)    │           │  (Port 6379)     │
└─────────────────┘           └──────────────────┘
       │
       │ Stores
       ↓
┌─────────────────────────────────────────┐
│  Persistent Volumes                     │
│  - data/mysql (database files)          │
│  - data/uploads (image files)           │
└─────────────────────────────────────────┘
       ↑
       │ Serves Images
       ↓
┌──────────────────────────────────────────────────────────────┐
│              Display Devices (Raspberry Pi, Tablets)         │
│                Web Browser (Fullscreen Kiosk)                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Display UI  │  IndexedDB Cache  │  Service Worker   │   │
│  └─────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
       ↑ (Optional)
       │ CEC Commands
┌──────┴──────────────────────────────────────────────────────┐
│              Display Daemon (Raspberry Pi)                   │
│           Python Service + cec-utils (Systemd)               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Command Poller  │  CEC Controller  │  Status Reporter │ │
│  └─────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

---

## Component Breakdown

### Frontend Container

**Technology:** React + TypeScript + Vite

**Responsibilities:**
- Serve admin web interface
- Serve display device interface
- Proxy API requests to backend
- Serve static assets (JavaScript, CSS, images)
- Register Service Worker

**Port:** 3003 (configurable)

**Key Features:**
- Modern, responsive UI
- Real-time updates via WebSocket
- Mobile-friendly admin panel
- Fullscreen display mode

**Memory:** ~120MB typical

**CPU:** <5% typical

---

### Backend Container

**Technology:** Python + FastAPI + SQLAlchemy

**Responsibilities:**
- REST API endpoints
- Authentication and authorization
- Database operations (CRUD)
- Image upload processing
- WebSocket server (real-time updates)
- Device registration and management
- Scheduler evaluation trigger

**Port:** 8001 (configurable)

**Key Features:**
- Automatic API documentation (/docs)
- Type-safe request/response (Pydantic)
- Async request handling (concurrent connections)
- Session management
- Rate limiting

**Memory:** ~450MB typical

**CPU:** 5-15% typical, spikes during image processing

---

### MySQL Container

**Technology:** MySQL 8.0

**Responsibilities:**
- Store all application data
- User accounts and authentication
- Image metadata (filenames, EXIF, hashes)
- Playlists and sequences
- Display device registrations
- Schedules and execution history
- System settings

**Port:** 3306 (internal only, not exposed to host)

**Storage:**
- Database: ~100MB + 10KB per image metadata
- Persistent volume: `data/mysql/`

**Memory:** ~600MB typical

**CPU:** 5-10% typical

**Note:** Image files NOT stored in database (stored on disk in uploads/)

---

### Celery Container

**Technology:** Python + Celery

**Responsibilities:**
- Background task processing
- Thumbnail generation (on upload)
- Variant generation (resolution-specific)
- Scheduled action evaluation (every 60 seconds)
- Image optimization jobs
- Database maintenance tasks

**Broker:** Redis (message queue)

**Result Backend:** Redis (stores task results)

**Memory:** ~300MB typical

**CPU:** Variable (5-40% during processing)

**Task examples:**
- Generate thumbnail: 1-2 seconds per image
- Generate variant: 2-5 seconds per image
- Evaluate schedules: <1 second

---

### Redis Container

**Technology:** Redis 7 (in-memory data store)

**Responsibilities:**
- Message broker for Celery
- Task queue storage
- Task result storage
- (Future: Session storage, caching)

**Port:** 6379 (internal only)

**Memory:** ~50-100MB typical

**CPU:** <1% typical

**Persistence:** Optional (task queue can be ephemeral)

---

### Display Daemon (Optional)

**Technology:** Python + cec-utils + systemd

**Runs on:** Raspberry Pi display devices (not server)

**Responsibilities:**
- Poll backend for pending commands (every 30 seconds)
- Execute CEC commands (power on/off, input switching)
- Report daemon status to backend
- Handle command queue

**Configuration:** `/etc/glowworm/daemon.conf`

**Memory:** ~25MB typical

**CPU:** <1% typical

**Requires:** HDMI CEC-capable TV and direct HDMI connection

---

## Data Flow

### Image Upload Flow

```
1. Admin uploads image via web interface
   ↓
2. Frontend: File selected, POST to /api/images
   ↓
3. Backend receives multipart/form-data
   ↓
4. Calculate MD5 hash for duplicate detection
   ↓
5. Check database: hash already exists?
   - Yes: Return "duplicate" error
   - No: Continue
   ↓
6. Save file to uploads/ directory
   - Filename: MD5 hash + extension (e.g., a1b2c3.jpeg)
   ↓
7. Extract EXIF metadata (date, camera, GPS)
   ↓
8. Create database entry (images table)
   - Store: filename, dimensions, file_size, EXIF, hash
   ↓
9. Queue Celery task: Generate thumbnail
   ↓
10. Return success response to frontend
   ↓
11. Frontend updates UI (shows new image)
   ↓
12. Celery worker processes thumbnail in background
   ↓
13. (Optional) Queue variant generation if needed
```

**Total time:** 1-5 seconds depending on file size

---

### Playlist Display Flow

```
1. Display device loads: http://SERVER:3003/display
   ↓
2. Device registers (if first time)
   - POST /api/display-devices
   - Receives 4-character token
   ↓
3. Admin authorizes device
   - PUT /api/display-devices/{id}
   - Assigns playlist
   ↓
4. Device connects to WebSocket
   - ws://SERVER:3003/api/ws/device
   - Receives authorization notification
   ↓
5. Device fetches playlist
   - GET /api/playlists/{id}/smart?device_token=XXX
   - Receives optimized playlist for device resolution
   ↓
6. Device fetches image manifest
   - GET /api/playlists/{id}/images/manifest
   - Receives lightweight metadata (IDs, URLs, checksums)
   ↓
7. IndexedDB cache check
   - For each image: cached or not?
   - Validate checksums for cached images
   ↓
8. PreloadManager downloads missing images
   - Parallel downloads (3 concurrent)
   - Rate limited (5/second)
   - Stores in IndexedDB with metadata
   ↓
9. Slideshow starts
   - Initially uses network URLs
   - Switches to cached blob URLs as preload completes
   ↓
10. Service Worker serves images
   - Intercepts image requests
   - Checks IndexedDB first (cache-first)
   - Falls back to network if not cached
   ↓
11. Subsequent loads: All from cache (0ms load time!)
```

---

### Scheduled Playlist Change Flow

```
1. Admin creates schedule
   - POST /api/scheduler
   - Stored in database (scheduled_actions table)
   ↓
2. Celery beat triggers evaluation task
   - Runs every 60 seconds
   - Task: evaluate_schedules()
   ↓
3. Scheduler finds active schedules
   - Query database for matching time/day
   - Filter by enabled status
   - Resolve conflicts by priority
   ↓
4. Execute playlist change
   - Update device's assigned_playlist_id in database
   ↓
5. Send WebSocket message to device
   - Message type: 'playlist_update'
   - Payload: new playlist ID
   ↓
6. Device receives WebSocket message
   - Fetches new playlist
   - Fetches new manifest
   - Starts cache preload for new playlist
   - Switches slideshow to new playlist
   ↓
7. Transition complete (within 2-5 seconds)
```

**No page refresh needed!** Instant update via WebSocket.

---

### CEC Command Flow

```
1. Admin clicks "Power On" in admin panel
   ↓
2. Frontend: POST /api/device-daemon/commands
   ↓
3. Backend creates command in database
   - Table: device_commands
   - Fields: device_token, command, status='pending'
   ↓
4. Daemon polls backend (every 30 seconds)
   - GET /api/device-daemon/commands?device_token=XXX
   ↓
5. Daemon receives pending commands
   - Command: 'power_on'
   ↓
6. Daemon executes CEC command locally
   - Shell: echo 'on 0' | cec-client -s -d 1
   - Sends HDMI CEC signal to TV
   ↓
7. TV receives CEC command and powers on
   ↓
8. Daemon reports success to backend
   - PUT /api/device-daemon/commands/{id}
   - Update status: 'completed'
   ↓
9. Admin panel shows command completed (green checkmark)
```

**Total time:** 1-60 seconds (depends on poll interval)

---

## Technology Stack

### Frontend Stack

**Core Framework:**
- **React 18** - UI library
- **TypeScript** - Type-safe JavaScript
- **Vite** - Build tool and dev server

**UI Libraries:**
- **TailwindCSS** - Utility-first styling
- **Radix UI** - Accessible components
- **Lucide Icons** - Icon library

**State Management:**
- **React Context** - Global state
- **React Hooks** - Component state

**HTTP Client:**
- **Axios** - API requests with interceptors

**Real-Time:**
- **Native WebSocket** - Real-time updates

**Caching:**
- **IndexedDB** - Client-side image cache
- **Service Worker** - Cache-first serving

---

### Backend Stack

**Core Framework:**
- **FastAPI** - Modern Python web framework
- **Python 3.10+** - Programming language
- **Uvicorn** - ASGI server

**Database:**
- **SQLAlchemy** - ORM (Object-Relational Mapping)
- **Alembic** - Database migrations
- **MySQL 8.0** - Relational database

**Background Tasks:**
- **Celery** - Distributed task queue
- **Redis** - Message broker

**Image Processing:**
- **Pillow (PIL)** - Image manipulation
- **piexif** - EXIF extraction

**Authentication:**
- **passlib** - Password hashing (bcrypt)
- **python-jose** - JWT tokens (future)

**Utilities:**
- **python-multipart** - File upload handling
- **aiofiles** - Async file operations

---

### Infrastructure

**Containerization:**
- **Docker** - Container platform
- **Docker Compose** - Multi-container orchestration

**Networking:**
- **Docker Networks** - Container isolation
- **Nginx** - Reverse proxy (optional)

**Storage:**
- **Docker Volumes** - Persistent data
- **Host Filesystem** - Image uploads

**Process Management:**
- **systemd** - Daemon service management (on Pi)
- **Docker restart policies** - Container auto-restart

---

## Component Breakdown

### Frontend Architecture

**Directory Structure:**
```
frontend/
├── src/
│   ├── components/      # Reusable React components
│   ├── pages/           # Page-level components
│   ├── services/        # API clients, cache, utilities
│   ├── hooks/           # Custom React hooks
│   ├── types/           # TypeScript type definitions
│   ├── utils/           # Helper functions
│   └── App.tsx          # Main application component
├── public/
│   ├── service-worker.js   # Cache-first serving
│   └── manifest.json       # PWA manifest
└── package.json
```

---

**Key Components:**

**Admin Panel:**
- ImageManager - Upload and browse images
- PlaylistEditor - Create and edit playlists
- DisplayManager - Authorize and monitor devices
- SchedulerInterface - Create schedules

**Display Interface:**
- DisplayView - Main display component for Raspberry Pi
- FullscreenSlideshowOptimized - Slideshow engine
- KenBurnsPlus - Animation component
- SmartSlideshow - Admin preview component

**Services:**
- apiService - HTTP client for backend API
- ImageCacheService - IndexedDB operations
- PreloadManager - Intelligent download orchestration
- websocket - Real-time communication
- urlResolver - Dynamic URL resolution

---

### Backend Architecture

**Directory Structure:**
```
backend/
├── api/               # API endpoint routers
│   ├── auth.py        # Authentication endpoints
│   ├── images.py      # Image CRUD
│   ├── playlists.py   # Playlist CRUD
│   ├── display_devices.py   # Device management
│   ├── scheduler.py   # Schedule management
│   └── ...
├── models/            # Database models (SQLAlchemy)
│   ├── user.py
│   ├── image.py
│   ├── playlist.py
│   ├── display_device.py
│   └── ...
├── services/          # Business logic
│   ├── auth_service.py
│   ├── playlist_service.py
│   ├── image_processor.py
│   └── ...
├── utils/             # Helper functions
│   ├── middleware.py  # Auth middleware
│   ├── cookies.py     # Cookie management
│   └── ...
├── alembic/           # Database migrations
│   └── versions/      # Migration scripts
├── main.py            # FastAPI application
└── celery_worker.py   # Celery task definitions
```

---

**Key Services:**

**AuthService:**
- User login/logout
- Session management
- Password hashing and verification
- Token generation

**PlaylistService:**
- Playlist CRUD operations
- Image ordering and pairing
- Sequence management
- Variant generation coordination

**ImageProcessor:**
- Image upload handling
- EXIF extraction
- Thumbnail generation
- Format conversion (HEIC→JPEG)

**SchedulerService:**
- Schedule evaluation
- Conflict resolution
- Catch-up window logic
- Device notification

---

### Database Schema

**Key Tables:**

**users**
- id, username, password_hash, role, email
- Authentication and authorization

**images**
- id, filename, original_filename, width, height, file_size
- mime_type, file_hash (MD5), exif (JSON)
- album_id, playlist_id, uploaded_at
- Image metadata (files stored on disk, not in DB)

**playlists**
- id, name, slug, is_default
- sequence (JSON array of image IDs)
- computed_sequence (pairing structure)
- display_time_seconds, display_mode
- show_image_info, show_exif_date

**display_devices**
- id, device_token, device_name, device_identifier
- status (pending/authorized), playlist_id
- resolution, user_agent, last_seen

**scheduled_actions**
- id, name, schedule_type, days_of_week
- start_time, end_time, playlist_id
- device_ids (JSON), priority, enabled
- last_executed_at, catch_up_window_minutes

**device_commands** (daemon)
- id, device_token, command, status
- created_at, executed_at, result

**Relationships:**
- playlists → images (many-to-many via playlist_images)
- images → albums (many-to-one)
- display_devices → playlists (many-to-one)
- scheduled_actions → playlists (many-to-one)

---

### Daemon Architecture

**Running on:** Raspberry Pi display devices

**Components:**

**1. Command Poller:**
- Polls backend every 30 seconds
- GET /api/device-daemon/commands
- Retrieves pending commands

**2. CEC Controller:**
- Executes HDMI CEC commands
- Uses cec-client CLI tool
- Powers on/off TV, switches inputs

**3. Status Reporter:**
- Reports daemon health to backend
- POST /api/device-daemon/status
- Includes: uptime, CEC capabilities, errors

**Communication:**
- Outbound polling (no incoming connections)
- Token-based authentication
- Command queue in database
- Systemd service for reliability

---

## Data Flow

### Upload → Display Pipeline

```
Image Upload:
  Admin (browser)
    ↓ multipart/form-data
  Frontend (React)
    ↓ POST /api/images
  Backend (FastAPI)
    ↓ Save to disk, extract EXIF
  File System (uploads/)
    ↓
  Database (MySQL) stores metadata
    ↓
  Celery task queued (thumbnail generation)
    ↓
  Redis (task queue)
    ↓
  Celery worker processes
    ↓
  Thumbnail saved to disk
    ↓
  Database updated (processing_status='complete')

Image Display:
  Display device
    ↓ Fetch manifest
  Backend (optimized variant selection)
    ↓ Return metadata + URLs
  PreloadManager
    ↓ Parallel downloads
  Backend serves images
    ↓ /api/images/{id}/smart
  IndexedDB cache
    ↓ Store blobs
  Service Worker
    ↓ Intercept future requests
  Cached serving (0ms load time)
```

---

### Real-Time Update Pipeline

```
Admin makes change (e.g., assigns new playlist):
  Admin Panel (React)
    ↓ PUT /api/display-devices/12
  Backend API
    ↓ Update database
  Database (assigned_playlist_id = 2)
    ↓ Trigger WebSocket notification
  Backend WebSocket Handler
    ↓ Send message to connected devices
  Device WebSocket Client (browser)
    ↓ Receive: {type: 'playlist_update', playlist_id: 2}
  Display UI (React)
    ↓ Fetch new playlist
  Backend API
    ↓ Return playlist data
  Display UI
    ↓ Render new slideshow
  Result: Instant playlist change (no refresh)!
```

---

### Schedule Execution Pipeline

```
Celery Beat (every 60 seconds):
  Triggers: evaluate_schedules task
    ↓
  Celery Worker
    ↓ Query database for active schedules
  Database (scheduled_actions table)
    ↓ Return matching schedules (time/day match)
  Scheduler Service
    ↓ Resolve conflicts (priority)
    ↓ Find affected devices
  Database (display_devices table)
    ↓ Update assigned_playlist_id
  Database Write
    ↓ Send WebSocket notification
  WebSocket Server
    ↓ Notify connected devices
  Display Devices
    ↓ Receive update, fetch new playlist
  Result: Automated playlist change!
```

---

## Deployment Architecture

### Single-Host Deployment (Typical)

```
┌─────────────────────────────────────────────────────────┐
│              Single Server (Pi 5, NAS, Mini PC)         │
│                                                          │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐       │
│  │ Frontend   │  │ Backend    │  │ MySQL      │       │
│  │ (Port 3003)│  │ (Port 8001)│  │ (Internal) │       │
│  └────────────┘  └────────────┘  └────────────┘       │
│  ┌────────────┐  ┌────────────┐                        │
│  │ Celery     │  │ Redis      │                        │
│  │ (Internal) │  │ (Internal) │                        │
│  └────────────┘  └────────────┘                        │
│                                                          │
│  Docker Network: glowworm-network                       │
│                                                          │
│  Volumes: data/mysql, data/uploads                      │
└─────────────────────────────────────────────────────────┘
              ↕
         LAN Network
              ↕
  ┌────────────────────┐
  │ Display Devices    │
  │ (Raspberry Pi x3)  │
  └────────────────────┘
```

**Characteristics:**
- All containers on one host
- Simple to manage
- Good for home/small office
- Scales to ~10-20 displays

---

### Production Deployment (Advanced)

```
                Internet
                   ↕
            ┌──────────────┐
            │ Reverse Proxy│
            │ (Nginx + SSL)│
            └──────┬───────┘
                   ↕ HTTPS
         ┌─────────┴─────────┐
         │                   │
    ┌────▼────┐        ┌─────▼─────┐
    │Frontend │        │  Backend  │
    │Container│        │ Container │
    └─────────┘        └─────┬─────┘
                             │
                    ┌────────┴────────┐
                    │                 │
              ┌─────▼─────┐    ┌──────▼──────┐
              │   MySQL   │    │   Celery    │
              │ Container │    │  Container  │
              └───────────┘    └──────┬──────┘
                                      │
                               ┌──────▼──────┐
                               │    Redis    │
                               │  Container  │
                               └─────────────┘

                   VPN Tunnel (WireGuard)
                          ↕
              ┌─────────────────────┐
              │   Display Devices   │
              │  (Remote Locations) │
              └─────────────────────┘
```

**Characteristics:**
- HTTPS with SSL termination
- VPN for secure remote access
- Potentially distributed (backend on cloud, displays on-premise)
- Scales to 50+ displays

---

### Container Communication

**Internal Network:**

```yaml
networks:
  glowworm-network:
    driver: bridge
```

**Communication:**
- Frontend → Backend: `http://glowworm-backend:8001`
- Backend → MySQL: `mysql://glowworm-mysql:3306`
- Backend → Redis: `redis://glowworm-redis:6379`
- Celery → MySQL: Same database connection
- Celery → Redis: Same Redis connection

**DNS resolution:**
- Container names resolve to internal IPs
- No hard-coded IPs needed
- Docker handles service discovery

---

## Scaling Considerations

### Vertical Scaling (More Resources)

**Increase container resources:**

```yaml
services:
  backend:
    deploy:
      resources:
        limits:
          cpus: '4'      # Increase from 2
          memory: 4G     # Increase from 2G
```

**When needed:**
- 50,000+ images
- 50+ concurrent users
- 20+ active displays
- Frequent variant generation

---

### Horizontal Scaling (Multiple Instances)

**Not currently supported, but possible:**

**Load-balanced backends:**
```
┌─────────────┐
│ Load Balancer│
└──────┬──────┘
   ┌───┴────┬────────┬────────┐
   │        │        │        │
┌──▼──┐  ┌──▼──┐  ┌──▼──┐  ┌──▼──┐
│Back1│  │Back2│  │Back3│  │Back4│
└──┬──┘  └──┬──┘  └──┬──┘  └──┬──┘
   └───────┴────────┴────────┘
              │
         Shared MySQL
```

**Challenges:**
- Session sharing (requires Redis sessions)
- File upload coordination (shared storage needed)
- WebSocket sticky sessions
- Not needed for typical deployments (<100 displays)

---

## Technology Choices

### Why These Technologies?

**React:**
- ✅ Component-based (reusable UI)
- ✅ Large ecosystem
- ✅ Excellent performance
- ✅ TypeScript support

**FastAPI:**
- ✅ Modern Python framework
- ✅ Automatic API docs
- ✅ Type safety (Pydantic)
- ✅ Async support (high concurrency)
- ✅ Fast (comparable to Node.js)

**MySQL:**
- ✅ Reliable, proven
- ✅ Good performance
- ✅ Excellent tools
- ✅ Wide support

**Docker:**
- ✅ Consistent environments
- ✅ Easy deployment
- ✅ Isolation
- ✅ Resource management

**Celery:**
- ✅ Distributed task processing
- ✅ Reliable (retry, persistence)
- ✅ Scalable
- ✅ Python ecosystem

---

## Future Architecture Changes

### Planned Enhancements

**Microservices (Maybe):**
- Separate image processing service
- Dedicated cache service
- Independent scaling

**CDN Integration:**
- CloudFlare or similar
- Faster image delivery worldwide
- Reduced server load

**Message Queue Enhancement:**
- Replace polling with WebSocket for daemon
- Real-time command execution
- Bi-directional communication

**Distributed Caching:**
- Redis for server-side caching
- Reduce database queries
- Faster API responses

**Advanced Scheduling:**
- Dedicated scheduler service
- More complex scheduling logic
- Event-based triggers

---

## Summary

Glowworm's architecture:

**🏗️ Modular Design:**
- Separate frontend/backend concerns
- Independent containers (easy to update)
- Clear responsibilities per component
- Scalable architecture

**⚡ Performance-Focused:**
- Async operations (FastAPI, Celery)
- Client-side caching (IndexedDB)
- Hardware acceleration (GPU, CSS transforms)
- Optimized database queries

**🛡️ Reliable:**
- Container isolation (failures contained)
- Automatic restarts (Docker)
- Background tasks (doesn't block UI)
- Persistent queues (survives restarts)

**🔧 Maintainable:**
- Docker deployment (consistent environments)
- Database migrations (safe upgrades)
- Logging throughout
- Clear separation of concerns

**💡 Key Takeaway:**  
Modern, modular architecture designed for reliability and ease of deployment. Docker simplifies complex stack into simple `docker compose up`! 🚀

---

## Related Documentation

- **[Installation](Installation)** - Deploying the architecture
- **[Configuration](Configuration)** - Configuring components
- **[Performance & Optimization](Performance-and-Optimization)** - Tuning the stack
- **[Features Overview](Features-Overview)** - What each component enables

