# Image Management Best Practices

Get the most out of your photo library.

---

## Table of Contents

1. [Image Selection & Preparation](#image-selection--preparation)
2. [Upload Strategies](#upload-strategies)
3. [Organization Strategies](#organization-strategies)
4. [Quality vs File Size](#quality-vs-file-size)
5. [Playlist Curation](#playlist-curation)
6. [Storage Management](#storage-management)

---

## Image Selection & Preparation

### Pre-Upload Optimization

**Before uploading hundreds of photos:**

**1. Curate Your Collection**
- ✅ Select best photos only (quality over quantity)
- ✅ Remove duplicates manually (similar shots)
- ✅ Remove blurry/out-of-focus photos
- ✅ Remove test shots and mistakes
- ❌ Don't upload everything (be selective)

**Benefits:**
- Smaller storage requirements
- Faster uploads
- Better slideshow experience
- Easier to manage

---

**2. Organize Before Upload**
```
Create folder structure:
Family/
  2024/
    Vacation/
    Holidays/
    Birthdays/
  2025/
    Winter/
    Spring/

Then upload folder-by-folder into appropriate albums
```

**Benefits:**
- Logical organization
- Easy to find images later
- Simpler playlist creation
- Better user experience

---

**3. Resize Large Images (Optional)**

**When to resize:**
- Images >8000 pixels wide (unnecessary for most displays)
- RAW files converted to JPEG
- Want faster uploads

**How to resize:**
```bash
# Install ImageMagick
sudo apt install imagemagick

# Batch resize to 4K max (preserves aspect ratio)
for img in *.jpg; do
  convert "$img" -resize '3840x3840>' -quality 90 "resized/$img"
done
```

**Target sizes:**
- 4K display: 3840×2160 max
- 1080p display: 1920×1080 max
- General purpose: 2560×1440 (2K)

---

**4. Format Recommendations**

**Upload as-is:**
- ✅ JPEG from camera (already optimized)
- ✅ HEIC from iPhone (auto-converts)
- ✅ PNG if transparency needed
- ✅ Modern formats (WebP, AVIF)

**Convert before upload:**
- ❌ RAW (CR2, NEF, ARW) → JPEG
- ❌ BMP → JPEG or PNG
- ❌ TIFF → JPEG (unless archival quality needed)

**Batch conversion:**
```bash
# RAW to JPEG (requires dcraw or darktable)
for raw in *.CR2; do
  dcraw -c -w "$raw" | convert - "${raw%.CR2}.jpg"
done
```

---

## Upload Strategies

### Batch Uploads

**Best practice for initial library:**

**1. Upload by Album/Event**
```
Day 1: Upload "Vacation 2024" (200 images)
Day 2: Upload "Holidays 2024" (150 images)
Day 3: Upload "Family 2025" (300 images)

vs.

Day 1: Upload all 650 images at once ❌
```

**Benefits:**
- Easier to track progress
- Can organize as you go
- Less overwhelming
- Resume friendly (if connection issues)

---

**2. Use Bulk Upload Feature**
```
Select multiple files (Ctrl+Click or Shift+Click)
Drag and drop all at once
Glowworm uploads in parallel (5-10 at a time)
Progress bar shows overall completion
```

**Tips:**
- 50-100 images per batch (sweet spot)
- Don't upload 1000+ at once (timeout risk)
- Wait for batch to complete before next batch

---

**3. Off-Peak Uploads**
```
Large uploads: Do overnight or during low-usage times
Network impact: Reduced congestion
Server load: Better performance
```

---

### Upload Validation

**After upload, verify:**

**1. Check image count:**
```
Admin Panel → Images
Verify count matches expected
```

**2. Check for upload errors:**
```
Browser console (F12)
Look for failed uploads (red errors)
```

**3. Verify EXIF extraction:**
```
Click random image → Check EXIF data shown
If missing: EXIF not in original file (normal for screenshots)
```

**4. Check thumbnails generated:**
```
Images should show thumbnails immediately
If placeholder icon: Thumbnail generation failed (check Celery logs)
```

---

## Organization Strategies

### Album Structure

**Recommended organization patterns:**

**By Year + Event:**
```
Albums:
- 2023 Vacation
- 2023 Holidays
- 2024 Vacation
- 2024 Holidays
- 2025 Winter
```

**By Category:**
```
Albums:
- Family
- Friends
- Travel
- Pets
- Events
- Landscapes
```

**By Location:**
```
Albums:
- Home
- Europe Trip
- California
- New York
- National Parks
```

**Hybrid (Best for Large Libraries):**
```
Albums:
- Family 2024
- Family 2025
- Travel - Europe 2024
- Travel - Asia 2025
- Events - Weddings
- Events - Birthdays
```

---

### Naming Conventions

**Good album names:**
- ✅ "Family Reunion 2024"
- ✅ "Summer Vacation - Greece"
- ✅ "Wedding - John & Jane"
- ✅ "Pets - Max the Dog"

**Bad album names:**
- ❌ "Album 1"
- ❌ "Photos"
- ❌ "Misc"
- ❌ "Untitled"

**Tips:**
- Include year (helps with sorting)
- Be specific (not generic)
- Use descriptive names (self-documenting)
- Consistent format (easier to scan)

---

### Playlist Naming

**Good playlist names:**
- ✅ "Best of 2024 - Family Highlights"
- ✅ "Living Room - Daily Rotation"
- ✅ "Office - Professional Photos"
- ✅ "Seasonal - Winter Wonderland"

**Include context:**
- Location (if playlist tied to specific display)
- Audience (family vs professional)
- Season/theme (easier to find later)
- Purpose (daily, special events, etc.)

---

## Quality vs File Size

### Understanding Trade-Offs

**File Size Factors:**
- Resolution (pixels) - Biggest impact
- JPEG quality (0-100) - Moderate impact
- Complexity (detail) - Small impact

**Example:**
```
Same image, different settings:

4000×3000 @ 95% quality = 8MB
4000×3000 @ 85% quality = 4MB  (↓50% size, minimal visual difference)
2000×1500 @ 85% quality = 1MB  (↓87.5% size, suitable for 1080p)
```

---

### Recommended Settings

**For Different Use Cases:**

**Archival (Maximum Quality):**
```
Resolution: Original (no resize)
Format: JPEG 95% or PNG (if transparency)
Use: Long-term storage, future-proofing
Trade-off: Large files, slow uploads
```

**Display (Balanced):**
```
Resolution: 4K max (3840×2160)
Format: JPEG 85-90%
Use: Most Glowworm displays
Trade-off: Good quality, reasonable size
```

**Quick Share (Small Files):**
```
Resolution: 1920×1080 max
Format: JPEG 75-80% or WebP
Use: Fast uploads, bandwidth-limited
Trade-off: Smaller quality, very small files
```

---

### Batch Optimization

**Optimize existing uploads:**

**If you already uploaded large files:**
- Glowworm auto-generates variants (helps displays)
- Original files still large (storage impact)
- Consider: Re-upload with optimization (delete originals)

**Pre-optimize future uploads:**
```bash
# Create optimized versions
mkdir optimized
for img in *.jpg; do
  convert "$img" -resize '3840x3840>' -quality 85 "optimized/$img"
done

# Upload from optimized/ directory
```

**Savings:**
```
Original: 100 images × 8MB = 800MB
Optimized: 100 images × 3MB = 300MB
Savings: 62.5% less storage and upload time
```

---

## Playlist Curation

### Image Selection for Playlists

**Variety is key:**

**Mix orientations:**
```
Bad playlist:
- 100 landscape images (repetitive)

Good playlist:
- 60 landscape images (pairs in Ken Burns+)
- 30 portrait images (full screen)
- 10 mixed (variety)
= Visual interest, better pacing
```

**Mix subjects:**
```
Don't: All photos of same person/place
Do: Mix people, places, events
Result: Engaging variety, less repetitive
```

**Mix time periods:**
```
Chronological: Jan→Dec (tells a story)
Or Random: Mix years (nostalgic variety)
```

---

### Playlist Length

**Optimal sizes:**

| Playlist Length | Display Duration (30s/image) | Use Case |
|-----------------|------------------------------|----------|
| 20-50 images | 10-25 minutes | Short events, demos |
| 50-100 images | 25-50 minutes | Standard playlists |
| 100-200 images | 50-100 minutes | Daily rotation |
| 200-500 images | 1.5-4 hours | Minimal repeat |
| 500+ images | 4+ hours | Avoid repetition |

**Recommendations:**
- **Home display:** 100-200 images (sweet spot)
- **Office lobby:** 200-500 images (avoid repeat during day)
- **Event display:** 50-100 images (curated highlights)
- **24/7 public display:** 500+ images (maximum variety)

**Cache impact:**
- 88 images = 380MB cached
- 200 images = 800MB cached
- 500 images = 2GB cached
- Keep within device capacity!

---

### Image Ordering

**Auto-Sort (Chronological):**

**Best for:**
- ✅ Event timelines (wedding, vacation)
- ✅ Historical progression (family growth)
- ✅ Before/after sequences
- ✅ Storytelling

**Requires:**
- EXIF date data (camera date/time)
- Won't work for: Screenshots, scanned photos without EXIF

---

**Manual Ordering (Curated):**

**Best for:**
- ✅ Artistic flow (visual storytelling)
- ✅ Thematic grouping (not chronological)
- ✅ Controlled pacing (build-up, climax, wind-down)
- ✅ Strategic pairing (landscape combos in Ken Burns+)

**Tips:**
- Start with auto-sort, then refine
- Group similar subjects
- Separate portraits from landscapes (or pair landscapes intentionally)
- Test with preview (watch for jarring transitions)

---

### Display Mode Selection

**Match mode to content:**

**Landscape-Heavy Playlist:**
```
Playlist: 80% landscape, 20% portrait
Mode: Ken Burns Plus
Why: Showcases landscape pairing beautifully
```

**Portrait-Heavy Playlist:**
```
Playlist: 70% portrait, 30% landscape
Mode: Default or Soft Glow
Why: Minimal pillarboxing, clean presentation
```

**Mixed Content:**
```
Playlist: 50/50 mix
Mode: Ken Burns Plus or Dreamy Reveal
Why: Handles both well, adds visual interest
```

**Artistic/Gallery:**
```
Playlist: Professional photography, high quality
Mode: Dreamy Reveal or Ken Burns Plus
Why: Showcases individual images, elegant presentation
```

---

## Storage Management

### Monitoring Storage

**Check storage usage:**

```bash
# Total storage
du -sh data/uploads

# By album (if organized in subdirectories)
du -sh data/uploads/*/ | sort -hr

# Database size
docker compose exec mysql mysql -u root -p glowworm -e "
  SELECT 
    COUNT(*) as images,
    ROUND(SUM(file_size) / 1024 / 1024, 2) as total_mb
  FROM images;"
```

---

### Cleaning Up

**Find large files:**
```bash
# Files >10MB
find data/uploads -type f -size +10M -exec ls -lh {} \;

# Top 20 largest files
find data/uploads -type f -exec ls -s {} \; | sort -rn | head -20
```

**Remove unused images:**

**Strategy 1: Delete images not in any playlist**
```sql
-- Find unused images
SELECT id, filename FROM images 
WHERE id NOT IN (
  SELECT DISTINCT image_id FROM playlist_images
);

-- Delete via admin panel or API
```

**Strategy 2: Archive old images**
```bash
# Move to archive (not delete)
mkdir ~/glowworm-archive-2023
mv data/uploads/old-batch-* ~/glowworm-archive-2023/

# Update database to remove references
# Or keep in database for records
```

---

### Storage Expansion

**When running out of space:**

**Option 1: Add external drive**
```bash
# Mount drive
sudo mkdir /mnt/glowworm-storage
sudo mount /dev/sda1 /mnt/glowworm-storage

# Update docker-compose.yml
volumes:
  - /mnt/glowworm-storage:/app/uploads

# Restart
docker compose down
docker compose up -d
```

**Option 2: Move to NAS**
```bash
# Mount NAS
sudo mount -t nfs nas.local:/photos /mnt/nas-photos

# Update docker-compose.yml
volumes:
  - /mnt/nas-photos:/app/uploads
```

---

## Workflow Best Practices

### New Photo Upload Workflow

**Recommended process:**

```
1. Import photos from camera/phone to computer
   ↓
2. Review and cull (delete bad shots)
   ↓
3. Organize into folders by event
   ↓
4. Resize if >4K (optional optimization)
   ↓
5. Upload to Glowworm (batch by folder)
   ↓
6. Create album for event
   ↓
7. Add to existing playlists or create new
   ↓
8. Verify images display correctly
```

**Time:** 15-30 minutes for 100 photos

---

### Seasonal Playlist Rotation

**Create seasonal themes:**

**Spring (Mar-May):**
```
Album: "Spring Flowers"
Theme: Renewal, growth, fresh starts
Photos: Blooming flowers, green landscapes, Easter
```

**Summer (Jun-Aug):**
```
Album: "Summer Adventures"
Theme: Energy, outdoor, vacation
Photos: Beach, hiking, sunny days, travel
```

**Fall (Sep-Nov):**
```
Album: "Autumn Colors"
Theme: Harvest, change, cozy
Photos: Fall foliage, pumpkins, Thanksgiving
```

**Winter (Dec-Feb):**
```
Album: "Winter Wonderland"
Theme: Holidays, snow, warmth
Photos: Christmas, snow, cozy indoor scenes
```

**Automate with scheduler:**
```
Mar 1: Switch to Spring playlist (annual)
Jun 1: Switch to Summer playlist (annual)
Sep 1: Switch to Fall playlist (annual)
Dec 1: Switch to Winter playlist (annual)
```

---

### Event-Based Playlists

**Create dedicated playlists for special occasions:**

**Birthdays:**
```
Playlist: "Mom's Birthday Memories"
Content: Photos of mom through the years
Duration: Birthday month
Display: Show for week of birthday
```

**Anniversaries:**
```
Playlist: "Our 25 Years Together"
Content: Chronological marriage photos
Auto-sort: By EXIF date
Display: Anniversary day (recurring annually)
```

**Holidays:**
```
Playlist: "Christmas Memories"
Content: Holiday photos from all years
Display: December 1-25
Priority: High (overrides regular playlists)
```

---

## Advanced Organization

### Tagging Strategy (Future Feature)

**When tagging is added:**
```
Image tags: "family", "vacation", "beach", "2024"
Smart playlists: Auto-populate based on tags
Example: "Show all 'family' + 'vacation' tagged photos"
```

**Current workaround:**
- Use album names as tags
- Create specific albums for themes
- Example: Album "Vacation - Beach - 2024"

---

### Duplicate Management

**Glowworm's duplicate detection:**
- Detects identical files (MD5 hash)
- Prevents upload of exact duplicates
- Shows warning: "Image already exists"

**Limitations:**
- Doesn't detect similar photos (different files)
- Doesn't detect edited versions
- Doesn't detect different formats of same image

**Manual duplicate finding:**
```bash
# Find images with same filename (different paths)
find data/uploads -type f -printf '%f\n' | sort | uniq -d

# Visually similar: Use external tools like
# - dupeguru (GUI)
# - findimagedupes (CLI)
```

---

### EXIF Data Utilization

**Leverage EXIF for organization:**

**Auto-sort chronologically:**
```
Playlist → Auto-Sort button
Orders by EXIF DateTimeOriginal
Perfect for event timelines
```

**Display EXIF date on slideshow:**
```
Playlist settings → Show EXIF Date: ON
Lower-right corner shows: "July 4, 2024"
```

**Filter by date (future feature):**
```
Find all photos from: July 2024
Create playlist from: 2023 vacation dates
```

---

## Quality vs File Size

### Quality Settings Comparison

**Visual quality test:**

| JPEG Quality | File Size | Visual Difference | Recommendation |
|--------------|-----------|-------------------|----------------|
| 100% | 8.0 MB | Perfect | Archival only |
| 95% | 6.5 MB | Imperceptible | Unnecessary |
| 90% | 4.5 MB | Barely noticeable | Good choice |
| 85% | 3.0 MB | Slight (acceptable) | **Recommended** |
| 80% | 2.2 MB | Noticeable | Budget/bandwidth limited |
| 75% | 1.8 MB | Obvious | Not recommended |
| 70% | 1.5 MB | Poor | Avoid |

**Sweet spot:** 85-90% quality for most users

---

### Format Comparison

**For same visual quality:**

| Format | File Size | Browser Support | Notes |
|--------|-----------|-----------------|-------|
| JPEG 85% | 3.0 MB | ✅ Universal | Standard choice |
| WebP 85% | 2.1 MB | ✅ Modern browsers | 30% smaller than JPEG |
| AVIF 85% | 1.5 MB | ⚠️ Newest browsers | 50% smaller, cutting edge |
| PNG lossless | 12.0 MB | ✅ Universal | Use only for transparency |

**Recommendation:** JPEG 85% for best compatibility

---

## Playlist Curation Tips

### Visual Flow

**Create intentional pacing:**

**Build energy:**
```
Start: Calm landscape
Middle: Action, people, events
End: Peaceful sunset
```

**Theme progression:**
```
Start: Establishing shots (location)
Middle: Detail shots (close-ups)
End: Wide shots (context)
```

**Color harmony:**
```
Avoid: Jarring color shifts
Example: Sunset (orange) → Beach (blue) → Forest (green) ✅
Not: Sunset (orange) → Neon city (harsh) → Beach (blue) ❌
```

---

### Duration Recommendations

**By image type:**

| Image Type | Recommended Time | Reason |
|------------|------------------|--------|
| Portraits (people) | 25-35s | More to see (faces, expressions) |
| Landscapes (scenic) | 20-30s | Less complex, quicker to process |
| Action (sports, events) | 15-25s | High energy, faster pace |
| Artistic/Abstract | 30-45s | Allow appreciation |
| Text/Info | 45-60s | Need time to read |

---

### Audience Considerations

**Home family display:**
- Include everyone (kids, adults, pets)
- Mix events and everyday moments
- Update regularly (add recent photos)
- Length: 100-200 images

**Office/Business:**
- Professional images only (no personal family photos)
- Brand-aligned content
- High-quality photography
- Length: 200-500 images (avoid repetition during workday)

**Public display (lobby, retail):**
- Appropriate for all audiences
- No personal/private content
- High visual impact
- Length: 500+ images (minimize repeat in single day)

**Event display (wedding, party):**
- Event-specific photos only
- Curated highlights (best shots)
- Chronological often best
- Length: 50-100 images (focus quality over quantity)

---

## Advanced Tips

### Landscape Pairing Strategy

**For Ken Burns Plus mode:**

**Intentional pairing:**
```
Pair visually complementary landscapes:
- Similar colors (both blue ocean shots)
- Contrasting subjects (mountains + beach)
- Same location, different times (day + night)
```

**Avoid pairing:**
```
- Portrait + landscape (breaks pairing)
- Vastly different tones (happy + somber)
- Competing subjects (too busy)
```

**Visual indicators:**
```
Admin panel shows: [ IMG_1 ][ IMG_2 ]
Green brackets = paired
Rearrange to optimize pairing
```

---

### Memory Management

**For large playlists:**

**Cache considerations:**
```
88 images = 380MB (fine)
200 images = 800MB (fine)
500 images = 2GB (approaching limit on some devices)
1000 images = 4GB (may exceed quota on Raspberry Pi)
```

**Solutions for very large playlists:**
- Split into multiple smaller playlists
- Use scheduler to rotate between smaller playlists
- Let cache LRU eviction handle (keeps most recent)
- Or accept not all images cached (network fallback)

---

### Testing Playlists

**Before deploying to displays:**

**1. Preview in admin panel**
```
Admin Panel → Playlists → Preview button
Watch for 2-3 minutes
Check: Flow, pacing, transitions
```

**2. Test on display device**
```
Assign to test display
Watch full rotation (or significant portion)
Note: Jarring transitions, awkward pairings
```

**3. Gather feedback**
```
Ask family/team: "How does this look?"
Adjust based on feedback
Iterate until satisfied
```

---

## Summary

Best practices for image management:

**Preparation:**
- ✅ Curate before upload (select best)
- ✅ Organize by event/theme
- ✅ Optimize file sizes (resize large images)
- ✅ Use appropriate formats (JPEG 85%)

**Organization:**
- ✅ Logical album structure
- ✅ Descriptive naming
- ✅ Consistent conventions
- ✅ Regular maintenance

**Playlists:**
- ✅ Intentional curation (not just "all photos")
- ✅ Appropriate length (100-200 for home use)
- ✅ Visual variety (mix orientations, subjects)
- ✅ Strategic pairing (landscape combos)

**Maintenance:**
- ✅ Regular cleanup (remove unused)
- ✅ Monitor storage (don't fill disk)
- ✅ Update playlists (add recent photos)
- ✅ Test before deploying

**Result:** Beautiful, well-organized photo displays! 📸✨

---

## Related Documentation

- **[User Guide](User-Guide)** - How to upload and organize
- **[Features Overview](Features-Overview)** - Feature capabilities
- **[Display Modes](Display-Modes-Guide)** - Mode selection by content
- **[Performance](Performance-and-Optimization)** - File size optimization

