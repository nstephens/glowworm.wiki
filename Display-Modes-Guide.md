# Display Modes Guide

Visual guide to Glowworm's display modes and animation styles.

---

## Table of Contents

1. [Overview](#overview)
2. [Default Mode](#default-mode)
3. [Ken Burns Plus](#ken-burns-plus)
4. [Soft Glow](#soft-glow)
5. [Ambient Pulse](#ambient-pulse)
6. [Dreamy Reveal](#dreamy-reveal)
7. [Stacked Reveal](#stacked-reveal)
8. [Choosing a Mode](#choosing-a-mode)
9. [Performance Comparison](#performance-comparison)

---

## Overview

Display modes control how images transition and animate during the slideshow.

### Available Modes

| Mode | Visual Style | CPU Usage | Best For |
|------|--------------|-----------|----------|
| Default | Simple fades | Low | Universal, maximum compatibility |
| Ken Burns Plus | Zoom + pan + split | Medium | Professional, modern aesthetic |
| Soft Glow | Luminosity transitions | Low | Calming, subtle |
| Ambient Pulse | Breathing effect | Low | Background, ambient |
| Dreamy Reveal | Elegant fade-in | Medium | Artistic, galleries |
| Stacked Reveal | Layered transitions | High | High-end, impressive |

---

### Setting Display Mode

**Per-Playlist:**

1. Navigate to **Playlists**
2. Click **"Edit"** on target playlist
3. Select **"Display Mode"** dropdown
4. Choose mode
5. Click **"Save"**
6. ✅ Displays update immediately via WebSocket

**Changes apply to:**
- All displays showing that playlist
- Immediate effect (no refresh needed)

---

## Default Mode

### Description

**Clean, professional fade transitions**

**Visual behavior:**
- Portrait images: Full screen
- Landscape images: Paired side-by-side (if consecutive)
- Transition: Simple cross-fade (1 second)
- No zoom, pan, or special effects

---

### When to Use

**Perfect for:**
- ✅ Maximum compatibility (works everywhere)
- ✅ Low-power devices (Pi 3, old laptops)
- ✅ Battery-powered displays (tablets)
- ✅ When simplicity is key
- ✅ Professional/business environments
- ✅ Users who prefer minimal animation

**Avoid if:**
- ❌ Want modern, dynamic look (use Ken Burns+)
- ❌ Want artistic effects (use Dreamy Reveal)

---

### Performance

**CPU Usage:** 5-10%  
**GPU Usage:** Minimal  
**Memory:** Low  
**Works on:** All devices, even Pi Zero  

---

### Visual Example

```
Image 1 (portrait): [====== Full Screen ======]
                    Fade out ↓
Image 2 (landscape): [=== Left ===][=== Right ===]
                     Paired split-screen
                    Fade out ↓
Image 3 (portrait): [====== Full Screen ======]
```

**Smooth, predictable, reliable.**

---

## Ken Burns Plus

### Description

**Gentle zoom and pan effects with intelligent dual-image split screen**

**Visual behavior:**
- Portrait images: Full screen with subtle zoom
- Landscape pairs: Split screen (left/right) with independent zoom/pan
- Each image zooms 1.05x to 1.3x
- Slow pan from random position to center or vice versa
- Smooth, organic movement

**Named after:** Ken Burns documentary style

---

### When to Use

**Perfect for:**
- ✅ Professional presentations
- ✅ Modern, dynamic aesthetic
- ✅ Landscape-heavy collections (auto-pairing)
- ✅ Art galleries and exhibitions
- ✅ Photography showcases
- ✅ High-end displays

**Avoid if:**
- ❌ Low-power device (Pi 3, may be choppy)
- ❌ User prefers static images
- ❌ Performance priority over aesthetics

---

### Performance

**CPU Usage:** 20-40% (Pi 4), 10-20% (Pi 5)  
**GPU Usage:** Hardware-accelerated (CSS transforms)  
**Memory:** Medium  
**Minimum Device:** Pi 4 (4GB) for smooth operation  
**Recommended:** Pi 5 for best experience  

**Resolution impact:**
- 1080p: ✅ Smooth on Pi 4+
- 4K: ⚠️ May be choppy on Pi 4, ✅ smooth on Pi 5

---

### Visual Example

```
Image 1 (portrait): [====== Full Screen ======]
                    Zooms from 1.0x to 1.2x over 30 seconds
                    Pans from top-left to center
                    ↓
Image 2+3 (landscape pair):
[=== Left Image ===][=== Right Image ===]
 Zoom: 1.0→1.15x     Zoom: 1.0→1.15x
 Pan: Center→Offset  Pan: Offset→Center
 Independent movement creates depth
                    ↓
Image 4 (portrait): [====== Full Screen ======]
                    Zoom + pan effect
```

**Dynamic, engaging, professional quality.**

---

### Smart Pairing Behavior

**Automatic landscape detection:**

```
Playlist sequence:
1. IMG_5106.jpeg (landscape) ┐
2. IMG_3596.jpeg (landscape) ┘ Paired → Split screen
3. IMG_1863.jpeg (portrait)    → Full screen
4. IMG_6468.jpeg (landscape) ┐
5. IMG_5724.jpeg (landscape) ┘ Paired → Split screen
```

**Visual indicators in admin panel:**
- Green brackets `[ ]` show paired images
- Helps plan visual flow
- Reorder to optimize pairing

---

## Soft Glow

### Description

**Subtle luminosity transitions with breathing effect**

**Visual behavior:**
- Gentle brightness changes during transitions
- Soft, calming atmosphere
- Minimal animation
- Focus on the images, not the effects

---

### When to Use

**Perfect for:**
- ✅ Bedrooms and relaxation spaces
- ✅ Meditation or yoga studios
- ✅ Waiting rooms (calming effect)
- ✅ Low-distraction environments
- ✅ Users who find Ken Burns too "busy"

**Avoid if:**
- ❌ Want high energy (use Ken Burns+)
- ❌ Minimal effects preferred (use Default)

---

### Performance

**CPU Usage:** 10-15%  
**GPU Usage:** Low (simple opacity transitions)  
**Memory:** Low  
**Works on:** All devices  

---

### Visual Example

```
Image 1: Displayed at 100% brightness
         ↓
         Gentle fade to 80% brightness
         ↓
         Cross-fade to Image 2
         ↓
Image 2: Fades in at 80% brightness
         ↓
         Gentle brighten to 100%
         ↓
         Cycle repeats
```

**Calming, meditative, non-intrusive.**

---

## Ambient Pulse

### Description

**Rhythmic breathing light effect**

**Visual behavior:**
- Slow brightness cycling (breathe in/out)
- Meditative rhythm
- Minimal animation overhead
- Background-appropriate

---

### When to Use

**Perfect for:**
- ✅ Ambient displays (background decoration)
- ✅ Meditation spaces
- ✅ Spa or wellness centers
- ✅ Low-attention environments
- ✅ Displays meant to be noticed peripherally

**Avoid if:**
- ❌ Primary focus display (too subtle)
- ❌ Photography showcase (effect distracts from images)

---

### Performance

**CPU Usage:** 5-10%  
**GPU Usage:** Minimal  
**Memory:** Low  
**Works on:** All devices  

---

### Visual Example

```
Image 1: 
100% brightness → 85% brightness → 100% brightness
(Slow pulse, ~3-5 second cycle)
         ↓
         Cross-fade to Image 2
         ↓
Image 2:
85% brightness → 100% brightness → 85% brightness
(Continue pulsing rhythm)
```

**Gentle, rhythmic, atmospheric.**

---

## Dreamy Reveal

### Description

**Elegant fade-in animations with ethereal quality**

**Visual behavior:**
- Images fade in slowly from darkness
- Slight glow effect during reveal
- Artistic presentation
- Focus on the "reveal" moment

---

### When to Use

**Perfect for:**
- ✅ Art displays and galleries
- ✅ Photography exhibitions
- ✅ High-end presentations
- ✅ Artistic/creative environments
- ✅ Showcasing individual photos (not just background)

**Avoid if:**
- ❌ Quick transitions preferred
- ❌ Low-power device (some overhead)
- ❌ Minimalist preference

---

### Performance

**CPU Usage:** 15-25%  
**GPU Usage:** Medium (glow effects)  
**Memory:** Medium  
**Minimum Device:** Pi 4  
**Recommended:** Pi 5 for smoothest experience  

---

### Visual Example

```
Black screen
         ↓
Image 1 fades in from 0% to 100% (2-3 seconds)
Slight glow/halo effect during fade-in
         ↓
Image 1 displayed fully (25-28 seconds)
         ↓
Fade out to black (1 second)
         ↓
Image 2 fades in with glow effect
         ↓
Cycle repeats
```

**Elegant, artistic, attention-grabbing.**

---

## Stacked Reveal

### Description

**Synchronized dual-image transitions with layered effects**

**Visual behavior:**
- Complex layered transitions
- Multiple images transition simultaneously
- High visual impact
- Advanced animation techniques

---

### When to Use

**Perfect for:**
- ✅ High-end displays (Pi 5, powerful devices)
- ✅ Impressive presentations
- ✅ Events and special occasions
- ✅ "Wow factor" displays
- ✅ Modern art installations

**Avoid if:**
- ❌ Low-power device (will be choppy)
- ❌ Simple preference
- ❌ Performance priority

---

### Performance

**CPU Usage:** 40-60%  
**GPU Usage:** High (complex layering)  
**Memory:** Higher  
**Minimum Device:** Pi 5 (4GB)  
**Not recommended:** Pi 3/4 (will be slow)  

---

### Visual Example

```
Layer 1: Image 1 fades in
         ↓
Layer 2: Image 2 slides in on top
         ↓
         Both visible briefly (stacked effect)
         ↓
Layer 1 fades out
         ↓
Layer 2 becomes main image
         ↓
         Cycle repeats with next pair
```

**Complex, layered, high-impact.**

---

## Choosing a Mode

### Decision Tree

```
Start: What's your priority?
  │
  ├─ Reliability/Compatibility?
  │  └─► Default Mode
  │
  ├─ Professional/Modern look?
  │  └─► Ken Burns Plus
  │
  ├─ Calming/Subtle?
  │  ├─ Very subtle? → Ambient Pulse
  │  └─ Somewhat subtle? → Soft Glow
  │
  ├─ Artistic/Gallery?
  │  └─► Dreamy Reveal
  │
  └─ Maximum "wow factor"?
     └─► Stacked Reveal (if Pi 5)
         └─► Ken Burns Plus (if Pi 4)
```

---

### By Device Type

**Raspberry Pi 3B+:**
- ✅ Default
- ✅ Soft Glow
- ✅ Ambient Pulse
- ⚠️ Ken Burns Plus (may be choppy)
- ❌ Dreamy Reveal
- ❌ Stacked Reveal

**Raspberry Pi 4 (4GB):**
- ✅ All modes except Stacked Reveal
- ✅ Ken Burns Plus works well
- ⚠️ Stacked Reveal (choppy)

**Raspberry Pi 5:**
- ✅ ALL modes smooth
- ✅ Perfect for Stacked Reveal
- ✅ 4K Ken Burns Plus excellent

**Desktop/Laptop:**
- ✅ ALL modes (more than enough power)

---

### By Use Case

**Home Family Room:**
→ **Ken Burns Plus** or **Soft Glow**
- Engaging but not distracting
- Good for landscape-heavy family photos

**Office Lobby:**
→ **Ken Burns Plus** or **Default**
- Professional appearance
- Reliable, smooth operation

**Bedroom:**
→ **Soft Glow** or **Ambient Pulse**
- Calming, non-distracting
- Won't keep you awake

**Art Gallery:**
→ **Dreamy Reveal** or **Ken Burns Plus**
- Showcases individual pieces
- Artistic presentation

**Event Display (Wedding, Party):**
→ **Ken Burns Plus** or **Stacked Reveal**
- High impact
- Engages viewers

**Background Ambient:**
→ **Ambient Pulse** or **Soft Glow**
- Noticed peripherally
- Doesn't demand attention

---

## Performance Comparison

### CPU Usage (Pi 4 @ 1080p)

```
Default:        ████░░░░░░ 10%
Soft Glow:      █████░░░░░ 15%
Ambient Pulse:  ████░░░░░░ 10%
Ken Burns Plus: ███████░░░ 30%
Dreamy Reveal:  ██████░░░░ 25%
Stacked Reveal: ████████░░ 40% (choppy on Pi 4)
```

---

### CPU Usage (Pi 5 @ 1080p)

```
Default:        ██░░░░░░░░ 5%
Soft Glow:      ███░░░░░░░ 8%
Ambient Pulse:  ██░░░░░░░░ 5%
Ken Burns Plus: █████░░░░░ 15%
Dreamy Reveal:  ████░░░░░░ 12%
Stacked Reveal: ██████░░░░ 20%
```

**All modes smooth on Pi 5!** ✅

---

### Power Consumption

**Estimated additional power draw:**

| Mode | Pi 3 | Pi 4 | Pi 5 |
|------|------|------|------|
| Default | +0.2W | +0.3W | +0.3W |
| Ken Burns Plus | +0.8W | +1.0W | +0.6W |
| Soft Glow | +0.3W | +0.4W | +0.3W |
| Ambient Pulse | +0.2W | +0.3W | +0.3W |
| Dreamy Reveal | +0.6W | +0.8W | +0.5W |
| Stacked Reveal | N/A | +1.5W | +0.8W |

**Note:** Display (TV/monitor) uses 50-150W regardless - Pi contribution is minimal!

---

## Mode Details

### Default Mode - Technical

**Animation behavior:**
- **Portrait images:**
  - Display full screen
  - No zoom or pan
  - Fade in over 1 second
  - Hold for display time
  - Fade out over 1 second

- **Landscape pairs:**
  - Split screen (50/50 left/right)
  - Both images fade in together
  - Both hold for display time
  - Both fade out together

**Transition timing:**
```
Image 1: 0-30 seconds (if display time = 30s)
Fade out: 30-31 seconds
Fade in Image 2: 31-32 seconds
Image 2: 32-62 seconds
Cycle repeats
```

---

### Ken Burns Plus - Technical

**Animation behavior:**

**Zoom settings:**
- Start scale: 1.0x (normal size)
- End scale: 1.05x - 1.3x (slight zoom)
- Randomized per image (variety)

**Pan settings:**
- Start position: Random offset (top-left, bottom-right, etc.)
- End position: Center or opposite offset
- Creates sense of movement

**Timing:**
- Fade in: 1 second (opacity 0→1)
- Animation: Scales to display time (e.g., 30 seconds)
- Fade out: 1 second (opacity 1→0)

**Dual-image sync:**
- Two landscape images animate independently
- Different zoom amounts (visual interest)
- Different pan directions (depth perception)
- Synchronized transitions (start and end together)

---

**Performance optimization:**
- Uses CSS transforms (GPU-accelerated)
- `transform: scale() translate()` is hardware-accelerated
- Smooth on devices with decent GPU
- Gracefully degrades on low-power devices

---

### Soft Glow - Technical

**Animation behavior:**

**Luminosity changes:**
- Base brightness: 100%
- Transition brightness: 80-85%
- Fade speed: Slow (2-3 seconds)

**Transition sequence:**
```
Image 1 at 100% brightness
         ↓
Dim to 85% over 2 seconds
         ↓
Cross-fade to Image 2 (while at 85%)
         ↓
Brighten to 100% over 2 seconds
         ↓
Hold Image 2 at 100%
```

**Glow effect:**
- Subtle box-shadow during transitions
- Creates soft halo
- Enhances calming atmosphere

---

### Ambient Pulse - Technical

**Animation behavior:**

**Pulse cycle:**
- Duration: 4-6 seconds per cycle
- Brightness range: 85%-100%
- Continuous during display time

**Breathing pattern:**
```
Breathe in:  85% → 100% (2-3 seconds, ease-in-out)
Breathe out: 100% → 85% (2-3 seconds, ease-in-out)
Repeat continuously
```

**Transition:**
- Image changes during brightness cycle
- Fade transition at current brightness level
- New image continues pulsing

---

### Dreamy Reveal - Technical

**Animation behavior:**

**Fade-in sequence:**
- Start: Complete darkness (opacity 0)
- Glow appears: Soft halo around image area (1 second)
- Image fades in: Opacity 0→100% (2-3 seconds)
- Glow fades: Halo disappears (1 second)
- Hold: Full opacity (remaining display time)

**Glow characteristics:**
- Large blur radius (50-100px)
- Soft edge falloff
- Color: White or image-derived
- Creates ethereal quality

**Transition timing:**
```
Total reveal: ~4 seconds
Hold time: Display time - 4 seconds
Fade out: 1 second
Black gap: 0.5 seconds
Next reveal: ~4 seconds
```

---

### Stacked Reveal - Technical

**Animation behavior:**

**Layering:**
- Multiple images visible simultaneously (layered)
- Z-index manipulation for depth
- Complex opacity and transform combinations

**Transition sequence:**
```
Layer 1: Image A (bottom layer)
         ↓
Layer 2: Image B fades in on top (50% opacity)
         ↓
         Both visible (stacked effect, 1-2 seconds)
         ↓
Layer 1: Image A fades out
         ↓
Layer 2: Image B becomes main image (100% opacity)
         ↓
Cycle repeats with Image C
```

**Performance considerations:**
- Multiple DOM layers (memory intensive)
- Complex CSS animations (CPU intensive)
- Requires powerful device (Pi 5 recommended)

---

## Mode Switching

### Changing Modes

**Switch anytime:**
1. Edit playlist
2. Change display mode dropdown
3. Save
4. ✅ Displays update immediately

**No need to:**
- Recreate playlist
- Re-upload images
- Refresh displays
- Restart anything

**WebSocket updates displays instantly!**

---

### Testing Modes

**Try different modes easily:**

1. Create test playlist with 10-20 varied images (portrait + landscape mix)
2. Assign to display
3. Try each mode for 2-3 minutes:
   - Default (establish baseline)
   - Ken Burns Plus (compare movement)
   - Soft Glow (compare transitions)
   - Ambient Pulse (compare effects)
   - Dreamy Reveal (if Pi 4+)
   - Stacked Reveal (if Pi 5)
4. Choose favorite!

**Monitor CPU:**
```bash
# On Raspberry Pi
top
# Watch CPU % while trying different modes
```

---

## Advanced Customization

### Per-Mode Settings (Future)

**Planned features:**

**Ken Burns Plus:**
- Zoom amount range (1.05-1.5x)
- Pan speed (slow/medium/fast)
- Disable pairing (always full screen)

**Soft Glow:**
- Glow intensity (subtle/medium/strong)
- Pulse speed (slow/medium/fast)

**All Modes:**
- Transition duration (0.5s - 3s)
- Animation easing (linear, ease-in, ease-out)

**Currently:** Fixed settings optimized for general use

---

### Mode-Specific Display Time

**Recommendation by mode:**

| Mode | Min Time | Recommended | Max Time |
|------|----------|-------------|----------|
| Default | 10s | 20-30s | 60s |
| Ken Burns Plus | 15s | 30-40s | 60s |
| Soft Glow | 15s | 25-35s | 60s |
| Ambient Pulse | 20s | 30-45s | 90s |
| Dreamy Reveal | 20s | 30-40s | 60s |
| Stacked Reveal | 15s | 25-35s | 60s |

**Why?**
- **Ken Burns:** Needs time for zoom/pan to be noticeable
- **Ambient Pulse:** Needs time for breathing cycles
- **Dreamy Reveal:** Long reveal sequence (4s) needs total time >15s

**Too short:** Animations feel rushed  
**Too long:** Viewers get bored  
**Sweet spot:** 25-35 seconds for most modes  

---

## Troubleshooting

### Mode Looks Choppy

**Causes:**
1. Device too slow for mode
2. Resolution too high for device
3. CPU overloaded
4. GPU memory insufficient

**Solutions:**

**1. Switch to simpler mode:**
```
Stacked Reveal → Ken Burns Plus → Default
Test each step down until smooth
```

**2. Reduce resolution:**
```
4K → 1080p display resolution
Significant performance improvement
```

**3. Check CPU usage:**
```bash
top
# If CPU > 80%, reduce complexity
```

**4. Increase GPU memory (Pi):**
```bash
sudo nano /boot/firmware/config.txt
# Add: gpu_mem=256
sudo reboot
```

---

### Mode Not Changing

**Symptoms:**
- Changed mode in admin panel
- Display still shows old mode

**Solutions:**

**1. Check WebSocket:**
```
Admin Panel → Displays → Connection status
Should be green (connected)
```

**2. Refresh display:**
```
Admin Panel → Displays → "Refresh Browser" button
Or on display: Ctrl+Shift+R
```

**3. Check playlist assignment:**
```
Verify display is actually showing the edited playlist
Not a different playlist with different mode
```

---

### Pairing Not Working (Ken Burns+)

**Symptoms:**
- Consecutive landscapes not pairing
- Each landscape shows full screen instead of split

**Causes:**

**1. Not truly consecutive:**
```
❌ Bad (portrait between):
1. Landscape A
2. Portrait
3. Landscape B
→ Not paired (portrait breaks sequence)

✅ Good (consecutive):
1. Landscape A
2. Landscape B
→ Paired!
```

**2. Mixed orientations detected incorrectly:**
- Image metadata wrong (width/height swapped)
- EXIF orientation not applied

**3. Mode not Ken Burns+:**
- Default mode also pairs, but check it's set correctly

---

## Recommendations by Display

### Portrait Displays (9:16)

**Best modes:**
1. **Ken Burns Plus** - Works well, minimal pillarboxing
2. **Default** - Clean, simple
3. **Soft Glow** - Calming

**Avoid:**
- Stacked Reveal (complex on narrow displays)

**Image selection:**
- Use portrait-heavy playlists
- Or landscape-heavy with Ken Burns+ pairing
- Avoid mixing too much (visual consistency)

---

### Landscape Displays (16:9)

**Best modes:**
1. **Ken Burns Plus** - Showcases landscape pairing
2. **Dreamy Reveal** - Elegant for wide displays
3. **Default** - Always works

**Image selection:**
- Landscape-heavy playlists ideal
- Portrait images pillarboxed (black bars on sides)
- Ken Burns+ pairs landscapes beautifully

---

### 4K Displays

**Best modes:**
1. **Ken Burns Plus** (on Pi 5)
2. **Default** (on Pi 4)
3. **Soft Glow** (on Pi 4)

**Performance critical:**
- Pi 5: All modes smooth at 4K
- Pi 4: Use simpler modes (Default, Soft Glow)

**Consider:**
- Generate 4K variants (System → Displays)
- Use quality HDMI cable (HDMI 2.0+)

---

## Summary

Display modes transform your slideshow from basic to beautiful:

**🎨 Artistic Expression:**
- Choose mode that matches your aesthetic
- Different playlists can use different modes
- Change anytime without recreating

**⚡ Performance Balance:**
- Simple modes (Default, Soft Glow) → All devices
- Medium modes (Ken Burns+, Dreamy Reveal) → Pi 4+
- Complex modes (Stacked Reveal) → Pi 5 only

**🎯 Use Case Driven:**
- Professional: Ken Burns Plus
- Calming: Soft Glow
- Artistic: Dreamy Reveal
- Impressive: Stacked Reveal
- Universal: Default

**💡 Experiment:**
- Try all modes!
- See what you like
- Match mode to environment
- Consider viewer preferences

---

## Related Documentation

- **[User Guide](User-Guide)** - Changing display modes
- **[Features Overview](Features-Overview)** - Mode overview
- **[Hardware Requirements](Hardware-Requirements)** - Device capabilities
- **[Troubleshooting](Troubleshooting-and-FAQ)** - Performance issues

**Make it beautiful!** 🎨✨

