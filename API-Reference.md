# API Reference

Programmatic access to Glowworm for automation and integrations.

---

## Table of Contents

1. [Overview](#overview)
2. [Authentication](#authentication)
3. [Common Endpoints](#common-endpoints)
4. [Response Format](#response-format)
5. [Rate Limits](#rate-limits)
6. [Examples](#examples)
7. [WebSocket API](#websocket-api)

---

## Overview

Glowworm provides a RESTful API for programmatic access.

**Base URLs:**
- Backend API: `http://YOUR_SERVER:8001/api`
- Frontend (proxied): `http://YOUR_SERVER:3003/api`

**Use frontend URL** for external access (handles CORS, proxying)

**API Features:**
- RESTful design
- JSON request/response
- Cookie-based authentication
- WebSocket for real-time updates
- Rate limiting protection

---

## Authentication

### Session-Based (Admin Panel)

**Login via web interface:**
```
POST /api/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "your-password"
}
```

**Response:**
```json
{
  "message": "Login successful",
  "user": {
    "id": 1,
    "username": "admin",
    "role": "super_admin"
  }
}
```

**Session cookie** returned in Set-Cookie header - include in subsequent requests.

---

### Device Token (Display Devices)

**Display devices use token authentication:**

```
GET /api/display-devices/status
Cookie: device_token=9P9P
```

**Token obtained during registration:**
- Display opens `/display` endpoint
- Generates random 4-character code
- Admin authorizes → token stored in cookie

---

### Using cURL with Session

**Login and save cookie:**
```bash
curl -X POST http://localhost:3003/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"your-password"}' \
  -c cookies.txt

# Cookie saved to cookies.txt
```

**Use cookie in subsequent requests:**
```bash
curl http://localhost:3003/api/playlists \
  -b cookies.txt
```

---

## Common Endpoints

### Playlists

**List all playlists:**
```
GET /api/playlists
```

**Response:**
```json
{
  "playlists": [
    {
      "id": 1,
      "name": "Family Photos",
      "slug": "family-photos",
      "image_count": 88,
      "display_time_seconds": 30,
      "display_mode": "ken_burns_plus",
      "created_at": "2025-11-10T15:30:00Z"
    }
  ]
}
```

---

**Get specific playlist:**
```
GET /api/playlists/{id}
```

**Get playlist images:**
```
GET /api/playlists/{id}/images
```

**Get image manifest (for caching):**
```
GET /api/playlists/{id}/images/manifest
```

**Response:**
```json
{
  "success": true,
  "playlist_id": 1,
  "manifest": [
    {
      "id": "665",
      "url": "/api/images/665/smart",
      "filename": "IMG_5106.jpeg",
      "mime_type": "image/jpeg",
      "file_size": 1944622,
      "checksum": "a1a78e4f...",
      "updated_at": "2025-11-10T15:30:00Z"
    }
  ],
  "count": 88,
  "total_size": 381600000
}
```

---

**Create playlist:**
```
POST /api/playlists
Content-Type: application/json

{
  "name": "New Playlist",
  "display_time_seconds": 30,
  "display_mode": "default"
}
```

**Update playlist:**
```
PUT /api/playlists/{id}
Content-Type: application/json

{
  "name": "Updated Name",
  "display_time_seconds": 45
}
```

**Delete playlist:**
```
DELETE /api/playlists/{id}
```

---

### Images

**List images:**
```
GET /api/images
```

**Query parameters:**
- `album_id` - Filter by album
- `playlist_id` - Filter by playlist
- `limit` - Results per page (default: 100)
- `offset` - Pagination offset

**Upload image:**
```
POST /api/images
Content-Type: multipart/form-data

Form fields:
- file: <image file>
- album_id: <optional album ID>
```

**Example with cURL:**
```bash
curl -X POST http://localhost:3003/api/images \
  -b cookies.txt \
  -F "file=@/path/to/photo.jpg" \
  -F "album_id=5"
```

---

**Get image details:**
```
GET /api/images/{id}
```

**Get optimized image:**
```
GET /api/images/{id}/smart?device_token=TOKEN
```

**Delete image:**
```
DELETE /api/images/{id}
```

---

### Display Devices

**List all devices:**
```
GET /api/display-devices
```

**Response:**
```json
{
  "devices": [
    {
      "id": 12,
      "device_token": "9P9P",
      "device_name": "Living Room Display",
      "status": "authorized",
      "playlist_id": 1,
      "screen_resolution": "1080x1920",
      "last_seen": "2025-11-10T15:45:00Z"
    }
  ]
}
```

---

**Get device status (display devices):**
```
GET /api/display-devices/status
Cookie: device_token=9P9P
```

**Authorize device (admin):**
```
POST /api/display-devices/{id}/authorize
Content-Type: application/json

{
  "device_name": "Office Display",
  "playlist_id": 1
}
```

**Send command to device:**
```
POST /api/display-devices/{id}/command
Content-Type: application/json

{
  "command": "refresh_browser"
}
```

---

### Scheduler

**List schedules:**
```
GET /api/scheduler
```

**Create playlist schedule:**
```
POST /api/scheduler
Content-Type: application/json

{
  "name": "Workday Schedule",
  "schedule_type": "recurring",
  "days_of_week": [1,2,3,4,5],  // Mon-Fri (1=Mon, 7=Sun)
  "start_time": "09:00",
  "end_time": "17:00",
  "playlist_id": 1,
  "device_ids": [12],
  "priority": 1,
  "enabled": true
}
```

**Create specific date schedule:**
```
POST /api/scheduler
Content-Type: application/json

{
  "name": "Christmas Photos",
  "schedule_type": "specific_date",
  "date": "2025-12-25",
  "recurring_annually": true,
  "playlist_id": 5,
  "device_ids": [12, 13, 14],
  "priority": 10,
  "enabled": true
}
```

---

**Delete schedule:**
```
DELETE /api/scheduler/{id}
```

---

### Device Actions (Daemon)

**List device actions:**
```
GET /api/scheduler-actions
```

**Create device action:**
```
POST /api/scheduler-actions
Content-Type: application/json

{
  "name": "Office Open",
  "action_type": "power_on",
  "schedule_type": "recurring",
  "days_of_week": [1,2,3,4,5],
  "start_time": "08:00",
  "device_ids": [12],
  "catch_up_window_minutes": 10,
  "priority": 1,
  "enabled": true
}
```

**Action types:**
- `power_on` - Turn display on via CEC
- `power_off` - Turn display off via CEC
- `switch_input` - Change HDMI input

---

### System

**Health check:**
```
GET /api/health
```

**Response:**
```json
{
  "status": "healthy",
  "database": "connected",
  "version": "1.0.0"
}
```

**System settings:**
```
GET /api/settings
```

---

## Response Format

### Success Response

**Standard format:**
```json
{
  "message": "Success message",
  "data": { ... },
  "status_code": 200
}
```

**Or simplified:**
```json
{
  "playlists": [ ... ]
}
```

---

### Error Response

**Format:**
```json
{
  "detail": "Error message",
  "status_code": 400
}
```

**Common status codes:**
- `200` - Success
- `201` - Created
- `400` - Bad Request (validation error)
- `401` - Unauthorized (not logged in)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found
- `422` - Unprocessable Entity (validation error)
- `500` - Internal Server Error

---

## Rate Limits

### Endpoint Limits

| Endpoint | Limit | Window |
|----------|-------|--------|
| /api/device-daemon/* | 20 requests | per minute |
| /api/images (POST) | 100 requests | per hour |
| /api/* (general) | 1000 requests | per hour |

**Rate limit headers:**
```
X-RateLimit-Limit: 20
X-RateLimit-Remaining: 15
X-RateLimit-Reset: 1699565400
```

**Exceeded response:**
```json
{
  "detail": "Rate limit exceeded. Try again in 45 seconds.",
  "status_code": 429
}
```

---

## Examples

### Python Example

**Upload images programmatically:**

```python
import requests
from pathlib import Path

# Base URL
BASE_URL = "http://192.168.1.100:3003/api"

# Login
session = requests.Session()
login_response = session.post(
    f"{BASE_URL}/auth/login",
    json={"username": "admin", "password": "your-password"}
)
print("Logged in:", login_response.json())

# Upload image
image_path = Path("/path/to/photo.jpg")
with open(image_path, 'rb') as f:
    upload_response = session.post(
        f"{BASE_URL}/images",
        files={"file": (image_path.name, f, "image/jpeg")},
        data={"album_id": 5}
    )
print("Upload result:", upload_response.json())

# List playlists
playlists = session.get(f"{BASE_URL}/playlists").json()
print("Playlists:", playlists)

# Create new playlist
new_playlist = session.post(
    f"{BASE_URL}/playlists",
    json={
        "name": "API Created Playlist",
        "display_time_seconds": 30,
        "display_mode": "ken_burns_plus"
    }
).json()
print("Created playlist:", new_playlist)
```

---

### JavaScript/Node.js Example

**Fetch playlists:**

```javascript
const axios = require('axios');

const BASE_URL = 'http://192.168.1.100:3003/api';

async function main() {
  // Login
  const loginResponse = await axios.post(`${BASE_URL}/auth/login`, {
    username: 'admin',
    password: 'your-password'
  }, {
    withCredentials: true  // Important: Include cookies
  });
  
  console.log('Logged in:', loginResponse.data);
  
  // Get session cookie
  const cookies = loginResponse.headers['set-cookie'];
  
  // Fetch playlists
  const playlistsResponse = await axios.get(`${BASE_URL}/playlists`, {
    headers: {
      Cookie: cookies[0]  // Pass session cookie
    }
  });
  
  console.log('Playlists:', playlistsResponse.data);
  
  // Create schedule
  const scheduleResponse = await axios.post(`${BASE_URL}/scheduler`, {
    name: 'API Test Schedule',
    schedule_type: 'recurring',
    days_of_week: [1,2,3,4,5],
    start_time: '09:00',
    playlist_id: 1,
    device_ids: [12],
    priority: 1,
    enabled: true
  }, {
    headers: {
      Cookie: cookies[0]
    }
  });
  
  console.log('Schedule created:', scheduleResponse.data);
}

main();
```

---

### cURL Examples

**Complete workflow:**

```bash
#!/bin/bash

BASE_URL="http://localhost:3003/api"
COOKIES="cookies.txt"

# Login
curl -X POST "$BASE_URL/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"your-password"}' \
  -c $COOKIES

# List playlists
curl "$BASE_URL/playlists" \
  -b $COOKIES

# Upload image
curl -X POST "$BASE_URL/images" \
  -b $COOKIES \
  -F "file=@/path/to/photo.jpg" \
  -F "album_id=5"

# Create playlist
curl -X POST "$BASE_URL/playlists" \
  -b $COOKIES \
  -H "Content-Type: application/json" \
  -d '{
    "name": "API Playlist",
    "display_time_seconds": 30
  }'

# Get playlist with ID 1
curl "$BASE_URL/playlists/1" \
  -b $COOKIES

# Delete cookies when done
rm $COOKIES
```

---

### Bulk Upload Script

**Python script to upload entire directory:**

```python
import requests
from pathlib import Path

BASE_URL = "http://192.168.1.100:3003/api"
IMAGE_DIR = Path("/path/to/photos")

# Login
session = requests.Session()
session.post(
    f"{BASE_URL}/auth/login",
    json={"username": "admin", "password": "your-password"}
)

# Get or create album
album_response = session.post(
    f"{BASE_URL}/albums",
    json={"name": "Bulk Upload 2025"}
)
album_id = album_response.json()["id"]

# Upload all images in directory
supported_formats = {'.jpg', '.jpeg', '.png', '.heic', '.gif', '.webp'}
uploaded = 0
failed = 0

for image_file in IMAGE_DIR.iterdir():
    if image_file.suffix.lower() not in supported_formats:
        continue
    
    try:
        with open(image_file, 'rb') as f:
            response = session.post(
                f"{BASE_URL}/images",
                files={"file": (image_file.name, f, "image/jpeg")},
                data={"album_id": album_id}
            )
        
        if response.ok:
            uploaded += 1
            print(f"✅ Uploaded: {image_file.name}")
        else:
            failed += 1
            print(f"❌ Failed: {image_file.name} - {response.text}")
    
    except Exception as e:
        failed += 1
        print(f"❌ Error: {image_file.name} - {e}")

print(f"\nResults: {uploaded} uploaded, {failed} failed")
```

---

## WebSocket API

### Device WebSocket

**Connect:**
```javascript
const ws = new WebSocket('ws://192.168.1.100:3003/api/ws/device');

// Set device token (if not in cookie)
ws.onopen = () => {
  ws.send(JSON.stringify({
    type: 'device_auth',
    device_token: '9P9P'
  }));
};

// Receive messages
ws.onmessage = (event) => {
  const message = JSON.parse(event.data);
  console.log('Received:', message);
  
  switch(message.type) {
    case 'playlist_update':
      // Reload playlist
      loadPlaylist(message.data.playlist_id);
      break;
    
    case 'command':
      // Execute command
      if (message.command === 'refresh_browser') {
        window.location.reload();
      }
      break;
    
    case 'clear_cache':
      // Clear IndexedDB
      await imageCacheService.clearCache();
      break;
  }
};
```

---

### Admin WebSocket

**Connect:**
```javascript
const ws = new WebSocket('ws://192.168.1.100:3003/api/ws/admin');

// Send command to device
ws.send(JSON.stringify({
  type: 'send_command',
  device_token: '9P9P',
  command: 'refresh_browser'
}));

// Clear device cache
ws.send(JSON.stringify({
  type: 'clear_cache',
  device_token: '9P9P'
}));
```

---

**Receive device updates:**
```javascript
ws.onmessage = (event) => {
  const message = JSON.parse(event.data);
  
  switch(message.type) {
    case 'device_registered':
      console.log('New device:', message.data);
      break;
    
    case 'device_activity':
      console.log('Device update:', message.data);
      break;
    
    case 'scheduler:evaluated':
      console.log('Schedule evaluated:', message.data);
      break;
  }
};
```

---

## Advanced Usage

### Pagination

**Large datasets:**
```
GET /api/images?limit=100&offset=0  (First 100)
GET /api/images?limit=100&offset=100  (Next 100)
GET /api/images?limit=100&offset=200  (Next 100)
```

**Response includes pagination info:**
```json
{
  "images": [ ... ],
  "total": 1523,
  "limit": 100,
  "offset": 0,
  "has_more": true
}
```

---

### Filtering

**By album:**
```
GET /api/images?album_id=5
```

**By playlist:**
```
GET /api/images?playlist_id=1
```

**By upload date:**
```
GET /api/images?uploaded_after=2025-01-01
GET /api/images?uploaded_before=2025-12-31
```

---

### Bulk Operations

**Add multiple images to playlist:**
```
POST /api/playlists/{id}/images/bulk
Content-Type: application/json

{
  "image_ids": [665, 658, 647, 718, 697]
}
```

**Remove multiple images:**
```
DELETE /api/playlists/{id}/images/bulk
Content-Type: application/json

{
  "image_ids": [665, 658]
}
```

---

## Integration Examples

### Home Assistant

**Control displays from Home Assistant:**

```yaml
# configuration.yaml
rest_command:
  glowworm_power_on:
    url: "http://192.168.1.100:3003/api/device-daemon/command"
    method: POST
    headers:
      Cookie: "session=YOUR_SESSION_COOKIE"
    payload: '{"device_token":"9P9P","command":"power_on"}'
  
  glowworm_power_off:
    url: "http://192.168.1.100:3003/api/device-daemon/command"
    method: POST
    headers:
      Cookie: "session=YOUR_SESSION_COOKIE"
    payload: '{"device_token":"9P9P","command":"power_off"}'

# Automation
automation:
  - alias: "Turn on photo frame in morning"
    trigger:
      platform: time
      at: "08:00:00"
    action:
      service: rest_command.glowworm_power_on
```

---

### Cron Job Upload

**Automated nightly upload from camera:**

```bash
#!/bin/bash
# upload-today-photos.sh

BASE_URL="http://192.168.1.100:3003/api"
PHOTO_DIR="/mnt/camera/DCIM/$(date +%Y%m%d)"

# Login
curl -X POST "$BASE_URL/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username":"api-user","password":"secure-password"}' \
  -c cookies.txt

# Upload all photos from today
for photo in "$PHOTO_DIR"/*.JPG; do
  curl -X POST "$BASE_URL/images" \
    -b cookies.txt \
    -F "file=@$photo" \
    -F "album_id=10"
  echo "Uploaded: $photo"
done

rm cookies.txt
```

**Add to crontab:**
```bash
# Run at 11 PM daily
0 23 * * * /path/to/upload-today-photos.sh
```

---

### Node-RED Integration

**Node-RED flow to trigger playlist change:**

```json
[
  {
    "id": "1",
    "type": "inject",
    "name": "8 AM Trigger",
    "cron": "0 8 * * *"
  },
  {
    "id": "2",
    "type": "http request",
    "method": "POST",
    "url": "http://192.168.1.100:3003/api/display-devices/12/playlist",
    "headers": {
      "Cookie": "session=YOUR_COOKIE"
    },
    "payload": "{\"playlist_id\": 1}"
  }
]
```

---

## Error Handling

### Handling Errors Gracefully

**Python example:**

```python
try:
    response = session.post(f"{BASE_URL}/images", files=files)
    response.raise_for_status()  # Raises exception for 4xx/5xx
    
except requests.exceptions.HTTPError as e:
    if e.response.status_code == 401:
        print("Not authenticated - login required")
    elif e.response.status_code == 429:
        print("Rate limited - wait before retrying")
    elif e.response.status_code == 422:
        print("Validation error:", e.response.json())
    else:
        print("HTTP error:", e)
        
except requests.exceptions.ConnectionError:
    print("Cannot connect to server - is it running?")
    
except requests.exceptions.Timeout:
    print("Request timed out - slow network?")
```

---

### Retry Logic

**Exponential backoff:**

```python
import time

def api_call_with_retry(func, max_retries=3):
    for attempt in range(max_retries):
        try:
            return func()
        except requests.exceptions.RequestException as e:
            if attempt == max_retries - 1:
                raise  # Final attempt failed
            
            wait_time = 2 ** attempt  # 1s, 2s, 4s
            print(f"Retry {attempt + 1}/{max_retries} in {wait_time}s...")
            time.sleep(wait_time)
```

---

## Security Considerations

### API Security

**Best practices:**

✅ **Use HTTPS** in production (encrypt credentials)  
✅ **Use environment variables** for credentials (not hardcoded)  
✅ **Rotate passwords** regularly  
✅ **Use dedicated API user** (not your personal admin account)  
✅ **Log API access** (monitor for abuse)  
✅ **Validate input** (don't trust client data)  
✅ **Handle rate limits** gracefully  

---

### Storing Credentials

**Don't do this:**
```python
# ❌ BAD - Hardcoded credentials
PASSWORD = "my-password"
```

**Do this:**
```python
# ✅ GOOD - Environment variable
import os
PASSWORD = os.environ.get('GLOWWORM_PASSWORD')

# Or use python-dotenv
from dotenv import load_dotenv
load_dotenv()
PASSWORD = os.getenv('GLOWWORM_PASSWORD')
```

**Or config file (outside git):**
```python
# config.ini (add to .gitignore!)
[glowworm]
username = admin
password = secure-password

# Python
import configparser
config = configparser.ConfigParser()
config.read('config.ini')
PASSWORD = config['glowworm']['password']
```

---

## API Versioning

**Current:** No API versioning (v1 implied)

**Future:** When v2 released:
```
GET /api/v1/playlists  (old version)
GET /api/v2/playlists  (new version)
```

**For now:** Single unversioned API, changes are backward-compatible

---

## Limitations

**Current limitations:**

- **No batch upload endpoint** (must upload one-by-one)
  - Workaround: Loop through files
- **No image search** (by EXIF, tags, etc.)
  - Workaround: Fetch all, filter client-side
- **No webhook support** (for external notifications)
  - Workaround: Poll for changes
- **No GraphQL** (REST only)
  - Workaround: Multiple REST calls

**Planned improvements** in future releases.

---

## Getting API Help

**Documentation:**
- This guide (basic reference)
- Backend code: `backend/api/` (FastAPI routes)
- OpenAPI schema: `http://YOUR_SERVER:8001/docs` (interactive)

**Interactive API docs:**
```
http://YOUR_SERVER:8001/docs
```

**Swagger UI** with:
- All endpoints listed
- Request/response examples
- Try it out feature
- Schema definitions

**Testing:**
- Use Postman, Insomnia, or cURL
- Check browser Network tab (DevTools)
- Review backend logs for errors

---

## Summary

The Glowworm API provides:

**✨ Features:**
- RESTful design (standard HTTP methods)
- JSON request/response (easy to parse)
- Session-based auth (cookie authentication)
- WebSocket real-time updates
- Rate limiting (prevent abuse)

**🎯 Use Cases:**
- Automated image uploads
- Programmatic playlist creation
- Schedule management
- Display control
- Monitoring and analytics
- Third-party integrations

**💡 Getting Started:**
1. Login to get session cookie
2. Use cookie in subsequent requests
3. Check `/docs` endpoint for interactive reference
4. Test with cURL before building automation

---

## Related Documentation

- **[User Guide](User-Guide)** - Manual operations (what API automates)
- **[Configuration](Configuration)** - API server configuration
- **[Security](Security-and-User-Management)** - API security best practices
- **[Troubleshooting](Troubleshooting-and-FAQ)** - API errors

**Happy automating!** 🤖⚡
