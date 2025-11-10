# Display Daemon & HDMI CEC Control

Remote display power and input control via HDMI CEC.

---

## Table of Contents

1. [What is HDMI CEC?](#what-is-hdmi-cec)
2. [Features](#features)
3. [Requirements](#requirements)
4. [Installation](#installation)
5. [Configuration](#configuration)
6. [Usage](#usage)
7. [Troubleshooting](#troubleshooting)
8. [Compatibility](#compatibility)

---

## What is HDMI CEC?

### Consumer Electronics Control (CEC)

**HDMI CEC** is a feature built into the HDMI standard that allows devices to control each other over the HDMI cable.

**Common Brand Names:**
- **Samsung:** Anynet+
- **LG:** SimpLink
- **Sony:** BRAVIA Sync
- **Panasonic:** VIERA Link
- **Sharp:** Aquos Link

**What You Can Do:**
- Turn TV on/off from Raspberry Pi
- Switch HDMI inputs remotely
- Control volume (future feature)
- No additional wiring needed (uses HDMI cable)

---

### How It Works

```
┌──────────────┐  HDMI Cable  ┌──────────┐
│ Raspberry Pi ├──────────────┤   TV     │
│ (CEC Client) │              │ (CEC     │
│              │ ← Commands → │  Device) │
└──────────────┘              └──────────┘

Commands sent over HDMI cable:
- Power On  (CEC opcode: 0x04)
- Power Off (CEC opcode: 0x36)
- Switch to Input 1, 2, 3, etc.
```

**No additional hardware needed!** Just a standard HDMI cable.

---

## Features

### Remote Display Power Control

**Turn displays on/off from admin panel:**
- Click "Power On" button → Display powers on via CEC
- Click "Power Off" button → Display powers off via CEC
- No physical access required
- Works from anywhere (if accessing admin panel remotely)

**Use cases:**
- Turn off displays overnight (energy savings)
- Power on before business hours
- Automate with scheduler (Mon-Fri 8 AM on, 6 PM off)
- Emergency off if display stuck

---

### HDMI Input Switching

**Switch between HDMI sources:**
- Pi running Glowworm (HDMI 1)
- Fire TV stick (HDMI 2)
- Cable box (HDMI 3)
- Game console (HDMI 4)

**Example:** Switch to Glowworm for photos during day, cable TV at night

**Automated scheduling:**
```
Schedule 1: 8 AM - Switch to Pi (Glowworm photos)
Schedule 2: 6 PM - Switch to HDMI 2 (Fire TV)
```

---

### Integration with Scheduler

**Automate display actions:**

See: [Scheduler Guide](Scheduler) for complete details

**Examples:**
- **Office Display:** Power on Mon-Fri 8 AM, off at 6 PM
- **Retail Display:** Power on at store opening, off at closing
- **Home Display:** Power off overnight, on in morning
- **Multi-Source:** Switch between Glowworm and other inputs

---

### Device Registration

**Daemon registers itself with Glowworm:**
- Uses same device token as browser display
- Reports CEC capabilities
- Receives commands via API polling
- Executes commands locally on Pi

---

## Requirements

### Hardware Requirements

**Required:**
- Raspberry Pi (any model with HDMI)
  - Pi 3B+ or newer recommended
  - Pi Zero 2 W works (slower)
- HDMI-CEC capable TV or monitor
- Direct HDMI connection (no adapters/converters)

**Note:** Most modern TVs (2015+) support CEC, but implementation quality varies.

---

### Software Requirements

**Operating System:**
- Raspberry Pi OS (Bullseye or newer)
- Ubuntu for ARM
- Other Debian-based systems

**Dependencies:**
- Python 3.10+
- systemd (for service management)
- cec-utils package
- libcec6 library

**All installed automatically by setup script!**

---

### Network Requirements

- Network access to Glowworm server
- HTTP/HTTPS connectivity
- Firewall allowing outbound connections

---

## Installation

### One-Command Install (Recommended)

**On your Raspberry Pi display device:**

```bash
curl -sSL https://raw.githubusercontent.com/nstephens/glowworm/main/daemon/scripts/install.sh | sudo bash
```

**What this does:**
1. ✅ Checks Python version (3.10+ required)
2. ✅ Installs cec-utils and dependencies
3. ✅ Creates Python virtual environment
4. ✅ Installs daemon package
5. ✅ Creates symlinks for easy command access
6. ✅ Runs interactive setup wizard
7. ✅ Configures systemd service
8. ✅ Enables auto-start on boot

**Time:** 5-10 minutes (depending on internet speed)

---

### Setup Wizard

**During installation, you'll be prompted for:**

**1. Glowworm Server URL:**
```
Enter Glowworm frontend URL: http://192.168.1.100:3003
```
> **Important:** Use **frontend** URL (port 3003), NOT backend (port 8001/8002)

**2. Device Token:**
```
Enter device token: 9P9P
```
> **Find token:** Admin Panel → Displays → Your device → "Device Token"

**3. Enable CEC:**
```
Enable HDMI CEC control? (y/n): y
```

**4. CEC Display Address:**
```
CEC display address (usually 0): 0
```
> **Default:** 0 works for most TVs

**5. CEC Adapter:**
```
CEC adapter device (default: /dev/cec0): /dev/cec0
```
> **Auto-detected:** Press Enter for default

**6. Poll Interval:**
```
Command polling interval (seconds, default 30): 30
```
> **Default:** 30 seconds is good balance

**7. Start on Boot:**
```
Enable daemon on boot? (y/n): y
```

---

### Manual Installation

**For advanced users or custom setups:**

```bash
# 1. Install system dependencies
sudo apt update
sudo apt install -y python3 python3-venv python3-full cec-utils libcec6 python3-cec systemd

# 2. Create installation directory
sudo mkdir -p /opt/glowworm-daemon

# 3. Create virtual environment (PEP 668 compliant)
sudo python3 -m venv /opt/glowworm-daemon/venv

# 4. Install daemon package
sudo /opt/glowworm-daemon/venv/bin/pip install --upgrade pip
sudo /opt/glowworm-daemon/venv/bin/pip install glowworm-daemon

# 5. Create symlinks
sudo ln -sf /opt/glowworm-daemon/venv/bin/glowworm-daemon /usr/local/bin/
sudo ln -sf /opt/glowworm-daemon/venv/bin/glowworm-daemon-setup /usr/local/bin/

# 6. Run setup wizard
sudo glowworm-daemon-setup

# 7. Start daemon
sudo systemctl start glowworm-daemon

# 8. Enable on boot
sudo systemctl enable glowworm-daemon
```

---

## Configuration

### Configuration File

**Location:** `/etc/glowworm/daemon.conf`

**Edit:**
```bash
sudo nano /etc/glowworm/daemon.conf
```

**Example configuration:**
```ini
[daemon]
# Glowworm frontend URL (same as admin UI)
# IMPORTANT: Use frontend port (3003), NOT backend (8001/8002)
backend_url = http://192.168.1.100:3003

# Device token (from admin panel)
device_token = 9P9P

# How often to check for commands (seconds)
poll_interval = 30

# Logging level (DEBUG, INFO, WARNING, ERROR)
log_level = INFO

[cec]
# Enable HDMI CEC control
enabled = true

# Display address (0 for primary TV)
display_address = 0

# CEC adapter device
adapter = /dev/cec0

[fullpageos]
# FullPageOS configuration file path (if using FullPageOS)
config_path = /boot/firmware/fullpageos.txt
```

---

### Re-run Setup Wizard

**To change configuration:**

```bash
sudo glowworm-daemon-setup
```

**Walks through all settings again** - updates `/etc/glowworm/daemon.conf`

---

### Manual Configuration

**Backend URL:**
- Must be accessible from display device
- Use frontend URL (port 3003), not backend
- Example: `http://192.168.1.100:3003`

**Device Token:**
- Get from admin panel (Displays page)
- 4-character code (e.g., "9P9P")
- Must match authorized display

**Poll Interval:**
- How often daemon checks for commands
- Default: 30 seconds (good balance)
- Lower: More responsive (higher network traffic)
- Higher: Less responsive (lower network traffic)

**CEC Settings:**
- `enabled`: true/false
- `display_address`: Usually 0 (primary display)
- `adapter`: Usually `/dev/cec0` (auto-detected)

---

## Usage

### Starting the Daemon

**Start now:**
```bash
sudo systemctl start glowworm-daemon
```

**Enable on boot:**
```bash
sudo systemctl enable glowworm-daemon
```

**Both:**
```bash
sudo systemctl enable --now glowworm-daemon
```

---

### Checking Status

**Service status:**
```bash
sudo systemctl status glowworm-daemon
```

**Expected output:**
```
● glowworm-daemon.service - Glowworm Display Device Daemon
     Loaded: loaded (/etc/systemd/system/glowworm-daemon.service; enabled)
     Active: active (running) since Mon 2025-11-10 15:30:00 EST
   Main PID: 12345 (python3)
      Tasks: 3 (limit: 4915)
     Memory: 25.5M
        CPU: 1.2s
     CGroup: /system.slice/glowworm-daemon.service
             └─12345 /opt/glowworm-daemon/venv/bin/python3 -m glowworm_daemon.main

Nov 10 15:30:05 raspberrypi glowworm-daemon[12345]: INFO - Connected to backend successfully
Nov 10 15:30:10 raspberrypi glowworm-daemon[12345]: INFO - CEC adapter initialized: /dev/cec0
Nov 10 15:30:15 raspberrypi glowworm-daemon[12345]: INFO - Polling for commands...
```

**Green "active (running)" = healthy** ✅

---

### Viewing Logs

**Follow logs in real-time:**
```bash
sudo journalctl -u glowworm-daemon -f
```

**View recent logs:**
```bash
sudo journalctl -u glowworm-daemon -n 100
```

**View logs since today:**
```bash
sudo journalctl -u glowworm-daemon --since today
```

**Search logs:**
```bash
sudo journalctl -u glowworm-daemon | grep "ERROR"
```

---

### Stopping the Daemon

**Stop:**
```bash
sudo systemctl stop glowworm-daemon
```

**Disable auto-start:**
```bash
sudo systemctl disable glowworm-daemon
```

**Both:**
```bash
sudo systemctl disable --now glowworm-daemon
```

---

### Using from Admin Panel

**Access:** Admin Panel → Displays → Select Display

**Available Controls:**

**Power Controls:**
- 🔌 **Power On** button - Turn display on
- ⏸️ **Power Off** button - Turn display off

**Input Controls:**
- 📺 **Switch to Glowworm** - Switch to Pi input
- 🎮 **Other Inputs** - Switch to other HDMI sources (if detected)

**Daemon Status:**
- ✅ **Green:** Daemon connected and healthy
- ⏱️ **Yellow:** Connection issues or commands pending
- ❌ **Red:** Daemon offline or not installed

**Execution:**
- Click button → Command sent to backend
- Backend queues command in database
- Daemon polls backend (every 30 seconds)
- Daemon executes command
- Daemon reports success/failure
- Admin panel updates status

**Typical execution time:** 1-60 seconds (depends on poll interval)

---

## Troubleshooting

### Daemon Not Starting

**Check systemd status:**
```bash
sudo systemctl status glowworm-daemon
```

**Common errors:**

**"Failed to start":**
```bash
# Check logs for specific error
sudo journalctl -u glowworm-daemon -n 50

# Common causes:
# - Configuration file missing/invalid
# - Backend URL unreachable
# - Invalid device token
# - Python environment issues
```

**"Module not found":**
```bash
# Reinstall daemon in virtual environment
sudo /opt/glowworm-daemon/venv/bin/pip install --upgrade glowworm-daemon
sudo systemctl restart glowworm-daemon
```

---

### CEC Commands Not Working

**Check CEC adapter:**
```bash
# List CEC devices
ls -la /dev/cec*
# Should show: /dev/cec0 (and possibly /dev/cec1)

# If missing:
sudo modprobe cec
# Or install cec-utils:
sudo apt install cec-utils
```

**Test CEC manually:**
```bash
# Scan for devices
echo 'scan' | cec-client -s -d 1

# Should show TV/display detected:
# device #0: TV
```

**Send test power command:**
```bash
# Power on
echo 'on 0' | cec-client -s -d 1

# Power off
echo 'standby 0' | cec-client -s -d 1
```

**If TV not responding:**
- Check TV's CEC setting (must be enabled)
- Try different CEC adapter (`/dev/cec1`)
- Check HDMI cable (must support CEC)
- Verify TV supports CEC (check manual)

---

### Backend Connection Failed

**Symptoms:**
- Daemon logs: "Failed to connect to backend"
- Admin panel shows daemon offline

**Check network connectivity:**
```bash
# Ping server
ping 192.168.1.100

# Test HTTP connection
curl http://192.168.1.100:3003/api/health
# Should return: {"status": "healthy"}
```

**Check configuration:**
```bash
# Verify backend_url in config
cat /etc/glowworm/daemon.conf | grep backend_url
# Should show: backend_url = http://192.168.1.100:3003

# Make sure it's frontend URL (port 3003), NOT backend (port 8001/8002)
```

**Check device token:**
```bash
# Verify token in config
cat /etc/glowworm/daemon.conf | grep device_token

# Verify token exists in admin panel
# Admin Panel → Displays → Look for matching token
```

---

### Commands Not Executing

**Symptoms:**
- Admin clicks "Power On"
- Nothing happens on display
- No errors in admin panel

**Check command queue:**
```bash
# Access backend container
docker compose exec backend bash

# Access database
mysql -u root -p glowworm

# Check pending commands
SELECT * FROM device_commands WHERE device_token='9P9P' AND status='pending';

# Exit
exit;
exit;
```

**Check daemon logs:**
```bash
sudo journalctl -u glowworm-daemon -f
# Should show: "Received command: power_on"
```

**Common issues:**
1. **Daemon not polling** - Increase poll frequency
2. **CEC not responding** - Test manual CEC commands
3. **Wrong device token** - Verify token matches
4. **Firewall blocking** - Check network connectivity

---

### TV Powers On But Changes Input

**Symptom:**
- Send "Power On" command
- TV powers on but switches to built-in app (Netflix, etc.)
- Not showing Raspberry Pi input

**Cause:** "Smart" TVs default to last-used app on power-on

**Workaround:**

**Option 1: CEC Active Source**
```bash
# After power on, set Pi as active source
echo 'on 0' | cec-client -s -d 1
sleep 2
echo 'as' | cec-client -s -d 1  # Active source command
```

**Option 2: Disable TV's Smart Features**
- TV settings → Disable "Smart Hub" or "Auto Start Apps"
- Some TVs: Set "Power On" behavior to "Last Input"

**Option 3: Two-Stage Power On**
1. Power on TV (CEC)
2. Wait 5 seconds
3. Switch to Pi input (separate command)

---

## Compatibility

### Tested TVs

**Excellent CEC Support:**
- ✅ **LG (2018+):** Full CEC support, all commands work
- ✅ **Samsung (2017+):** Full support, requires Anynet+ enabled
- ✅ **Sony BRAVIA (2016+):** Good support, BRAVIA Sync must be on

**Good CEC Support:**
- ✅ **Vizio (2019+):** Works well, occasional input switching issues
- ✅ **TCL (2020+):** Most features work, test before deploying
- ⚠️ **Hisense:** Variable, depends on model

**Limited/No CEC Support:**
- ⚠️ **Budget brands:** Hit or miss, test first
- ❌ **PC monitors:** Most don't support CEC
- ❌ **Very old TVs (<2010):** CEC rare or absent

**Recommendation:** Test before deploying! Every TV is different.

---

### Enabling CEC on Your TV

**LG TVs:**
```
Settings → General → SIMPLINK (HDMI-CEC) → ON
```

**Samsung TVs:**
```
Settings → General → External Device Manager → Anynet+ (HDMI-CEC) → ON
```

**Sony TVs:**
```
Settings → Watching TV → External Inputs → BRAVIA Sync Settings → ON
```

**Vizio TVs:**
```
Menu → System → CEC → Enable
```

**Check your TV's manual** for specific instructions.

---

### Known Limitations

**General:**
- CEC reliability varies by TV manufacturer
- Some commands work, others don't (model-specific)
- Input switching less reliable than power control
- "Smart" TVs may override CEC behavior

**Raspberry Pi:**
- CEC only works over HDMI (not available via composite)
- Only one CEC adapter typically available
- Cannot control multiple displays from one Pi

**Workarounds:**
- Use multiple Pis (one per display)
- Use smart plugs for power control (non-CEC alternative)
- Manual input selection (if CEC switching unreliable)

---

## Advanced Usage

### Manual CEC Testing

**Scan for CEC devices:**
```bash
echo 'scan' | cec-client -s -d 1
```

**Expected output:**
```
libCEC version: 6.0.2
Found devices: 1
device #0: TV
  address:       0.0.0.0
  active source: no
  vendor:        Samsung
  osd string:    TV
  CEC version:   1.4
  power status:  on
```

---

**Test power commands:**
```bash
# Power on (standby -> on)
echo 'on 0' | cec-client -s -d 1

# Power off (on -> standby)
echo 'standby 0' | cec-client -s -d 1

# Check power status
echo 'pow 0' | cec-client -s -d 1
```

---

**Test input switching:**
```bash
# Switch to input 1
echo 'tx 4F:82:10:00' | cec-client -s -d 1

# Switch to input 2
echo 'tx 4F:82:20:00' | cec-client -s -d 1

# Switch to input 3
echo 'tx 4F:82:30:00' | cec-client -s -d 1
```

---

### Command Queue System

**How commands are queued:**

1. **Admin clicks "Power On"**
2. **Backend creates database entry:**
   ```sql
   INSERT INTO device_commands (device_token, command, status)
   VALUES ('9P9P', 'power_on', 'pending');
   ```
3. **Daemon polls backend** (every 30 seconds)
4. **Daemon retrieves pending commands**
5. **Daemon executes CEC command**
6. **Daemon updates status:**
   ```sql
   UPDATE device_commands SET status='completed' WHERE id=123;
   ```
7. **Admin panel shows:** ✅ Command completed

**Benefits:**
- Works with intermittent connectivity
- Survives daemon restarts
- No lost commands
- Audit trail (command history)

---

### Daemon Logs

**Important log messages:**

**Startup:**
```
INFO - Starting Glowworm daemon v1.0.0
INFO - Loading configuration from /etc/glowworm/daemon.conf
INFO - Backend URL: http://192.168.1.100:3003
INFO - Device token: 9P9P
INFO - CEC enabled: True
INFO - CEC adapter: /dev/cec0
```

**Normal operation:**
```
INFO - Polling for commands...
INFO - Retrieved 1 pending command: power_on
INFO - Executing CEC command: power_on
INFO - CEC command executed successfully
INFO - Command status updated: completed
```

**Errors:**
```
ERROR - Failed to connect to backend: Connection refused
WARNING - CEC adapter not found: /dev/cec0
ERROR - CEC command failed: Device not responding
```

---

### Debugging

**Enable debug logging:**

```bash
sudo nano /etc/glowworm/daemon.conf
```

**Change:**
```ini
log_level = DEBUG
```

**Restart:**
```bash
sudo systemctl restart glowworm-daemon
```

**View debug logs:**
```bash
sudo journalctl -u glowworm-daemon -f
# Shows detailed execution info
```

---

## Scheduler Integration

**Automate display actions:**

**Example 1: Business Hours**
```
Schedule: "Office Open"
- Action: Power On
- Days: Mon-Fri
- Time: 08:00
- Device: "Office Display"

Schedule: "Office Close"
- Action: Power Off
- Days: Mon-Fri
- Time: 18:00
- Device: "Office Display"
```

**Example 2: Input Switching**
```
Schedule: "Morning Photos"
- Action: Switch to Input 1 (Pi/Glowworm)
- Days: Every day
- Time: 07:00

Schedule: "Evening TV"
- Action: Switch to Input 2 (Fire TV)
- Days: Every day
- Time: 19:00
```

**See:** [Scheduler](Scheduler) for complete scheduling guide

---

## Uninstalling

**Remove daemon:**

```bash
# Stop and disable service
sudo systemctl stop glowworm-daemon
sudo systemctl disable glowworm-daemon

# Remove service file
sudo rm /etc/systemd/system/glowworm-daemon.service

# Reload systemd
sudo systemctl daemon-reload

# Remove installation
sudo rm -rf /opt/glowworm-daemon

# Remove symlinks
sudo rm /usr/local/bin/glowworm-daemon
sudo rm /usr/local/bin/glowworm-daemon-setup

# Remove configuration
sudo rm -rf /etc/glowworm

# Remove cec-utils (if not needed for other purposes)
sudo apt remove cec-utils libcec6
```

**Done!** Glowworm continues to work normally (just no CEC control).

---

## Daemon Alternatives

**Don't want to install daemon? Other options:**

### Smart Plug

**Use WiFi/Zigbee smart plug:**
- Control display power remotely
- Schedule on/off times
- No CEC needed
- Works with any display

**Examples:**
- TP-Link Kasa smart plugs
- Zigbee smart plugs + Home Assistant
- Works, but no input switching

---

### TV's Built-In Timer

**Many TVs have built-in timers:**
- Settings → Timer → Power On/Off
- Limited flexibility
- No remote control
- Better than nothing

---

### Manual Control

**Simplest approach:**
- Turn display on/off manually
- Or leave on 24/7 (uses ~50-100W)
- No automation

---

## Security Considerations

### Daemon Security

**Access control:**
- Daemon uses device token (4-character code)
- Must be authorized in admin panel
- Commands come from authenticated backend
- Cannot be triggered by unauthorized users

**Network security:**
- Daemon polls backend (outbound only)
- No incoming connections to Pi
- Firewall-friendly (no port opening needed)

**Command validation:**
- Commands validated before execution
- Unknown commands rejected
- Malformed commands ignored

---

## Summary

The Display Daemon provides:

**✨ Features:**
- Remote display power control (on/off)
- HDMI input switching
- Automated scheduling
- Systemd service (reliable background operation)

**⚡ Benefits:**
- No physical access needed
- Energy savings (auto power-off)
- Convenient automation
- Integration with Glowworm scheduler

**🎯 Use Cases:**
- Business displays (automated hours)
- Home automation
- Multi-source displays (switch inputs)
- Remote management

**💡 Optional:**
- Glowworm works perfectly without daemon
- Install only if you need CEC control
- Non-intrusive (doesn't affect other features)

---

## Related Documentation

- **[Scheduler](Scheduler)** - Automate daemon actions
- **[User Guide](User-Guide)** - Using device controls
- **[Installation](Installation)** - Raspberry Pi setup
- **[Troubleshooting](Troubleshooting-and-FAQ)** - CEC issues

**Technical reference:** `daemon/README.md` in main repository

