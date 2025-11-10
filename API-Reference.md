# API Reference

Programmatic access to Glowworm for automation and integrations.

---

## Table of Contents

1. [Overview](#overview)
2. [Authentication](#authentication)
3. [Common Endpoints](#common-endpoints)
4. [Response Format](#response-format)
5. [Error Handling](#error-handling)
6. [Rate Limiting](#rate-limiting)
7. [Examples](#examples)

---

## Overview

Glowworm provides a RESTful API for programmatic control and automation.

**Base URL:**
```
http://YOUR_SERVER_IP:8001/api
```

**API Features:**
- RESTful design (standard HTTP methods)
- JSON request/response format
- Cookie-based authentication
- WebSocket support for real-time updates
- Rate limiting for protection

**Common Use Cases:**
- Automate image uploads
- Create playlists programmatically
- Monitor system status
- Integrate with other systems
- Build custom frontends

---

## Authentication

### Cookie-Based Authentication

**Most endpoints require authentication via session cookie.**

#### Login to Get Session

**Endpoint:** `POST /api/auth/login`

**Request:**
```bash
curl -X POST http://localhost:8001/api/auth/login \
  -H "Content-Type: application/json" \
  -c cookies.txt \
  -d '{
    "username": "admin",
    "password": "your-password"
  }'
```

**Response:**
```json
{
  "success": true,
  "user": {
    "id": 1,
    "username": "admin",
    "role": "super_admin",
    "display_name": "Administrator"
  },
  "message": "Login successful"
}
```

**Cookie stored in:** `cookies.txt`

---

#### Using Session Cookie

**Subsequent requests:**
```bash
curl -X GET http://localhost:8001/api/playlists \
  -b cookies.txt
```

**The `-b cookies.txt` includes the session cookie for authentication.**

---

### Device Token Authentication

**Display devices use device tokens instead of user sessions.**

**Endpoint pattern:**
```
/api/images/{id}/smart?device_token=9P9P
/api/playlists/public?device_token=9P9P
```

**Getting device token:**
1. Register display device
2. Authorize in admin panel
3. Token shown in Displays page
4. Include in query parameters

---

## Common Endpoints

### Playlists

#### List All Playlists

**Endpoint:** `GET /api/playlists`

**Authentication:** Required (cookie)

**Example:**
```bash
curl -X GET http://localhost:8001/api/playlists \
  -b cookies.txt
```

**Response:**
```json
{
  "success": true,
  "playlists": [
    {
      "id": 1,
      "name": "Family Photos",
      "slug": "family-photos",
      "is_default": true,
      "display_time_seconds": 30,
      "display_mode": "ken_burns_plus",
      "image_count": 88,
      "created_at": "2025-11-10T12:00:00Z"
    }
  ]
}
```

---

#### Get Specific Playlist

**Endpoint:** `GET /api/playlists/{id}`

**Example:**
```bash
curl -X GET http://localhost:8001/api/playlists/1 \
  -b cookies.txt
```

**Response:**
```json
{
  "success": true,
  "playlist": {
    "id": 1,
    "name": "Family Photos",
    "slug": "family-photos",
    "sequence": [665, 658, 647, ...],
    "display_time_seconds": 30,
    "display_mode": "ken_burns_plus",
    "images": [
      {
        "id": 665,
        "filename": "IMG_5106.jpeg",
        "width": 1704,
        "height": 1278,
        "url": "/api/images/665"
      },
      ...
    ]
  }
}
```

---

#### Create Playlist

**Endpoint:** `POST /api/playlists`

**Authentication:** Required

**Request:**
```bash
curl -X POST http://localhost:8001/api/playlists \
  -b cookies.txt \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Summer Vacation",
    "display_time_seconds": 25,
    "display_mode": "ken_burns_plus",
    "show_image_info": false,
    "show_exif_date": true
  }'
```

**Response:**
```json
{
  "success": true,
  "playlist": {
    "id": 2,
    "name": "Summer Vacation",
    "slug": "summer-vacation",
    ...
  },
  "message": "Playlist created successfully"
}
```

---

#### Update Playlist

**Endpoint:** `PUT /api/playlists/{id}`

**Request:**
```bash
curl -X PUT http://localhost:8001/api/playlists/1 \
  -b cookies.txt \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Updated Name",
    "display_time_seconds": 35,
    "display_mode": "soft_glow"
  }'
```

---

#### Delete Playlist

**Endpoint:** `DELETE /api/playlists/{id}`

**Request:**
```bash
curl -X DELETE http://localhost:8001/api/playlists/1 \
  -b cookies.txt
```

---

#### Get Image Manifest (For Caching)

**Endpoint:** `GET /api/playlists/{id}/images/manifest`

**Authentication:** Public (no auth required)

**Purpose:** Cache preloading on display devices

**Example:**
```bash
curl -X GET http://localhost:8001/api/playlists/1/images/manifest
```

**Response:**
```json
{
  "success": true,
  "playlist_id": 1,
  "playlist_name": "Family Photos",
  "manifest": [
    {
      "id": "665",
      "url": "/api/images/665/smart",
      "filename": "IMG_5106.jpeg",
      "mime_type": "image/jpeg",
      "file_size": 1944622,
      "checksum": "a1a78e4fb0c24249b2ba21d8338b6d63",
      "updated_at": "2025-11-10T15:30:00Z"
    },
    ...
  ],
  "count": 88,
  "total_size": 381600000
}
```

---

### Images

#### Upload Image

**Endpoint:** `POST /api/images`

**Authentication:** Required

**Request:** (multipart/form-data)
```bash
curl -X POST http://localhost:8001/api/images \
  -b cookies.txt \
  -F "file=@/path/to/image.jpg" \
  -F "album_id=1"
```

**Response:**
```json
{
  "success": true,
  "image": {
    "id": 750,
    "filename": "abc123def456.jpeg",
    "original_filename": "image.jpg",
    "width": 4032,
    "height": 3024,
    "file_size": 3500000,
    "mime_type": "image/jpeg",
    "file_hash": "a1b2c3d4e5f6...",
    "uploaded_at": "2025-11-10T16:00:00Z"
  },
  "message": "Image uploaded successfully"
}
```

---

#### Get Image (Smart Endpoint)

**Endpoint:** `GET /api/images/{id}/smart?device_token={token}`

**Authentication:** Device token required

**Returns:** Device-optimized image

**Example:**
```bash
curl -X GET "http://localhost:8001/api/images/665/smart?device_token=9P9P" \
  --output image.jpg
```

**Behavior:**
- Detects device resolution from request headers
- Returns appropriately-sized variant
- Caches result
- JPEG format (converted if needed)

---

#### List Images

**Endpoint:** `GET /api/images?limit=50&offset=0`

**Authentication:** Required

**Query Parameters:**
- `limit` - Number of results (default: 50, max: 100)
- `offset` - Pagination offset
- `album_id` - Filter by album

**Example:**
```bash
curl -X GET "http://localhost:8001/api/images?limit=20&album_id=1" \
  -b cookies.txt
```

---

#### Delete Image

**Endpoint:** `DELETE /api/images/{id}`

**Authentication:** Required

**Request:**
```bash
curl -X DELETE http://localhost:8001/api/images/665 \
  -b cookies.txt
```

**Warning:** Permanent deletion!

---

### Display Devices

#### List Devices

**Endpoint:** `GET /api/display-devices`

**Authentication:** Required (admin)

**Example:**
```bash
curl -X GET http://localhost:8001/api/display-devices \
  -b cookies.txt
```

**Response:**
```json
{
  "success": true,
  "devices": [
    {
      "id": 12,
      "device_token": "9P9P",
      "device_name": "Living Room Display",
      "status": "authorized",
      "playlist_id": 1,
      "resolution": "1080x1920",
      "last_seen": "2025-11-10T16:00:00Z",
      "user_agent": "Mozilla/5.0...",
      "created_at": "2025-11-01T10:00:00Z"
    }
  ]
}
```

---

#### Get Device Status

**Endpoint:** `GET /api/display-devices/status`

**Authentication:** Device cookie (automatic from browser)

**Purpose:** Display devices check their own status

**Example:**
```bash
curl -X GET http://localhost:8001/api/display-devices/status \
  -b device-cookies.txt
```

**Response:**
```json
{
  "id": 12,
  "device_token": "9P9P",
  "status": "authorized",
  "playlist_id": 1,
  "playlist_name": "Family Photos"
}
```

---

#### Update Device

**Endpoint:** `PUT /api/display-devices/{id}`

**Authentication:** Required (admin)

**Request:**
```bash
curl -X PUT http://localhost:8001/api/display-devices/12 \
  -b cookies.txt \
  -H "Content-Type: application/json" \
  -d '{
    "device_name": "Updated Name",
    "playlist_id": 2,
    "status": "authorized"
  }'
```

---

### Scheduler

#### List Schedules

**Endpoint:** `GET /api/scheduler`

**Authentication:** Required

**Example:**
```bash
curl -X GET http://localhost:8001/api/scheduler \
  -b cookies.txt
```

---

#### Create Schedule

**Endpoint:** `POST /api/scheduler`

**Authentication:** Required

**Request:**
```bash
curl -X POST http://localhost:8001/api/scheduler \
  -b cookies.txt \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Workday Schedule",
    "schedule_type": "recurring",
    "days_of_week": [1,2,3,4,5],
    "start_time": "09:00",
    "end_time": "17:00",
    "playlist_id": 1,
    "device_ids": [12],
    "priority": 1,
    "enabled": true
  }'
```

**days_of_week:** 0=Sunday, 1=Monday, ..., 6=Saturday

---

### System

#### Health Check

**Endpoint:** `GET /api/health`

**Authentication:** None (public)

**Example:**
```bash
curl -X GET http://localhost:8001/api/health
```

**Response:**
```json
{
  "status": "healthy",
  "database": "connected",
  "version": "1.0.0",
  "uptime": 86400
}
```

---

#### Get Settings

**Endpoint:** `GET /api/settings`

**Authentication:** Required

**Example:**
```bash
curl -X GET http://localhost:8001/api/settings \
  -b cookies.txt
```

---

#### Update Settings

**Endpoint:** `PUT /api/settings`

**Authentication:** Required (admin)

**Request:**
```bash
curl -X PUT http://localhost:8001/api/settings \
  -b cookies.txt \
  -H "Content-Type: application/json" \
  -d '{
    "default_display_time_seconds": 35,
    "server_base_url": "http://192.168.1.100:8001"
  }'
```

---

## Response Format

### Success Response

**Standard format:**
```json
{
  "success": true,
  "data": { ... },
  "message": "Operation successful"
}
```

**Or:**
```json
{
  "success": true,
  "playlists": [ ... ],  // Resource-specific key
  "message": "Playlists retrieved"
}
```

---

### Error Response

**Standard format:**
```json
{
  "detail": "Error message here",
  "status_code": 400
}
```

**Or:**
```json
{
  "success": false,
  "error": "Detailed error message",
  "message": "Operation failed"
}
```

---

## Error Handling

### Common HTTP Status Codes

| Code | Meaning | Common Cause |
|------|---------|--------------|
| 200 | OK | Request successful |
| 201 | Created | Resource created successfully |
| 400 | Bad Request | Invalid request data |
| 401 | Unauthorized | Not logged in or invalid token |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Duplicate resource |
| 422 | Unprocessable Entity | Validation error |
| 500 | Internal Server Error | Server error |
| 503 | Service Unavailable | Server overloaded |

---

### Error Examples

**401 Unauthorized:**
```json
{
  "detail": "Not authenticated",
  "status_code": 401
}
```

**Solution:** Login first to get session cookie

---

**404 Not Found:**
```json
{
  "detail": "Playlist not found",
  "status_code": 404
}
```

**Solution:** Check resource ID is correct

---

**409 Conflict:**
```json
{
  "detail": "Image with this hash already exists",
  "duplicate_image_id": 123
}
```

**Solution:** Image already uploaded (duplicate detection)

---

## Rate Limiting

### Limits by Endpoint

**Most endpoints:** 1000 requests/hour per user

**Special limits:**

| Endpoint | Limit | Window |
|----------|-------|--------|
| `/api/device-daemon/*` | 20 req/min | Per device |
| `/api/images` (upload) | 100 req/hour | Per user |
| `/api/auth/login` | 10 req/min | Per IP |

---

### Rate Limit Response

**When limit exceeded:**

**Status:** 429 Too Many Requests

**Response:**
```json
{
  "detail": "Rate limit exceeded",
  "retry_after": 60
}
```

**Solution:** Wait `retry_after` seconds before retrying

---

## Examples

### Example 1: Bulk Image Upload

**Python script:**

```python
import requests
import glob

# Login
session = requests.Session()
login_response = session.post(
    'http://192.168.1.100:8001/api/auth/login',
    json={'username': 'admin', 'password': 'your-password'}
)

if not login_response.json()['success']:
    print("Login failed!")
    exit(1)

# Upload all images in directory
image_files = glob.glob('/path/to/photos/*.jpg')

for image_path in image_files:
    with open(image_path, 'rb') as f:
        files = {'file': f}
        data = {'album_id': 1}  # Optional
        
        response = session.post(
            'http://192.168.1.100:8001/api/images',
            files=files,
            data=data
        )
        
        if response.json()['success']:
            print(f"✅ Uploaded: {image_path}")
        else:
            print(f"❌ Failed: {image_path} - {response.json().get('error')}")

print("Upload complete!")
```

---

### Example 2: Create Playlist from API

**Python script:**

```python
import requests

# Login
session = requests.Session()
session.post(
    'http://192.168.1.100:8001/api/auth/login',
    json={'username': 'admin', 'password': 'your-password'}
)

# Create playlist
playlist_response = session.post(
    'http://192.168.1.100:8001/api/playlists',
    json={
        'name': 'API Created Playlist',
        'display_time_seconds': 30,
        'display_mode': 'ken_burns_plus'
    }
)

playlist_id = playlist_response.json()['playlist']['id']
print(f"Created playlist ID: {playlist_id}")

# Get all images
images_response = session.get('http://192.168.1.100:8001/api/images')
image_ids = [img['id'] for img in images_response.json()['images']]

# Add images to playlist
for image_id in image_ids[:50]:  # First 50 images
    session.post(
        f'http://192.168.1.100:8001/api/playlists/{playlist_id}/images',
        json={'image_id': image_id}
    )

print(f"Added {min(50, len(image_ids))} images to playlist")
```

---

### Example 3: Monitor System Status

**Bash script:**

```bash
#!/bin/bash

# Login and save cookie
curl -X POST http://192.168.1.100:8001/api/auth/login \
  -H "Content-Type: application/json" \
  -c cookies.txt \
  -d '{"username":"admin","password":"your-password"}'

# Get health status
echo "System Health:"
curl -s http://192.168.1.100:8001/api/health | jq '.'

# Get device status
echo "\nDisplay Devices:"
curl -s http://192.168.1.100:8001/api/display-devices \
  -b cookies.txt | jq '.devices[] | {name, status, playlist}'

# Get storage stats
echo "\nStorage Statistics:"
curl -s http://192.168.1.100:8001/api/storage/statistics \
  -b cookies.txt | jq '.statistics'

# Cleanup
rm cookies.txt
```

---

### Example 4: Automated Playlist Rotation

**JavaScript (Node.js):**

```javascript
const axios = require('axios');

const api = axios.create({
  baseURL: 'http://192.168.1.100:8001/api',
  withCredentials: true  // Include cookies
});

async function rotatePlaylist(deviceId, playlistIds) {
  // Login
  await api.post('/auth/login', {
    username: 'admin',
    password: 'your-password'
  });
  
  // Rotate through playlists every hour
  let index = 0;
  setInterval(async () => {
    const playlistId = playlistIds[index % playlistIds.length];
    
    await api.put(`/display-devices/${deviceId}`, {
      playlist_id: playlistId
    });
    
    console.log(`Switched to playlist ${playlistId}`);
    index++;
  }, 3600000);  // Every hour
}

// Usage
rotatePlaylist(12, [1, 2, 3]);  // Rotate between playlists 1, 2, 3
```

---

### Example 5: Query Image Metadata

**cURL with jq processing:**

```bash
# Login
curl -X POST http://localhost:8001/api/auth/login \
  -c cookies.txt \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"your-password"}'

# Get all images and filter by EXIF date
curl -s http://localhost:8001/api/images \
  -b cookies.txt | \
  jq '.images[] | select(.exif.DateTimeOriginal | startswith("2025:07")) | {id, filename, date: .exif.DateTimeOriginal}'

# Output: All images from July 2025
```

---

## WebSocket API

### Device WebSocket

**Endpoint:** `ws://YOUR_SERVER_IP:3003/api/ws/device`

**Authentication:** Device token via cookie

**Connect:**
```javascript
const ws = new WebSocket('ws://192.168.1.100:3003/api/ws/device');

ws.onopen = () => {
  console.log('Connected!');
};

ws.onmessage = (event) => {
  const message = JSON.parse(event.data);
  console.log('Received:', message);
  
  switch(message.type) {
    case 'playlist_update':
      // Reload playlist
      break;
    case 'command':
      // Execute command
      if (message.command === 'refresh_browser') {
        window.location.reload();
      }
      break;
    case 'clear_cache':
      // Clear IndexedDB cache
      break;
  }
};
```

---

### Admin WebSocket

**Endpoint:** `ws://YOUR_SERVER_IP:3003/api/ws/admin`

**Authentication:** Admin session cookie

**Send Command:**
```javascript
const ws = new WebSocket('ws://192.168.1.100:3003/api/ws/admin');

ws.onopen = () => {
  // Send refresh command to device
  ws.send(JSON.stringify({
    type: 'send_command',
    device_token: '9P9P',
    command: 'refresh_browser'
  }));
};
```

---

## Advanced Usage

### Pagination

**Large result sets:**

```bash
# Get first 50 images
curl "http://localhost:8001/api/images?limit=50&offset=0" -b cookies.txt

# Get next 50 images
curl "http://localhost:8001/api/images?limit=50&offset=50" -b cookies.txt

# Get images 100-150
curl "http://localhost:8001/api/images?limit=50&offset=100" -b cookies.txt
```

---

### Filtering

**Filter images by album:**
```bash
curl "http://localhost:8001/api/images?album_id=1&limit=100" -b cookies.txt
```

**Filter playlists by name:**
```bash
curl "http://localhost:8001/api/playlists?search=vacation" -b cookies.txt
```

---

### Batch Operations

**Python example - Delete multiple images:**

```python
import requests

session = requests.Session()
session.post('http://192.168.1.100:8001/api/auth/login',
            json={'username': 'admin', 'password': 'pass'})

# Delete images 100-110
for image_id in range(100, 111):
    response = session.delete(
        f'http://192.168.1.100:8001/api/images/{image_id}'
    )
    print(f"Deleted {image_id}: {response.json()['success']}")
```

---

## Best Practices

### Error Handling

**Always check response status:**

```python
response = requests.get('http://localhost:8001/api/playlists')

if response.status_code == 200:
    data = response.json()
    if data.get('success'):
        # Process data
        playlists = data['playlists']
    else:
        print(f"Error: {data.get('error')}")
elif response.status_code == 401:
    print("Authentication required")
elif response.status_code == 404:
    print("Resource not found")
else:
    print(f"Unexpected error: {response.status_code}")
```

---

### Session Management

**Reuse session objects:**

```python
import requests

# Create session once
session = requests.Session()

# Login once
session.post(API_URL + '/auth/login', json=credentials)

# Reuse for all requests (cookies persist)
session.get(API_URL + '/playlists')
session.post(API_URL + '/images', files=files)
session.put(API_URL + '/playlists/1', json=data)

# No need to pass cookies manually!
```

---

### Rate Limit Handling

**Implement retry with backoff:**

```python
import time

def api_call_with_retry(func, max_retries=3):
    for attempt in range(max_retries):
        try:
            response = func()
            if response.status_code == 429:
                retry_after = int(response.headers.get('Retry-After', 60))
                print(f"Rate limited, waiting {retry_after}s...")
                time.sleep(retry_after)
                continue
            return response
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            time.sleep(2 ** attempt)  # Exponential backoff
    return None
```

---

### Timeout Configuration

**Set appropriate timeouts:**

```python
import requests

# Short timeout for health checks
requests.get('http://localhost:8001/api/health', timeout=5)

# Longer timeout for uploads
requests.post('http://localhost:8001/api/images', 
              files=files, timeout=300)  # 5 minutes

# No timeout for long operations
requests.get('http://localhost:8001/api/some-long-task', timeout=None)
```

---

## Security Considerations

### Never Hardcode Credentials

**Bad:**
```python
password = "admin123"  # ❌ Don't do this!
```

**Good:**
```python
import os
password = os.environ.get('GLOWWORM_PASSWORD')  # ✅ Use environment variables
```

---

### Use HTTPS in Production

**Development:**
```python
api_url = "http://localhost:8001/api"  # OK for testing
```

**Production:**
```python
api_url = "https://photos.yourdomain.com/api"  # ✅ Always HTTPS
verify_ssl = True  # ✅ Verify certificates
```

---

### Validate Input

**Sanitize user input:**

```python
import re

def sanitize_filename(filename):
    # Remove path traversal attempts
    filename = os.path.basename(filename)
    # Remove special characters
    filename = re.sub(r'[^a-zA-Z0-9._-]', '', filename)
    return filename

# Use sanitized filename in API calls
```

---

## Limitations

**Current API limitations:**

- ❌ No API versioning yet (`/api/v1/...`)
- ❌ No GraphQL support
- ❌ No streaming uploads (large files upload slowly)
- ❌ No bulk operations endpoint (must loop)
- ❌ No webhook support (future feature)

**Planned improvements:**
- [ ] API versioning
- [ ] Bulk operations
- [ ] Webhooks for events
- [ ] GraphQL endpoint
- [ ] OAuth2 tokens (vs cookies)

---

## Complete Endpoint Reference

### Authentication
```
POST   /api/auth/login          - Login (get session cookie)
POST   /api/auth/logout         - Logout
GET    /api/auth/me             - Get current user info
```

### Images
```
GET    /api/images              - List images (paginated)
POST   /api/images              - Upload image
GET    /api/images/{id}         - Get image metadata
GET    /api/images/{id}/smart   - Get optimized image (public with token)
PUT    /api/images/{id}         - Update image metadata
DELETE /api/images/{id}         - Delete image
```

### Playlists
```
GET    /api/playlists                    - List playlists
POST   /api/playlists                    - Create playlist
GET    /api/playlists/{id}               - Get playlist details
PUT    /api/playlists/{id}               - Update playlist
DELETE /api/playlists/{id}               - Delete playlist
GET    /api/playlists/{id}/images        - Get playlist images
POST   /api/playlists/{id}/images        - Add image to playlist
DELETE /api/playlists/{id}/images/{img_id} - Remove image from playlist
GET    /api/playlists/{id}/images/manifest - Get cache manifest (public)
```

### Display Devices
```
GET    /api/display-devices        - List all devices (admin)
GET    /api/display-devices/status - Get own device status (device)
POST   /api/display-devices        - Register new device
PUT    /api/display-devices/{id}   - Update device
DELETE /api/display-devices/{id}   - Delete device
POST   /api/display-devices/{id}/refresh - Send refresh command
POST   /api/display-devices/{id}/cache/clear - Send clear cache command
```

### Scheduler
```
GET    /api/scheduler         - List all schedules
POST   /api/scheduler         - Create schedule
GET    /api/scheduler/{id}    - Get schedule details
PUT    /api/scheduler/{id}    - Update schedule
DELETE /api/scheduler/{id}    - Delete schedule
```

### Albums
```
GET    /api/albums            - List albums
POST   /api/albums            - Create album
PUT    /api/albums/{id}       - Update album
DELETE /api/albums/{id}       - Delete album
```

### System
```
GET    /api/health            - Health check (public)
GET    /api/settings          - Get system settings
PUT    /api/settings          - Update system settings
```

---

## Tools & Libraries

### Recommended HTTP Clients

**Python:**
```python
import requests  # ✅ Recommended
import httpx     # ✅ Modern alternative
```

**JavaScript/Node.js:**
```javascript
const axios = require('axios');  // ✅ Recommended
const fetch = require('node-fetch');  // ✅ Built-in alternative
```

**Command Line:**
```bash
curl  # ✅ Universal
httpie  # ✅ User-friendly alternative
```

---

### Testing Tools

**Postman:**
- Import Glowworm API collection
- Test endpoints interactively
- Generate code snippets

**Insomnia:**
- Alternative to Postman
- Clean interface
- GraphQL support (future)

**HTTPie:**
```bash
# More readable than curl
http POST localhost:8001/api/auth/login username=admin password=pass
http GET localhost:8001/api/playlists Cookie:session=...
```

---

## Next Steps

**Start Using API:**
- **Login** - Get session cookie
- **Explore** - Try endpoints with curl
- **Automate** - Build your integration
- **Monitor** - Watch for errors

**Related Documentation:**
- **[User Guide](User-Guide)** - Web interface equivalent operations
- **[Configuration](Configuration)** - API endpoint configuration
- **[Security](Security-and-User-Management)** - API security
- **[Troubleshooting](Troubleshooting-and-FAQ)** - API error solutions

**Need more endpoints?**
- Open feature request on GitHub
- Contribute code (API is FastAPI - easy to extend)
- Use browser DevTools to see what admin panel uses

**Happy automating!** 🤖

