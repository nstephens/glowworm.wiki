# Quick Start Guide

> **Get Glowworm running in 15 minutes or less!**

This guide gets you from zero to a working slideshow as quickly as possible. For detailed explanations, see the [Installation Guide](Installation).

---

## ✅ Prerequisites

Before starting, make sure you have:

- [ ] **Docker installed** - [Get Docker](https://docs.docker.com/get-docker/)
- [ ] **Docker Compose installed** - Usually included with Docker Desktop
- [ ] **Linux, macOS, or Windows** - Any OS that runs Docker
- [ ] **Network access** - For pulling Docker images
- [ ] **Some photos** - Ready to upload (JPEG, PNG, HEIC, etc.)

**Optional:**
- [ ] **Raspberry Pi** - For display device (any browser works though!)
- [ ] **20+ minutes** - For initial Docker image download (one-time)

---

## 🚀 Three-Step Setup

### **Step 1: Run the Quick Start Script**

```bash
# Download and run the automated setup script
curl -sS https://raw.githubusercontent.com/nstephens/glowworm/main/quick-start.sh | bash
```

**What this does:**
1. ✅ Checks Docker is installed
2. ✅ Downloads required configuration files
3. ✅ Generates secure passwords automatically
4. ✅ Creates data directories
5. ✅ Launches Docker containers
6. ✅ Initializes database

**Wait for:** "🎉 Glowworm is running!" message (3-5 minutes first time)

> **💡 Tip:** On slow connections, Docker image download may take 20+ minutes. Be patient!

---

### **Step 2: Access Web Interface & Create Admin**

**Open your browser:**
```
http://localhost:3003
```

**Or from another device on your network:**
```
http://YOUR_SERVER_IP:3003
```

> **💡 Find your server IP:** Run `hostname -I` on your server

**Create Admin Account:**
1. Click **"Complete Setup"**
2. Enter your admin username and password
3. Click **"Create Admin Account"**
4. ✅ You're in!

---

### **Step 3: Upload Images & Start Slideshow**

**Upload Your Photos:**
1. Navigate to **"Images"** in the menu
2. Click **"Upload Images"** button
3. Drag and drop photos (or click to browse)
4. Wait for upload to complete
5. ✅ Images appear in your library

**Create Your First Playlist:**
1. Navigate to **"Playlists"** in the menu
2. Click **"Create Playlist"**
3. Enter a name (e.g., "Family Photos")
4. Click **"Add Images"**
5. Select images from your library
6. Click **"Save Playlist"**
7. ✅ Playlist created!

**Register a Display Device:**
1. Open a new browser tab (or use Raspberry Pi browser)
2. Navigate to: `http://YOUR_SERVER_IP:3003/display`
3. Note the **4-character code** shown (e.g., "A7B3")
4. Return to admin panel → **"Displays"**
5. Find your device in the "Pending Devices" list
6. Click **"Authorize"**
7. Assign your playlist
8. ✅ Slideshow starts automatically on the display!

---

## 🎉 Success! Now What?

Your slideshow should now be running! Here's what you can do next:

### **Immediate Next Steps:**
- ✅ Upload more photos
- ✅ Create additional playlists
- ✅ Try different [Display Modes](Display-Modes-Guide) (Ken Burns+, Soft Glow, etc.)
- ✅ Adjust display time per image (default: 30 seconds)

### **Learn More:**
- **[User Guide](User-Guide)** - Day-to-day operations
- **[Features Overview](Features-Overview)** - Explore all capabilities
- **[Configuration](Configuration)** - Customize your setup
- **[Scheduler](Scheduler)** - Automate playlist changes

### **Advanced Features:**
- **[Image Cache System](Image-Cache-System)** - 99.9%+ reliability
- **[Display Daemon](Display-Daemon-and-CEC-Control)** - HDMI CEC control
- **[Remote Access](Network-and-Remote-Access)** - Access from anywhere

---

## 🔧 Quick Troubleshooting

### **"I can't access http://localhost:3003"**

**Try:**
1. Check containers are running: `docker compose ps`
2. Wait 1-2 minutes for startup to complete
3. Try your server's IP instead: `http://YOUR_SERVER_IP:3003`
4. Check firewall isn't blocking port 3003

### **"Display device shows 'Waiting for authorization'"**

**Solution:**
1. Go to admin panel → **"Displays"**
2. Look for device in **"Pending Devices"** section
3. Click **"Authorize"**
4. Assign a playlist
5. Slideshow should start within seconds

### **"Images won't upload"**

**Check:**
1. File format supported? (JPEG, PNG, HEIC, GIF, WebP, AVIF)
2. File size reasonable? (<20MB per image recommended)
3. Browser console for errors (F12)
4. Container logs: `docker compose logs backend`

### **"Slideshow not starting"**

**Verify:**
1. Display is authorized (admin panel shows "Authorized")
2. Playlist is assigned to display
3. Playlist has images in it
4. Browser console (F12) for errors

---

## 🆘 Need More Help?

- **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** - Comprehensive problem solving
- **[Installation Guide](Installation)** - Detailed setup instructions
- **[GitHub Issues](https://github.com/nstephens/glowworm/issues)** - Report bugs or ask questions

---

## 📋 What Just Happened?

Behind the scenes, the quick-start script:

1. **Downloaded** Docker Compose configuration
2. **Generated** secure passwords for database and app
3. **Created** persistent data directories (`data/mysql`, `data/uploads`)
4. **Launched** 4 containers:
   - `glowworm-frontend` - React web interface (port 3003)
   - `glowworm-backend` - Python API server (port 8001)
   - `glowworm-mysql` - Database (port 3306, internal only)
   - `glowworm-celery` - Background tasks (internal only)
5. **Initialized** the database schema
6. **Started** the Celery worker for background processing

---

## 💡 Tips for Best Results

**Image Quality:**
- Upload high-resolution photos (1080p minimum recommended)
- Original formats (RAW, HEIC) are automatically converted
- System generates optimized variants per display resolution

**Performance:**
- Use Raspberry Pi 4 (4GB+) or Pi 5 for best display performance
- Enable GPU memory allocation on Pi (`gpu_mem=128` in `/boot/firmware/config.txt`)
- Use 1080p display resolution for smoothest animations on Pi 4

**Reliability:**
- After first playlist load, images are cached locally on display
- Displays work offline after initial cache population
- Network interruptions won't cause blank screens

**Organization:**
- Create separate playlists for different occasions (holidays, seasons, events)
- Use albums to organize images by theme before adding to playlists
- Schedule different playlists for different times of day

---

## 🎬 Next: Learn the Interface

Now that Glowworm is running, check out the **[User Guide](User-Guide)** to learn how to:
- Navigate the admin panel
- Manage your image library
- Create and edit playlists
- Configure display settings
- Use the scheduler
- Monitor your displays

**Happy showcasing! 📸✨**

