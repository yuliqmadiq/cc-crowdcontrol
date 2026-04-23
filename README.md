# CC Crowd Control
### Professional Venue Security & Nightclub Management System for FiveM

> A fully immersive, roleplay-focused crowd controller job covering every aspect of real-world nightclub security — from queue management and VIP access to CCTV monitoring, dynamic events, and emergency response.

---

## Overview

CC Crowd Control is a complete FiveM job resource designed to bring professional venue security roleplay to your server. Players take on the role of a Crowd Controller — managing guest entry, patrolling zones, enforcing venue rules, and responding to incidents. The system is built for **deep roleplay interaction** rather than combat, making it a unique alternative to standard police or security jobs.

The resource supports **ESX**, **QBCore**, and **Standalone** out of the box, is fully configurable through a single config file, and is built to be extended with future modules.

---

## Features

### Duty & Rank System
- Clock on/off at a configurable HQ blip
- Four ranks: **Junior Bouncer → Senior Crowd Controller → Head of Security → Venue Manager**
- Each rank unlocks specific permissions (frisk, blacklist, CCTV, door management)
- XP-based progression with automatic rank promotion
- Salary paid at configurable intervals; bonus pay for logged incidents

### Entrance & Queue Management
- Configurable entrance marker with visual prompt
- **Grant** or **deny** entry to individual players at the door
- Queue system with configurable max size and visual position feedback
- Admit or deny the next player in line from the control panel

### Zone Enforcement
- Define unlimited venue zones (main floor, VIP lounge, staff room, smoking area, etc.)
- Real-time occupancy tracking synced across all clients
- Automatic enforcement of **VIP-only** and **staff-only** zones
- Capacity alerts triggered when any zone exceeds its limit

### Frisk & Weapon Control
- Animated frisk with configurable duration and per-player cooldown
- Scans for configurable banned and confiscatable weapon lists
- Automatically removes weapons from the target
- Police notified on banned weapon find (configurable)
- Frisk cooldown prevents spam

### Metal Detector
- Zone-based metal detector at the entrance
- Server-side detection chance to prevent client spoofing
- Alerts all on-duty Crowd Controllers when triggered

### CCTV System
- Live camera terminal accessible to Head of Security and above
- Up to unlimited configurable cameras with individual positions and rotations
- Switch cameras with arrow keys; HUD overlay with camera label and REC indicator
- Camera terminal uses a dedicated in-world marker

### Blacklist System
- Temporary (configurable default) or permanent bans
- Blacklisted players are denied queue entry and ejected
- Optional database persistence via oxmysql
- Remove blacklists by identifier (Senior CC+ only)

### Dynamic Events
- Pre-configured event types: **Celebrity Night**, **Gang Party Night**, **Live DJ Set**
- Events adjust occupancy limits and pay bonus pay to on-duty staff
- Venue Manager activates/ends events via the control panel
- Auto-end timer built in

### Emergency Response
- Broadcast system for: 🔥 Fire Alarm, 🚑 Medical Emergency, 🥊 Mass Brawl, 🔫 Shots Fired, ⚠️ Overcrowding
- All on-duty CC and relevant police players receive radio alerts
- Screen flash effect for immediate visual feedback

### NUI Control Panel (F5)
- Five tabs: **Actions**, **Queue**, **Venues**, **Players**, **Events**
- Player list with proximity sort, quick-action buttons per player
- Live venue occupancy display
- Real-time XP progress bar
- Dark nightclub security aesthetic

### Other Actions
- **Escort** — walk a player to the exit with side-by-side positioning
- **Verbal Warning** — sends an on-screen alert to the target
- **Talkdown / De-escalation** — plays animation and warns nearby fighters
- **Break Up Fight** — affects all players within 5m
- **Call Police / Security Backup** — sends radio alert to relevant jobs with cooldown
- **Remove From Venue** — initiates escort with auto-eject after 15 seconds

---

## Requirements

| Dependency | Required | Purpose |
|---|---|---|
| ESX *or* QBCore | Recommended | Job/grade management, money, player data |
| Standalone | Optional | Basic mode, no framework needed |
| oxmysql | Optional | Persistent blacklist across restarts |
| ox_lib | Optional | Enhanced notifications and progress bars |

> The resource will load and run without oxmysql or ox_lib. Configure in `shared/config.lua`.

---

## Installation

### 1. Add the resource
Place the `cc_crowdcontrol` folder in your `resources/` directory (e.g. `resources/[jobs]/cc_crowdcontrol`).

### 2. Add to `server.cfg`
```
ensure cc_crowdcontrol
```

### 3. Add the job to your framework

**ESX – run in your database:**
```sql
INSERT INTO `jobs` (`name`, `label`) VALUES ('crowdcontrol', 'Crowd Controller');

INSERT INTO `job_grades` (`job_name`, `grade`, `name`, `label`, `salary`, `skin_male`, `skin_female`) VALUES
  ('crowdcontrol', 0, 'junior_bouncer',          'Junior Bouncer',          18, '{}', '{}'),
  ('crowdcontrol', 1, 'senior_crowd_controller',  'Senior Crowd Controller', 25, '{}', '{}'),
  ('crowdcontrol', 2, 'head_of_security',          'Head of Security',        35, '{}', '{}'),
  ('crowdcontrol', 3, 'venue_manager',             'Venue Manager',           50, '{}', '{}');
```

