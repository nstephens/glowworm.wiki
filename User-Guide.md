# User Guide

Learn how to use Glowworm for day-to-day photo display management.

---

## Table of Contents

1. [Admin Panel Navigation](#admin-panel-navigation)
2. [Managing Images](#managing-images)
3. [Creating Playlists](#creating-playlists)
4. [Managing Displays](#managing-displays)
5. [Using the Scheduler](#using-the-scheduler)
6. [System Settings](#system-settings)

---

## Admin Panel Navigation

Access the admin panel at: `http://YOUR_SERVER_IP:3003`

### Main Menu

**Dashboard** 📊
- Quick overview of system status
- Recent activity
- Shortcuts to common tasks

**Images** 📸
- Upload and manage your photo library
- Create and manage albums
- View image details and EXIF data
- Bulk operations (download, delete, move)

**Playlists** 🎬
- Create and edit playlists
- Drag-and-drop image ordering
- Configure display modes and timing
- Preview playlists

**Displays** 🖥️
- Authorize new display devices
- Monitor connection status
- Assign playlists to devices
- Remote control (refresh, cache clear)
- Optional: HDMI CEC controls

**Scheduler** ⏰
- **Playlists:** Schedule which playlists play when
- **Device Actions:** Schedule display power and input changes

**System** ⚙️
- System settings and configuration
- User management
- Database settings
- Display resolution variants

---

## Managing Images

### Uploading Images

**Step-by-Step:**

1. **Navigate to Images page**
   - Click **"Images"** in the main menu

2. **Click "Upload Images" button**
   - Large button at the top of the page

3. **Select images**
   - **Drag and drop** files into the upload area, OR
   - **Click** the upload area to browse and select files

4. **Monitor upload progress**
   - Progress bar shows upload status
   - Multiple images upload in parallel
   - Green checkmarks appear when complete

5. **Images appear in library**
   - Automatically added to main gallery
   - Thumbnails generated automatically
   - EXIF data extracted

**Supported Formats:**
- ✅ JPEG (.jpg, .jpeg)
- ✅ PNG (.png)
- ✅ HEIC (.heic) - iPhone photos
- ✅ MPO (.mpo) - 3D/stereoscopic photos
- ✅ GIF (.gif)
- ✅ WebP (.webp)
- ✅ AVIF (.avif)

**Automatic Processing:**
- **Duplicate Detection:** MD5 hash checking prevents duplicate uploads
- **Thumbnail Generation:** Small preview images created
- **Variant Generation:** Resolution-specific versions for different displays
- **EXIF Extraction:** Date, camera, location metadata extracted
- **Format Conversion:** HEIC/MPO automatically converted to JPEG

---

### Managing Albums

**Create Album:**
1. Click **"Create Album"** button
2. Enter album name (e.g., "Vacation 2025")
3. Click **"Save"**
4. ✅ Album created!

**Add Images to Album:**
1. Select images using checkboxes
2. Click **"Move to Album"** button
3. Select target album
4. ✅ Images moved!

**Rename Album:**
1. Click pencil icon next to album name
2. Enter new name
3. Click checkmark
4. ✅ Album renamed!

**Delete Album:**
1. Click trash icon next to album name
2. Confirm deletion
3. **Note:** Images are NOT deleted, only album structure

---

### Bulk Operations

**Select Multiple Images:**
- Click checkbox on each image, OR
- Click **"Select All"** for current view

**Available Operations:**
- **Download as ZIP** - Download selected images
- **Move to Album** - Organize into albums
- **Delete** - Permanently remove images
- **Add to Playlist** - Quickly add to existing playlist

---

### Viewing Image Details

**Click on any image** to view:
- Full-size preview
- Filename and original filename
- Dimensions (width × height)
- File size
- MIME type
- Upload date
- **EXIF Data** (if available):
  - Date taken
  - Camera make and model
  - GPS location
  - Exposure settings

---

## Creating Playlists

### Create a New Playlist

**Step-by-Step:**

1. **Navigate to Playlists**
   - Click **"Playlists"** in main menu

2. **Click "Create Playlist"**
   - Big button at top of page

3. **Enter playlist details:**
   - **Name:** Descriptive name (e.g., "Summer Vacation")
   - **Slug:** Auto-generated URL-friendly name
   - **Display Time:** Seconds per image (default: 30)
   - **Display Mode:** Animation style (see below)

4. **Click "Save"**
   - Automatically redirects to "Add Images" page

5. **Add images:**
   - Select images from your library
   - Click **"Add to Playlist"**
   - Images appear in playlist

6. **✅ Playlist created!**

---

### Display Modes

Choose how images transition and display:

**Default** - Simple fade transitions
- Best for: Beginners, maximum compatibility
- Performance: Excellent on all devices

**Ken Burns Plus** - Gentle zoom/pan with dual-image split
- Best for: Professional presentations, modern look
- Performance: Good on Pi 4+, excellent on Pi 5
- Special: Automatically pairs landscape images side-by-side

**Soft Glow** - Subtle luminosity transitions
- Best for: Calming displays, bedrooms
- Performance: Good on all devices

**Ambient Pulse** - Breathing light effect
- Best for: Ambient displays, public spaces
- Performance: Good on all devices

**Dreamy Reveal** - Elegant fade-in animations
- Best for: Artistic presentations
- Performance: Good on all devices

**Stacked Reveal** - Synchronized dual-image transitions
- Best for: Gallery displays, high-impact presentations
- Performance: Best on Pi 5

> **💡 Tip:** Try different modes! You can change anytime without recreating the playlist.

---

### Organizing Playlist Images

**Automatic Ordering:**
- **Auto-Sort by Date:** Click **"Auto-Sort"** button
- Images ordered by EXIF date (oldest to newest)
- Perfect for chronological storytelling

**Manual Ordering:**
- **Drag and Drop:** Click and drag images to reorder
- **Visual Indicators:** Landscape pairs shown with brackets `[ ]`
- **Live Preview:** See pairing in real-time

**Smart Pairing:**
- System automatically detects consecutive landscape images
- Pairs them for split-screen display (Ken Burns Plus mode)
- Portrait images shown full-screen
- Green brackets `[ ]` indicate paired images

---

### Editing Playlists

**Add More Images:**
1. Open playlist
2. Click **"Add Images"**
3. Select from library
4. ✅ Added!

**Remove Images:**
1. Click **"Edit"** on playlist
2. Click **"X"** on images to remove
3. Click **"Save"**
4. ✅ Removed!

**Change Settings:**
1. Click **"Edit"** on playlist
2. Modify name, display time, or mode
3. Click **"Save"**
4. **Displays update automatically** via WebSocket

---

### Display Options

**Show Image Info Overlay:**
- Toggle: Shows filename and dimensions on display
- Best for: QA checking, troubleshooting
- Performance impact: Minimal

**Show EXIF Date:**
- Toggle: Shows photo date in lower-right corner
- Best for: Historical/timeline presentations
- Appears as: "July 4, 2024"

---

## Managing Displays

### Authorizing a New Display

**On the Display Device:**
1. Open browser to: `http://YOUR_SERVER_IP:3003/display`
2. **Note the 4-character code** shown on screen (e.g., "K7M2")
3. Leave browser open

**In Admin Panel:**
1. Navigate to **"Displays"** page
2. Look for device in **"Pending Devices"** section
3. You'll see:
   - Device token (matches code on screen)
   - Browser user agent
   - Screen resolution
   - Connection time
4. Click **"Authorize"** button
5. **Give device a name** (e.g., "Living Room Display")
6. **Assign a playlist**
7. Click **"Save"**

**Result:**
- ✅ Display immediately shows "Authorized" message
- ✅ Slideshow starts within 2-3 seconds
- ✅ Images begin caching to IndexedDB

---

### Managing Authorized Displays

**View Display Status:**
- **Green dot** = Connected and healthy
- **Yellow dot** = Connected but warning
- **Red dot** = Disconnected
- **Gray dot** = Offline

**Assign Playlist:**
1. Find display in list
2. Click **"Change Playlist"** dropdown
3. Select playlist
4. ✅ Display updates within seconds via WebSocket

**Remote Commands:**
- **Refresh Browser:** Force browser reload on display
- **Clear Cache:** Clear IndexedDB cache (forces re-download)

**Device Information:**
- Device name (editable)
- Device token
- Last seen timestamp
- Assigned playlist
- Screen resolution
- Browser info

---

### Deauthorizing a Display

**Temporarily:**
1. Change status to **"Pending"**
2. Display stops showing slideshow
3. Shows "Waiting for authorization" screen
4. Can re-authorize later without losing settings

**Permanently:**
1. Click **"Delete"** button
2. Confirm deletion
3. Display loses authorization permanently
4. Must re-register if you want to use again

---

### Display Device Controls (Optional - Requires Daemon)

If you've installed the display daemon on a Raspberry Pi, you'll see additional controls:

**Power Controls:**
- 🔌 **Power On** - Turn display on via HDMI CEC
- ⏸️ **Power Off** - Turn display off via HDMI CEC

**Input Switching:**
- 📺 **Switch to Glowworm** - Switch HDMI input to Raspberry Pi
- 🎮 **Other Inputs** - Switch to other HDMI devices (if detected)

**Daemon Status:**
- ✅ Green: Daemon connected and healthy
- ⏱️ Yellow: Connection issues or commands pending
- ❌ Red: Daemon offline or not installed

> **See:** [Display Daemon Installation](Display-Daemon-and-CEC-Control) for setup instructions

---

## Using the Scheduler

The scheduler automates playlist changes and display actions.

### Playlist Scheduling

**Create a Schedule:**

1. **Navigate to Scheduler → Playlists**

2. **Click "Create Schedule"**

3. **Choose Schedule Type:**
   - **Recurring:** Daily pattern (Mon-Fri, weekends, etc.)
   - **Specific Date:** One-time or annual event

4. **Configure Schedule:**
   
   **For Recurring:**
   - Select days of week (Mon, Tue, Wed, etc.)
   - Set start time (24-hour format)
   - Set end time (optional - until midnight if not set)
   
   **For Specific Date:**
   - Select date from calendar
   - Set start time
   - Set end time (optional)
   - Toggle "Recurring annually" for annual events (birthdays, holidays)

5. **Select Devices:**
   - Choose which display(s) this schedule applies to
   - Can select multiple devices
   - Or select "All Devices"

6. **Select Playlist:**
   - Choose which playlist to show during this time

7. **Set Priority** (if schedules overlap):
   - Higher number = higher priority
   - Conflicts resolved by priority level

8. **Click "Save"**
   - ✅ Schedule created and active!

---

### Schedule Examples

**Example 1: Workday Schedule**
```
Name: "Workweek Family Photos"
Type: Recurring
Days: Mon, Tue, Wed, Thu, Fri
Time: 08:00 - 18:00
Playlist: "Family Photos"
Devices: "Living Room Display"
Priority: 1
```

**Example 2: Weekend Schedule**
```
Name: "Weekend Adventures"
Type: Recurring
Days: Sat, Sun
Time: 00:00 - 23:59
Playlist: "Travel & Adventures"
Devices: "Living Room Display"
Priority: 1
```

**Example 3: Holiday Schedule**
```
Name: "Christmas Photos"
Type: Specific Date
Date: December 25
Recurring: Annually
Playlist: "Christmas Memories"
Devices: All Devices
Priority: 10  (Higher priority overrides regular schedules)
```

---

### Device Action Scheduling

**Schedule Display Power and Input Changes:**

1. **Navigate to Scheduler → Device Actions**

2. **Click "Create Action Schedule"**

3. **Choose Action Type:**
   - **Power On** - Turn display on
   - **Power Off** - Turn display off
   - **Switch Input** - Change HDMI input

4. **Configure Schedule:**
   - Same as playlist schedules (recurring or specific date)
   - Set time and days

5. **Select Devices:**
   - Which displays to control
   - Requires daemon installation

6. **Set Catch-Up Window:**
   - Default: 10 minutes
   - If server was offline when action was scheduled, how long after restart should we still execute it?
   - Prevents displays powering on at 3 AM because server was down at 8 AM

---

### Managing Schedules

**Enable/Disable:**
- Toggle switch next to schedule name
- Temporarily disables without deleting
- Useful for seasonal schedules

**Edit Schedule:**
- Click pencil icon
- Modify settings
- Click "Save"
- Changes take effect immediately

**Delete Schedule:**
- Click trash icon
- Confirm deletion
- Cannot be undone

**View Next Scheduled Action:**
- Displayed under each schedule
- Shows when it will next trigger
- Helpful for verification

---

## System Settings

Navigate to: **Admin → System**

### General Settings

**Server Base URL:**
- Must match your actual server address
- Example: `http://192.168.1.100:8001`
- Affects how displays connect to backend

**Default Display Time:**
- How long each image shows (seconds)
- Default: 30 seconds
- Can be overridden per-playlist

**Upload Directory:**
- Where images are stored on disk
- Default: `uploads/`
- **Don't change** unless you know what you're doing

---

### Display Resolution Management

**Auto-Detected Resolutions:**
- System detects display resolutions automatically
- When new resolution detected, shows prompt to generate variant

**Generate Variants:**
1. Go to **System → Displays**
2. Click **"Generate Variants"** for detected resolutions
3. System creates optimized versions of all playlists
4. Improves performance and quality for specific resolutions

**Supported Variants:**
- Portrait 2K (1080×1920)
- Portrait 4K (2160×3840)
- Landscape 1080p (1920×1080)
- Landscape 2K (2560×1440)
- Custom (any other resolution)

---

### User Management

**Create Additional Admin:**
1. Navigate to **System → Users**
2. Click **"Create User"**
3. Enter username and password
4. Select role: **Admin**
5. ✅ New admin can log in

**Change Password:**
1. Navigate to **System → Users**
2. Click **"Change Password"** for your user
3. Enter current and new password
4. ✅ Password updated!

**Delete User:**
1. Navigate to **System → Users**
2. Click **"Delete"** next to user
3. Confirm deletion
4. **Note:** Cannot delete yourself or last super_admin

---

## Common Workflows

### Workflow 1: Add New Photos to Existing Playlist

```
1. Upload images → Images page
2. Select newly uploaded images (checkboxes)
3. Click "Add to Playlist" button
4. Select target playlist
5. ✅ Images added!
6. Displays update automatically via WebSocket
```

---

### Workflow 2: Create Seasonal Playlist with Schedule

```
1. Create playlist: "Summer Vacation 2025"
2. Add vacation photos
3. Set display mode: "Ken Burns Plus"
4. Navigate to Scheduler → Playlists
5. Create schedule:
   - Name: "Summer Memories"
   - Type: Specific Date
   - Date: June 1, 2025
   - End: August 31, 2025
   - Playlist: "Summer Vacation 2025"
   - Devices: All
   - Priority: 5
6. ✅ Playlist will automatically play June 1-Aug 31!
```

---

### Workflow 3: Power Display On/Off Automatically

**Requires:** [Display Daemon](Display-Daemon-and-CEC-Control) installed on Raspberry Pi

```
1. Navigate to Scheduler → Device Actions

2. Create "Power On" schedule:
   - Action: Power On
   - Days: Mon-Fri
   - Time: 08:00
   - Devices: "Office Display"

3. Create "Power Off" schedule:
   - Action: Power Off
   - Days: Mon-Fri
   - Time: 18:00
   - Devices: "Office Display"

4. ✅ Display automatically powers on at 8 AM, off at 6 PM (Mon-Fri)!
```

---

### Workflow 4: Refresh Display Cache

```
1. Navigate to Displays page
2. Find target display
3. Click "Clear Cache" button
4. ✅ Display clears IndexedDB
5. ✅ Re-downloads all images for playlist
6. Use when: Images updated on server, cache corruption suspected
```

---

## Tips & Best Practices

### Image Organization

**Use Albums Effectively:**
- Create albums by event, date, or theme
- Makes playlist creation easier
- Easier to find specific images later

**Naming Conventions:**
- Use descriptive playlist names ("Family Reunion 2025" not "Playlist 1")
- Include year or season for clarity
- Use emojis in names for visual distinction (optional)

---

### Playlist Management

**Display Time Recommendations:**
- **Portraits:** 20-30 seconds (more detail to view)
- **Landscapes:** 15-25 seconds (faster processing)
- **Action shots:** 10-15 seconds (high energy)
- **Scenic/artistic:** 30-45 seconds (allow appreciation)

**Image Count:**
- **Minimum:** 10 images (prevents repetition)
- **Recommended:** 50-200 images (good variety)
- **Maximum:** Unlimited (10,000+ tested)
- **Cache Impact:** 88 images ≈ 380MB cached on display

**Ordering:**
- Use **Auto-Sort** for chronological stories
- Use **Manual Ordering** for curated experiences
- Mix portrait and landscape for visual variety
- Pair landscapes for split-screen impact (Ken Burns+ mode)

---

### Display Device Best Practices

**Naming:**
- Use location-based names ("Kitchen Display", "Office Lobby")
- Or room names ("Living Room", "Bedroom")
- Helps when managing multiple devices

**Playlist Assignment:**
- Different playlists per room/location
- Use scheduler for automatic rotation
- Consider audience (family room vs. office)

**Monitoring:**
- Check connection status regularly
- Green dot = healthy
- Address disconnections promptly

---

### Scheduler Best Practices

**Avoid Conflicts:**
- Use priority levels when schedules overlap
- Higher priority wins (10 beats 1)
- Example: Holiday schedule priority 10, normal schedule priority 1

**Test Schedules:**
- Create test schedule for 5 minutes from now
- Verify it triggers correctly
- Delete test schedule after verification

**Time Zones:**
- Scheduler uses server's timezone
- Verify server timezone matches your location
- Check: `timedatectl` on Linux

**Catch-Up Window:**
- Default: 10 minutes
- Actions missed by >10 minutes won't execute after server restart
- Prevents displays powering on at 3 PM because server was down at 8 AM
- Adjust per schedule if needed

---

## Keyboard Shortcuts

**Display Device (when focused):**
- `F11` - Toggle fullscreen (manual)
- `F5` - Refresh browser
- `F12` - Open DevTools (debugging)
- `Esc` - Exit fullscreen

**Admin Panel:**
- Standard browser shortcuts apply
- `Ctrl+Click` - Open link in new tab
- `Ctrl+F` - Search page

---

## Next Steps

**Learn More:**
- **[Features Overview](Features-Overview)** - Explore all capabilities
- **[Configuration](Configuration)** - Advanced customization
- **[Scheduler Guide](Scheduler)** - Detailed scheduling
- **[Display Modes](Display-Modes-Guide)** - Animation styles explained

**Advanced Features:**
- **[Image Cache System](Image-Cache-System)** - How caching works
- **[Display Daemon](Display-Daemon-and-CEC-Control)** - HDMI CEC setup
- **[API Reference](API-Reference)** - Programmatic control

**Need Help?**
- **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** - Common issues solved
- **[Hardware Requirements](Hardware-Requirements)** - Choosing compatible hardware

