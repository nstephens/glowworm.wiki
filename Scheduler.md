# Scheduler Guide

Complete guide to automating playlist changes and display actions.

---

## Table of Contents

1. [Overview](#overview)
2. [Playlist Scheduling](#playlist-scheduling)
3. [Device Action Scheduling](#device-action-scheduling)
4. [Schedule Types](#schedule-types)
5. [Priority Management](#priority-management)
6. [Catch-Up Window](#catch-up-window)
7. [Best Practices](#best-practices)
8. [Troubleshooting](#troubleshooting)

---

## Overview

The Glowworm scheduler automates:
- **Playlist changes** - Which playlist plays when
- **Device actions** - Display power and input control

**Key features:**
- Recurring schedules (daily patterns)
- Specific date schedules (one-time or annual events)
- Priority-based conflict resolution
- Persistent execution with catch-up (handles downtime)
- Real-time execution via Celery background tasks

---

### How It Works

**Schedule Evaluation:**
```
Celery task runs every 60 seconds
  ↓
Checks all enabled schedules
  ↓
Finds schedules matching current time
  ↓
Resolves conflicts by priority (higher wins)
  ↓
Executes actions (change playlist, power on, etc.)
  ↓
Updates display devices via WebSocket
  ↓
Logs execution history
```

**Persistent execution:**
- Even if server was offline when schedule triggered
- Executes on restart if within catch-up window
- Prevents missed actions due to server downtime

---

## Playlist Scheduling

Automate which playlist displays show at different times.

### Creating a Playlist Schedule

**Access:** Admin Panel → Scheduler → Playlists

**Step-by-Step:**

1. **Click "Create Schedule"**

2. **Enter Schedule Details:**
   - **Name:** Descriptive name ("Workday Photos")
   - **Description:** Optional notes for yourself

3. **Choose Schedule Type:**
   - **Recurring:** Daily pattern (Mon-Fri, weekends, etc.)
   - **Specific Date:** One-time or annual event

4. **Configure Timing:**
   
   **For Recurring:**
   - Select days of week (Mon, Tue, Wed, Thu, Fri, Sat, Sun)
   - Set start time (24-hour format: 08:00)
   - Set end time (optional - defaults to 23:59)
   
   **For Specific Date:**
   - Select date from calendar
   - Set start time
   - Set end time (optional)
   - Toggle "Recurring annually" for yearly events

5. **Select Devices:**
   - Choose which displays this schedule applies to
   - Can select multiple devices
   - Or select "All Devices"

6. **Select Playlist:**
   - Choose which playlist to show during this time
   - Dropdown shows all available playlists

7. **Set Priority:**
   - Number: 1-10 (higher = more important)
   - Used to resolve conflicts when schedules overlap
   - Default: 1

8. **Click "Save"**
   - ✅ Schedule created and active immediately
   - Next evaluation: Within 60 seconds

---

### Schedule Examples

#### Example 1: Workweek Schedule

```
Name: "Office Work Hours"
Type: Recurring
Days: Mon, Tue, Wed, Thu, Fri
Start Time: 08:00
End Time: 18:00
Playlist: "Professional Collection"
Devices: "Office Lobby Display"
Priority: 1
Status: Enabled
```

**Result:**
- Monday-Friday, 8 AM to 6 PM: Shows "Professional Collection"
- Other times: Reverts to device's default playlist or other schedules

---

#### Example 2: Weekend Schedule

```
Name: "Weekend Relaxation"
Type: Recurring
Days: Sat, Sun
Start Time: 00:00
End Time: 23:59
Playlist: "Nature & Landscapes"
Devices: "Living Room Display"
Priority: 1
Status: Enabled
```

**Result:**
- Saturday-Sunday, all day: Shows "Nature & Landscapes"
- Weekdays: Other schedules or default playlist

---

#### Example 3: Holiday Schedule (High Priority)

```
Name: "Christmas Photos"
Type: Specific Date
Date: December 25
Recurring: Annually
Start Time: 00:00
End Time: 23:59
Playlist: "Christmas Memories"
Devices: All Devices
Priority: 10
Status: Enabled
```

**Result:**
- Every December 25, all day: Shows "Christmas Memories" on ALL displays
- Overrides regular schedules (priority 10 beats priority 1)
- Automatically repeats every year

---

#### Example 4: Time-of-Day Rotation

```
Schedule 1: "Morning Energy"
- Type: Recurring
- Days: Every day
- Time: 06:00 - 12:00
- Playlist: "Vibrant & Colorful"
- Priority: 1

Schedule 2: "Afternoon Calm"
- Type: Recurring
- Days: Every day
- Time: 12:00 - 18:00
- Playlist: "Peaceful Nature"
- Priority: 1

Schedule 3: "Evening Memories"
- Type: Recurring
- Days: Every day
- Time: 18:00 - 23:59
- Playlist: "Family Moments"
- Priority: 1
```

**Result:** Playlist changes 3 times per day automatically!

---

## Device Action Scheduling

Automate display power and HDMI input control.

> **Requires:** [Display Daemon](Display-Daemon-and-CEC-Control) installed on Raspberry Pi

### Creating a Device Action Schedule

**Access:** Admin Panel → Scheduler → Device Actions

**Step-by-Step:**

1. **Click "Create Action Schedule"**

2. **Choose Action Type:**
   - **Power On** - Turn display on via CEC
   - **Power Off** - Turn display off via CEC
   - **Switch Input** - Change HDMI input source

3. **Configure Schedule:**
   - Same as playlist scheduling (recurring or specific date)
   - Select days and time

4. **Select Devices:**
   - Which displays to control
   - Must have daemon installed
   - Admin panel shows daemon status

5. **Set Catch-Up Window:**
   - Default: 10 minutes
   - How long after scheduled time to still execute if server was down
   - Example: Schedule at 8:00 AM, server down, restarts at 8:05 AM
     - If catch-up = 10 min → Execute (within window)
     - If catch-up = 0 min → Skip (strict timing)

6. **Set Priority:**
   - If multiple actions at same time
   - Higher priority executes first

7. **Click "Save"**
   - ✅ Action scheduled!

---

### Action Schedule Examples

#### Example 1: Office Hours Power Control

```
Schedule: "Office Open"
- Action: Power On
- Type: Recurring
- Days: Mon-Fri
- Time: 07:45  (15 min before opening)
- Devices: "Office Display"
- Catch-up: 10 minutes
- Priority: 1

Schedule: "Office Close"
- Action: Power Off
- Type: Recurring
- Days: Mon-Fri
- Time: 18:30  (30 min after closing)
- Devices: "Office Display"
- Catch-up: 60 minutes  (Still power off if server was down)
- Priority: 1
```

**Result:**
- Displays power on automatically before work starts
- Displays power off after work ends
- Energy savings (no 24/7 operation)
- If server down at scheduled time but restarts within window: Still executes

---

#### Example 2: Input Switching Schedule

```
Schedule: "Morning Photos"
- Action: Switch to Input 1 (Raspberry Pi)
- Type: Recurring
- Days: Every day
- Time: 07:00
- Devices: "Living Room TV"
- Priority: 1

Schedule: "Evening TV"
- Action: Switch to Input 2 (Fire TV)
- Type: Recurring
- Days: Every day
- Time: 19:00
- Devices: "Living Room TV"
- Priority: 1
```

**Result:**
- 7 AM: TV switches to Pi (shows Glowworm slideshow)
- 7 PM: TV switches to Fire TV (streaming apps)
- Automatic daily rotation

---

#### Example 3: Weekend Power Off

```
Schedule: "Weekend Display Off"
- Action: Power Off
- Type: Recurring
- Days: Sat, Sun
- Time: 00:00
- Devices: "Office Display"
- Priority: 1
```

**Result:**
- Office display turns off at midnight Friday
- Stays off all weekend (energy savings)
- Turns back on Monday morning (via "Office Open" schedule)

---

## Schedule Types

### Recurring Schedules

**For daily patterns:**

**Configuration:**
- **Days of Week:** Select any combination
  - Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday
  - Common patterns: Mon-Fri, Sat-Sun, Every day
- **Start Time:** 24-hour format (08:00)
- **End Time:** Optional (defaults to 23:59)

**Execution:**
- Evaluates every minute
- Triggers when current time matches schedule
- Repeats every week

**Examples:**
```
Mon-Fri 9-5: Workday
Sat-Sun all day: Weekend
Every day 6-9 AM: Morning routine
```

---

### Specific Date Schedules

**For events and special occasions:**

**Configuration:**
- **Date:** Select from calendar (Dec 25, 2025)
- **Start Time:** 24-hour format
- **End Time:** Optional
- **Recurring Annually:** Toggle for yearly events

**Execution:**
- Triggers on specific date/time
- One-time execution (unless recurring annually)
- Higher priority typically (override regular schedules)

**Examples:**
```
Dec 25 (annual): Christmas photos
July 4 (annual): Independence Day
June 15, 2025 (one-time): Anniversary
```

---

## Priority Management

### How Priority Works

**When multiple schedules overlap:**

```
Current time: 2:00 PM on Friday

Active schedules:
1. "Workday Photos" (Mon-Fri 9-5) - Priority 1
2. "Special Event" (Nov 10 all day) - Priority 5

Winner: "Special Event" (priority 5 > 1)
Display shows: Special Event playlist
```

**Priority rules:**
- Higher number = higher priority
- 10 beats 1
- Equal priority → Most recently created wins
- Priority 0 = lowest (default fallback)

---

### Setting Priorities

**Recommended priorities:**

| Priority | Use Case | Example |
|----------|----------|---------|
| 1 | Regular schedules | Daily playlists |
| 2-4 | Weekly variations | Weekend vs weekday |
| 5-7 | Monthly themes | Seasonal changes |
| 8-9 | Special events | Birthdays, anniversaries |
| 10 | Emergency override | Critical announcements |

---

### Priority Examples

**Example: Holiday Override**

```
Regular schedule:
- Name: "Daily Photos"
- Days: Every day
- Priority: 1

Holiday schedule:
- Name: "Christmas"
- Date: Dec 25 (annual)
- Priority: 10

Result on Dec 25:
- Christmas schedule wins (10 > 1)
- Other days: Daily Photos wins
```

---

**Example: Weekend Override**

```
Schedule 1: "Weekday Work"
- Days: Mon-Fri
- Time: 00:00-23:59
- Priority: 1

Schedule 2: "Weekend Fun"
- Days: Sat-Sun
- Time: 00:00-23:59
- Priority: 2

Result:
- Weekdays: Schedule 1 (only one active)
- Weekends: Schedule 2 wins (2 > 1)
```

---

## Catch-Up Window

### Understanding Catch-Up

**Problem:**
```
Schedule: Power on display at 8:00 AM
Server goes offline at 7:30 AM (power outage)
Server comes back online at 8:10 AM
Should the display still power on?
```

**Solution: Catch-Up Window**
```
If catch-up window = 10 minutes:
  ↓
8:10 AM is 10 minutes after 8:00 AM scheduled time
  ↓
Within window → Execute action ✅
  ↓
Display powers on at 8:10 AM
```

**If catch-up window = 0 minutes:**
```
8:10 AM is past 8:00 AM scheduled time
  ↓
Strict timing, no catch-up
  ↓
Action skipped ❌
  ↓
Display stays off until next scheduled action
```

---

### Configuring Catch-Up

**Default:** 10 minutes (good balance)

**Per-schedule configuration:**
```
Create schedule → Set "Catch-up window"
- 0 minutes: Strict timing, no catch-up
- 10 minutes: Default, handles brief outages
- 60 minutes: Flexible, handles longer outages
- 1440 minutes (24 hours): Very flexible (not recommended)
```

---

### Catch-Up Use Cases

**Strict Timing (0 minutes):**
```
Use for: Events that must happen at exact time
Example: "Switch to news feed at 12:00 PM sharp"
Catch-up: 0 minutes
Reason: Showing 12 PM news at 12:30 PM is pointless
```

**Flexible Timing (60+ minutes):**
```
Use for: Non-time-critical actions
Example: "Power on display sometime in the morning"
Catch-up: 60 minutes
Reason: Powering on at 8:30 AM instead of 8:00 AM is fine
```

**Default (10 minutes):**
```
Use for: Most schedules
Example: "Power on at 8 AM for business hours"
Catch-up: 10 minutes
Reason: Handles brief server restarts, network blips
```

---

### Catch-Up Behavior

**Scenario 1: Server offline during scheduled time**
```
Schedule: Power on at 8:00 AM, catch-up = 10 min
Server offline at 8:00 AM
Server restarts at 8:05 AM
  ↓
8:05 AM - 8:00 AM = 5 minutes elapsed
5 minutes < 10 minute window
  ↓
Action executes at 8:05 AM ✅
Display powers on (5 minutes late, but acceptable)
```

---

**Scenario 2: Server offline too long**
```
Schedule: Power on at 8:00 AM, catch-up = 10 min
Server offline at 8:00 AM
Server restarts at 8:20 AM
  ↓
8:20 AM - 8:00 AM = 20 minutes elapsed
20 minutes > 10 minute window
  ↓
Action skipped ❌
Display stays off until next scheduled action
```

**Rationale:** Powering on at 8:20 AM when scheduled for 8:00 AM might not make sense (user already manually turned on, or it's too late for the purpose)

---

**Scenario 3: Overlapping catch-up**
```
Schedule 1: Power off at 6:00 PM, catch-up = 60 min
Schedule 2: Power on at 8:00 AM (next day), catch-up = 10 min
Server restarts at 7:00 PM (after both scheduled times)
  ↓
Check Schedule 1: 7:00 PM - 6:00 PM = 60 minutes
60 minutes ≤ 60 minute window
  ↓
Execute power off at 7:00 PM ✅
(Even though it's "late", still within window)

Check Schedule 2: Not yet (next day)
  ↓
Schedule 2 will evaluate at 8:00 AM tomorrow
```

---

## Priority Management

### Resolving Conflicts

**When schedules overlap:**

**Scenario:**
```
Friday, 2:00 PM

Schedule A: "Workday Photos"
- Days: Mon-Fri
- Time: 9:00-17:00
- Playlist: "Work Photos"
- Priority: 1

Schedule B: "Friday Favorites"
- Days: Fri
- Time: 14:00-16:00
- Playlist: "Best Of"
- Priority: 5

Active schedule: Schedule B (5 > 1)
Display shows: "Best Of" playlist
```

**At 4:00 PM:**
- Schedule B ends
- Schedule A still active (until 5 PM)
- Display switches to: "Work Photos"

---

### Setting Effective Priorities

**Strategy:**

**Base level (Priority 1):**
- Daily playlists
- Default schedules
- Lowest priority

**Override level (Priority 5-7):**
- Weekly variations (weekend vs weekday)
- Monthly themes
- Seasonal changes

**Event level (Priority 8-9):**
- Birthdays, anniversaries
- Special events
- Temporary overrides

**Emergency level (Priority 10):**
- Critical announcements
- Emergency information
- Highest priority (beats everything)

---

### Priority Best Practices

✅ **Use consistent ranges** (don't randomly pick priorities)  
✅ **Document your priority scheme** (so you remember)  
✅ **Leave room between levels** (1, 5, 10 not 1, 2, 3)  
✅ **Test overlaps** (verify higher priority wins)  
❌ **Don't overuse high priorities** (defeats the purpose)  
❌ **Don't use same priority for overlapping schedules** (unpredictable which wins)  

---

## Schedule Types

### Recurring Schedules

**Day Selection Patterns:**

**Weekdays:**
```
Days: Mon, Tue, Wed, Thu, Fri
Use for: Work-related, business hours
```

**Weekends:**
```
Days: Sat, Sun
Use for: Relaxation, family time
```

**Specific Days:**
```
Days: Mon, Wed, Fri
Use for: Alternating patterns (every other day)
```

**Every Day:**
```
Days: Mon, Tue, Wed, Thu, Fri, Sat, Sun
Use for: 24/7 schedules with time-based changes
```

---

**Time Ranges:**

**All Day:**
```
Start: 00:00
End: 23:59
Use for: Full-day playlists
```

**Business Hours:**
```
Start: 09:00
End: 17:00
Use for: Office displays
```

**Split Day:**
```
Schedule 1: 00:00-12:00 (Morning)
Schedule 2: 12:00-23:59 (Afternoon/Evening)
Use for: Time-based rotation
```

**Overnight:**
```
Start: 22:00
End: 06:00
Note: Crosses midnight! Handled automatically
Use for: Night mode, different content
```

---

### Specific Date Schedules

**One-Time Events:**
```
Date: June 15, 2025
Recurring: No
Use for: Specific events (wedding, graduation)
```

**Annual Events:**
```
Date: December 25
Recurring: Annually
Use for: Holidays, birthdays
```

**Date Range (via multiple schedules):**
```
Schedule 1: Dec 1 - Switch to "Holiday" playlist
Schedule 2: Dec 31 - Switch back to "Regular" playlist
```

---

## Best Practices

### Scheduling Strategy

**Start Simple:**
```
Week 1: Just two schedules (weekday vs weekend)
Week 2: Add time-of-day rotation if desired
Week 3: Add holiday schedules
Week 4: Fine-tune priorities
```

**Don't over-schedule:**
- Too many schedules = confusion
- Keep it simple initially
- Add complexity as needed

---

### Testing Schedules

**Create test schedule:**
```
Name: "Test Schedule"
Type: Recurring
Days: Today's day
Time: 5 minutes from now
Playlist: Different from current
Priority: 10  (Override everything)
Status: Enabled
```

**Wait 5 minutes:**
- Playlist should change
- Check admin panel for execution log
- Verify display updated

**Delete test schedule** after verification

---

### Avoiding Conflicts

**Use time boundaries carefully:**

**Good (no gaps):**
```
Schedule 1: 00:00-12:00
Schedule 2: 12:00-23:59
Result: Full coverage, no undefined periods
```

**Bad (gap):**
```
Schedule 1: 08:00-17:00
Schedule 2: 18:00-23:00
Gap: 17:00-18:00 and 23:00-08:00
Result: Display reverts to default playlist during gaps
```

**Solution:**
- Use all-day schedule as base (priority 1)
- Override with specific times (priority 2+)
- No gaps, always defined behavior

---

### Timezone Considerations

**Scheduler uses server timezone:**

**Check server timezone:**
```bash
# Inside backend container
docker compose exec backend date
# Output: Mon Nov 10 15:30:00 EST 2025

# Or
docker compose exec backend cat /etc/timezone
# Output: America/New_York
```

**Set server timezone:**

Edit `docker-compose.yml`:
```yaml
services:
  backend:
    environment:
      - TZ=America/New_York
  celery:
    environment:
      - TZ=America/New_York
```

**Restart:**
```bash
docker compose down
docker compose up -d
```

**Verify schedules use correct time:**
- If server is EST but you're PST: 3-hour offset
- Schedules trigger at server's time, not your local time
- Plan accordingly!

---

### Schedule Maintenance

**Regular reviews:**
- Monthly: Review active schedules
- Quarterly: Remove unused schedules
- Annually: Update holiday schedules

**Enable/Disable:**
- Toggle switch on schedule list
- Temporarily disable without deleting
- Useful for seasonal schedules

**Editing:**
- Click pencil icon to edit
- Changes take effect immediately
- Active schedules update in real-time

**Deleting:**
- Click trash icon to delete
- Confirm deletion
- Cannot be undone
- Consider disabling instead if might reuse

---

## Troubleshooting

### Schedule Not Triggering

**Checklist:**

- [ ] Schedule is **enabled** (toggle on)
- [ ] Current time is **within schedule time**
- [ ] Current day is **selected** in days of week
- [ ] Server timezone is **correct**
- [ ] Celery worker is **running** (`docker compose ps`)
- [ ] No higher-priority schedule **overriding**

**Check Celery logs:**
```bash
docker compose logs celery | grep -i schedule
# Should show: "Evaluating schedules..."
```

---

### Schedule Triggering at Wrong Time

**Cause:** Timezone mismatch

**Check:**
```bash
# Server timezone
docker compose exec backend date

# Your local timezone
date

# If different, schedules use server time!
```

**Fix:**
```yaml
# docker-compose.yml - Set correct timezone
services:
  backend:
    environment:
      - TZ=America/New_York  # Your timezone
  celery:
    environment:
      - TZ=America/New_York
```

---

### Catch-Up Not Working as Expected

**Scenario:**
```
Schedule: 8:00 AM, catch-up = 10 min
Server down at 8:00 AM
Server restarts at 8:05 AM
Action doesn't execute!
```

**Check:**

**1. Verify catch-up window set:**
```
Admin Panel → Scheduler → Edit schedule
Catch-up window: Should show 10 minutes
```

**2. Check execution log:**
```bash
docker compose logs celery | grep "catch-up"
# Should show catch-up evaluation
```

**3. Verify schedule type:**
```
Catch-up only applies to: Specific date schedules and device actions
Does NOT apply to: Playlist schedules (they evaluate continuously)
```

---

### Multiple Devices Not Updating

**Symptoms:**
- Schedule applies to "All Devices"
- Only some devices update
- Others stay on old playlist

**Causes:**

**1. WebSocket disconnected:**
```
Check: Admin Panel → Displays → Connection status
Green = connected, red = disconnected
Fix: Display devices will reconnect automatically (5 seconds)
```

**2. Devices offline:**
```
Devices must be online to receive updates
Check: Last seen timestamp
Fix: Ensure displays are powered on and connected
```

**3. Firewall blocking WebSocket:**
```
Check: WebSocket port (3003) accessible
Fix: Allow port in firewall
```

---

## Advanced Scheduling

### Complex Patterns

**Example: Quarterly Rotation**
```
Q1: Jan-Mar → "Winter Photos" (Priority 5)
Q2: Apr-Jun → "Spring Photos" (Priority 5)
Q3: Jul-Sep → "Summer Photos" (Priority 5)
Q4: Oct-Dec → "Fall Photos" (Priority 5)

Create 4 specific date schedules:
- Jan 1 (annual): Start Winter
- Apr 1 (annual): Start Spring
- Jul 1 (annual): Start Summer
- Oct 1 (annual): Start Fall
```

---

**Example: Multi-Stage Daily**
```
6:00-9:00 AM: Morning energetic photos
9:00-12:00 PM: Professional collection
12:00-2:00 PM: Lunch time favorites
2:00-6:00 PM: Afternoon calm
6:00-10:00 PM: Evening memories
10:00-6:00 AM: Night mode (dim photos)

6 schedules with priorities 1-6 for clarity
```

---

### Conditional Scheduling (Workaround)

**No built-in conditional logic, but you can simulate:**

**Example: "Only power on if it's sunny"**

Currently not supported directly, but future integration with:
- Weather APIs
- Home Assistant
- External automation systems

**Current workaround:**
- Create multiple schedules
- Enable/disable manually based on conditions
- Or use external system to call Glowworm API

---

### Combining Playlist + Device Actions

**Coordinated schedules:**

```
Schedule 1: "Office Open - Power On"
- Type: Device Action (Power On)
- Time: 07:55
- Priority: 1

Schedule 2: "Office Open - Work Playlist"
- Type: Playlist Change
- Time: 08:00
- Playlist: "Professional"
- Priority: 1

Schedule 3: "Office Close - Power Off"
- Type: Device Action (Power Off)
- Time: 18:00
- Priority: 1
```

**Result:**
- 7:55 AM: Display powers on (CEC)
- 8:00 AM: Switches to work playlist (WebSocket)
- 6:00 PM: Display powers off (CEC)
- Fully automated office display!

---

## Schedule Monitoring

### Viewing Schedule Status

**Admin Panel → Scheduler:**

**Each schedule shows:**
- Name and description
- Schedule type and timing
- Assigned devices
- Priority level
- Enabled/disabled status
- **Next scheduled execution** ← Helpful for verification!

**Example:**
```
Name: "Workday Photos"
Next execution: Tomorrow at 08:00 (in 15 hours)
Last execution: Today at 08:00 (successful)
```

---

### Execution History

**Check Celery logs:**
```bash
docker compose logs celery | grep "schedule evaluation"
```

**Example output:**
```
[2025-11-10 08:00:01] INFO - Schedule evaluation started
[2025-11-10 08:00:01] INFO - Found 1 active schedule: "Workday Photos"
[2025-11-10 08:00:01] INFO - Applying schedule to device: "Office Display"
[2025-11-10 08:00:01] INFO - WebSocket update sent to device
[2025-11-10 08:00:02] INFO - Schedule evaluation complete
```

---

### Real-Time Monitoring

**Watch schedule evaluation in real-time:**
```bash
docker compose logs -f celery | grep schedule
```

**Should show every minute:**
```
[08:00:00] INFO - Evaluating schedules...
[08:01:00] INFO - Evaluating schedules...
[08:02:00] INFO - Evaluating schedules...
```

**When schedule triggers:**
```
[08:00:00] INFO - Evaluating schedules...
[08:00:00] INFO - Active schedule found: "Workday Photos"
[08:00:00] INFO - Executing playlist change for device 12
[08:00:00] INFO - Schedule executed successfully
```

---

## API Integration

**For advanced automation:**

**Create schedule via API:**
```bash
curl -X POST http://localhost:8001/api/scheduler \
  -H "Content-Type: application/json" \
  -H "Cookie: session=YOUR_SESSION_COOKIE" \
  -d '{
    "name": "API Test Schedule",
    "schedule_type": "recurring",
    "days_of_week": [1,2,3,4,5],
    "start_time": "09:00",
    "playlist_id": 1,
    "device_ids": [12],
    "priority": 1,
    "enabled": true
  }'
```

**See:** [API Reference](API-Reference) for complete API documentation

---

## Tips & Tricks

### Seasonal Playlists

**Automate seasonal changes:**

```
Jan-Mar: Winter photos (snow, holidays)
Apr-Jun: Spring photos (flowers, renewal)
Jul-Sep: Summer photos (beach, vacation)
Oct-Dec: Fall photos (leaves, harvest)

Create 4 specific date schedules:
- Jan 1 (annual, priority 5): Winter
- Apr 1 (annual, priority 5): Spring
- Jul 1 (annual, priority 5): Summer
- Oct 1 (annual, priority 5): Fall
```

---

### Work/Home Balance

**Same display, different contexts:**

```
Mon-Fri 8-6: "Work Photos" (professional, team)
Mon-Fri 6-11: "Family Photos" (personal)
Weekends: "Adventures & Travel"

3 schedules with equal priority (no overlap)
```

---

### Energy Savings

**Reduce power consumption:**

```
Power on: 7:00 AM (before arrival)
Power off: 7:00 PM (after departure)
Weekends: Off all day

Annual savings:
- Display: 50W × 12 hours/day × 250 days = 150 kWh/year
- At $0.15/kWh: $22.50/year saved
- Multiplied by 10 displays: $225/year!
```

---

### Holiday Automation

**Annual holiday playlists:**

```
Holidays to schedule:
- Jan 1: New Year
- Feb 14: Valentine's Day
- Jul 4: Independence Day
- Oct 31: Halloween
- Nov 25: Thanksgiving (4th Thursday, requires manual update)
- Dec 25: Christmas
- Dec 31: New Year's Eve

Create specific date schedules:
- Recurring: Annually
- Priority: 10 (override everything)
- Playlist: Holiday-specific
```

---

## Summary

The Glowworm Scheduler provides:

**📅 Playlist Scheduling:**
- Automate playlist changes by day/time
- Recurring and specific date support
- Priority-based conflict resolution

**⚡ Device Action Scheduling:**
- Automate power on/off
- Automate input switching
- Persistent execution with catch-up

**🎯 Key Features:**
- Real-time execution (60-second evaluation)
- WebSocket instant updates
- Handles server downtime gracefully
- Simple and powerful

**💡 Use Cases:**
- Business hours automation
- Seasonal playlist rotation
- Energy savings (auto power-off)
- Event-based displays
- Multi-source input management

---

## Related Documentation

- **[User Guide](User-Guide)** - Basic scheduler usage
- **[Display Daemon](Display-Daemon-and-CEC-Control)** - Enable device actions
- **[Features Overview](Features-Overview)** - Scheduler overview
- **[Troubleshooting](Troubleshooting-and-FAQ)** - Scheduler issues

**Start automating!** ⏰🎉