**QBCore – add to `qb-core/shared/jobs.lua`:**
```lua
['crowdcontrol'] = {
    label       = 'Crowd Controller',
    defaultDuty = false,
    offDutyPay  = false,
    grades = {
        ['0'] = { name = 'Junior Bouncer',          payment = 18 },
        ['1'] = { name = 'Senior Crowd Controller', payment = 25 },
        ['2'] = { name = 'Head of Security',        payment = 35 },
        ['3'] = { name = 'Venue Manager',           payment = 50 },
    },
},
```

### 4. Configure the resource
Open `shared/config.lua`. The most important settings to configure first:

```lua
Config.Framework    = 'esx'          -- 'esx' | 'qbcore' | 'standalone'
Config.JobName      = 'crowdcontrol' -- must match job name above

-- Update all coords to match your venue location:
Config.DutyBlip.coords  = vector3(...)
Config.EntranceDoor.coords = vector3(...)
Config.Venues[...]      = { ... }
Config.CCTV.cameras[...] = { ... }
```

### 5. Optional: database persistence
If you want blacklists to survive server restarts:

1. Run `cc_crowdcontrol.sql` against your database
2. Set `Config.Blacklist.persistOnline = true`
3. Uncomment `'@oxmysql/lib/MySQL.lua'` in `fxmanifest.lua`

### 6. Optional: ox_lib notifications
1. Ensure `ox_lib` is installed and started before this resource
2. Uncomment `'@ox_lib/init.lua'` in `fxmanifest.lua`
3. Set `Config.NotifyStyle = 'ox'`

---

## Controls (On-Duty Only)

| Key | Action |
|---|---|
| **E** | Clock on/off at HQ · Entrance menu · Access CCTV terminal |
| **F** | Grant entry to nearest player at entrance |
| **G** | Deny entry to nearest player at entrance |
| **X** | Stop current escort · Exit CCTV mode |
| **F5** | Open / close the CC control panel |
| **← / →** | Switch CCTV camera (while in CCTV mode) |

---

## Rank Permissions

| Grade | Title | Frisk | Blacklist | CCTV | Manage Door & Events |
|---|---|:---:|:---:|:---:|:---:|
| 0 | Junior Bouncer | ✅ | ❌ | ❌ | ❌ |
| 1 | Senior Crowd Controller | ✅ | ✅ | ❌ | ❌ |
| 2 | Head of Security | ✅ | ✅ | ✅ | ✅ |
| 3 | Venue Manager | ✅ | ✅ | ✅ | ✅ |

XP is earned automatically from incidents. Rank promotions are applied immediately via the framework job system.

---

## Exports

**Server-side:**
```lua
exports['cc_crowdcontrol']:IsPlayerOnDuty(source)   -- boolean
exports['cc_crowdcontrol']:GetOnDutyList()           -- table of on-duty CCs
exports['cc_crowdcontrol']:IsBlacklisted(identifier) -- boolean
```

**Client-side:**
```lua
exports['cc_crowdcontrol']:IsOnDuty()    -- boolean
exports['cc_crowdcontrol']:GetGrade()    -- number (0–3)
exports['cc_crowdcontrol']:GetRankPerms() -- permission table
```

---

## File Structure

```
cc_crowdcontrol/
├── fxmanifest.lua
├── cc_crowdcontrol.sql         (optional database schema)
├── shared/
│   ├── config.lua              ← all configuration lives here
│   └── utils.lua
├── client/
│   ├── main.lua                framework bridge, duty toggle
│   ├── duties.lua              zone monitoring, HUD, entrance marker
│   ├── actions.lua             escort, warn, fight response, backup
│   ├── frisk.lua               frisk animation, metal detector trigger
│   ├── queue.lua               queue join/leave, CC admit/deny
│   ├── cctv.lua                CCTV camera terminal
│   ├── nui.lua                 NUI ↔ Lua bridge
│   ├── ranks.lua               rank-up / salary notifications
│   ├── events.lua              dynamic event & emergency handlers
│   └── teleport.lua            eject teleport handler
├── server/
│   ├── main.lua                core state: duty, occupancy, pay
│   ├── duties.lua              exports, admin console commands
│   ├── frisk.lua               frisk validation & weapon logging
│   ├── queue.lua               queue processing & broadcast
│   ├── blacklist.lua           blacklist create/remove/check
│   ├── ranks.lua               XP tracking & rank promotion
│   ├── events.lua              dynamic events & emergencies
│   └── callbacks.lua           ESX/QBCore/standalone callbacks
├── modules/
│   ├── frisk/
│   │   ├── cl_frisk.lua        target-side weapon scan & confiscation
│   │   └── cl_metaldetector.lua  metal detector scan response
│   └── blacklist/
│       └── cl_blacklist.lua    client blacklist event handlers
└── html/
    ├── index.html
    ├── css/style.css
    └── js/
        ├── app.js
        └── nui.js
```

---

## Admin Console Commands

```
cc_list       – List all on-duty Crowd Controllers (console only)
cc_forceoff <id>  – Force a player off duty (console only)
```

---

## Roadmap

The following features are planned for future updates:

- **Automatic dress code enforcement** – component/drawable ID blocking at entry
- **Persistent XP** – save rank progression to database across sessions (table already in SQL schema)
- **CCTV motion detection** – alert CCs when a fight is detected in camera view
- **ox_target / qb-target support** – replace 3D text labels with target prompts
- **Scheduled events** – set event start times from the server config
- **Discord webhook logging** – post incident reports to a Discord channel

---

## Support & Updates

Purchased through the CFX Marketplace. For support, use the resource discussion thread or the contact method provided on the listing page.

---

## License

Single-server licence. This resource may not be redistributed, resold, leaked, or shared in any form. All rights reserved.
