# Welcome to Glowworm! 🐛

> **Transform any display into a stunning digital photo frame**

Glowworm is a modern, web-based digital photo display system designed to turn Raspberry Pi devices (or any computer) into beautiful, professional-quality digital photo frames. Showcase your memories with style, elegance, and reliability.

---

## 🎯 Why Glowworm?

**Built for Real-World Reliability**
- 99.9%+ image load success rate with intelligent caching
- Offline-capable with IndexedDB storage (10-12GB on Raspberry Pi)
- Automatic recovery from network interruptions
- No blank screens or broken image icons

**Professional Display Quality**
- Ken Burns effects with dual-image split-screen support
- Multiple artistic display modes (Soft Glow, Ambient Pulse, Dreamy Reveal)
- Smart image pairing for landscape photos
- Smooth transitions and animations optimized for Raspberry Pi

**Centralized Multi-Display Management**
- Manage unlimited displays from one web interface
- Real-time status monitoring and remote control
- Automatic playlist scheduling (workday vs. weekend, holidays)
- WebSocket-based instant updates

**Smart & Efficient**
- Automatic duplicate detection (no wasted storage)
- Resolution-aware image optimization per device
- Bandwidth-efficient delta updates
- EXIF metadata extraction and display

**Advanced Control** _(Optional)_
- HDMI CEC: Power displays on/off remotely
- HDMI input switching (Pi ↔ Fire TV ↔ Cable Box)
- Scheduled display actions (auto power-on Mon-Fri at 8 AM)
- Daemon system for background control

---

## 🚀 Quick Links

- **[Quick Start Guide](Quick-Start-Guide)** - Get running in 15 minutes
- **[Installation Guide](Installation)** - Detailed setup instructions
- **[User Guide](User-Guide)** - Day-to-day usage
- **[Features Overview](Features-Overview)** - What can Glowworm do?
- **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** - Common issues

---

## ✨ Key Features

### 📸 **Image Management**
- Upload photos via drag-and-drop web interface
- Automatic duplicate detection using MD5 hashing
- EXIF data extraction (date, camera, location)
- Support for JPEG, PNG, HEIC, MPO, GIF, WebP, AVIF
- Album organization with bulk operations

### 🎬 **Smart Playlists**
- Create custom playlists with drag-and-drop ordering
- Auto-sort by EXIF date or custom sequence
- Resolution-specific optimization (1080p, 2K, 4K variants)
- Per-playlist display modes and timing
- Intelligent landscape image pairing

### 🖥️ **Display Device Management**
- Simple 4-character code registration
- Remote browser refresh and cache clearing
- Automatic resolution detection
- Individual playlist assignment per device
- Real-time connection status monitoring

### ⏰ **Automated Scheduling**
- Schedule which playlists play at specific times
- Recurring schedules (daily, weekly patterns)
- Specific date schedules (holidays, events)
- Priority-based conflict resolution
- Persistent execution with catch-up (handles server downtime)

### 💾 **Image Cache System** _(New!)_
- Client-side IndexedDB caching for reliability
- Instant image loading after first cache (0ms load time)
- Automatic checksum-based cache invalidation
- Manual cache clearing via WebSocket
- Works offline once cached

### 🎛️ **HDMI CEC Control** _(Optional)_
- Power displays on/off remotely
- Switch HDMI inputs programmatically
- Automated schedules (turn on Mon-Fri at 8 AM)
- Works with most modern TVs and monitors

---

## 📹 See It In Action

[![Glowworm Display Demo](https://img.youtube.com/vi/REHHyqISQyo/0.jpg)](https://youtube.com/shorts/REHHyqISQyo)

[YouTube demo of a display device playing a slideshow](https://youtube.com/shorts/REHHyqISQyo)

---

## 💻 System Requirements

### **Minimum Requirements:**
- **Server/Backend:** Any Linux system with Docker (NAS, old PC, cloud VM)
- **Display Device:** Raspberry Pi 3B+ or any browser-capable device
- **Network:** Local network connectivity (LAN)
- **Storage:** 2GB+ for system, variable for images (500MB - 500GB+)

### **Recommended Setup:**
- **Server:** Raspberry Pi 5, Mini PC, or NAS with Docker support
- **Display:** Raspberry Pi 4 (4GB RAM) or Pi 5
- **Network:** Gigabit LAN for fast image transfers
- **Storage:** 50-100GB SSD for smooth operation

### **Optional (for CEC Control):**
- HDMI CEC-capable TV or monitor
- Raspberry Pi with direct HDMI connection

---

## 🛠️ Technology Stack

**Frontend:**
- React + TypeScript + Vite
- TailwindCSS for styling
- IndexedDB for client-side caching
- Service Worker for offline support

**Backend:**
- Python FastAPI (REST API)
- SQLAlchemy (ORM)
- MySQL database
- Celery + Redis (background tasks)

**Deployment:**
- Docker + Docker Compose
- Nginx reverse proxy (optional)
- Systemd daemon for CEC control (optional)

---

## 📦 What's Included

**Web Admin Interface:**
- Image upload and management
- Playlist creation and editing
- Display device authorization and control
- Scheduling system (playlists + device actions)
- User management and settings

**Display Mode:**
- Fullscreen slideshow with animations
- Automatic cache preloading
- Real-time WebSocket updates
- Offline playback capability
- EXIF overlay (optional)

**Optional Daemon:**
- HDMI CEC control service
- Background service for Raspberry Pi displays
- Remote power and input management
- Systemd integration for reliability

---

## 🌟 Perfect For

✅ **Home Users** - Turn old Pi into a beautiful family photo frame  
✅ **Photographers** - Showcase your portfolio on displays  
✅ **Artists** - Display your artwork in galleries or studios  
✅ **Businesses** - Digital signage for lobby displays  
✅ **Events** - Wedding photo displays, parties, memorials  
✅ **Museums** - Rotating exhibit displays  
✅ **Offices** - Team photo displays, company culture boards

---

## 📖 Documentation

**Getting Started:**
- [Quick Start Guide](Quick-Start-Guide) - 15-minute setup
- [Installation Guide](Installation) - Detailed instructions
- [Configuration](Configuration) - Customize your setup
- [User Guide](User-Guide) - How to use the system

**Features:**
- [Features Overview](Features-Overview) - All capabilities
- [Image Cache System](Image-Cache-System) - Reliability features
- [Display Daemon](Display-Daemon-and-CEC-Control) - HDMI CEC control
- [Scheduler](Scheduler) - Automated playlist and action scheduling
- [Display Modes](Display-Modes-Guide) - Animation styles

**Reference:**
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ) - Common issues
- [Hardware Requirements](Hardware-Requirements) - What you need
- [API Reference](API-Reference) - For power users
- [Changelog](Changelog) - Version history

---

## 🔗 Links

- **GitHub Repository:** [nstephens/glowworm](https://github.com/nstephens/glowworm)
- **Report Issues:** [GitHub Issues](https://github.com/nstephens/glowworm/issues)
- **Latest Release:** [Releases](https://github.com/nstephens/glowworm/releases)

---

## 📜 License

Glowworm is open-source software. Check the [LICENSE](https://github.com/nstephens/glowworm/blob/main/LICENSE) file for details.

---

## 🙏 Acknowledgments

Built with modern web technologies and designed for reliability, performance, and ease of use. Special thanks to the open-source community for the amazing tools that make this possible.

---

**Ready to get started?** → **[Quick Start Guide](Quick-Start-Guide)**
