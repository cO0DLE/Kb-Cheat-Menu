# KB Cheat Menu — GTA V Mod

A feature-rich cheat menu for GTA V Single Player, written in C# using ScriptHookVDotNet3.

⚠️ **Single Player only. Never use in GTA Online.**

---

## What's New in v5.0 — Teleport, Skins & Performance Update

- 📍 **Teleport Section** — brand new section: teleport to your map waypoint with automatic ground detection, return to your previous position, or pick from 8 categories of locations across Los Santos and Blaine County
- 🎭 **Skins Section** — brand new section: change your player model across 8 categories (Story characters, GTA Online, Police & FIB, Military, EMS & Fire, Animals, Special & Monsters, Civilians & Gangs) while keeping your weapons, health, and vehicle seat
- ⚡ **Performance Optimization** — dynamic tick interval (`25 ms` in idle, `0 ms` only when active), cached window focus checks, fast early-exit for disabled modules, background thumbnail indexing, and automatic sprite texture cleanup to reduce CPU/GPU usage

---

## Features

### 👤 Player Options
- **God Mode**, **Super Speed**
- **NoClip** — fly through walls (`W/S/A/D` + `Q/E`)
- **Never Wanted**, **Set Wanted Level (0–5)**
- **Heal Player** — full HP + armor
- **Fly Mode** — fly freely as a character (`W/S/A/D` + `Space/Ctrl`)

### 🎭 Skins (100+ models)
- **Default Skin (Reset)** — restores Michael, Franklin, or Trevor
- **8 Categories:** Story, GTA Online / Characters, Police & FIB, Military, EMS & Fire, Animals, Special & Monsters, Civilians & Gangs
- **State Preservation** — keeps your weapons, ammo, health percentage, armor, invincibility, and vehicle seat when switching human models
- **Safety Checks** — blocks animal models inside vehicles to prevent game freezes and resets animations cleanly

### 🔫 Weapons
- **Give All Weapons** — every weapon from the game, 9999 ammo each, plus a parachute
- **Selected Weapon** — browse the full alphabetical weapon list with `←`/`→` and give it with `Enter`
- **Parachute** — gives a parachute and a reserve parachute
- **Refill Ammo** — tops up ammo for all weapons you currently own
- **Infinite Ammo** — never run out of bullets (applies to newly received weapons too)
- **No Reload** — shoot without reloading
- **Bullet Type** — `Normal` / `Bombs (explosive)` / `Fire` / `Bombs + Fire`
- **Remove All Weapons** — clears your inventory

### 📍 Teleport
- **To Waypoint** — step-by-step ground height scan from top to bottom so you never fall under the map
- **Back (Previous Position)** — switch back and forth between your last location and current spot
- **8 Location Categories (100+ spots):** Landmarks, Story & Houses, Police & Medical, Buildings & Business, Apartments, Airports & Military, Mountains & Nature, Districts
- **Vehicle Support** — teleports you together with your current vehicle and places it on the ground

### 🚗 Car Spawner (150+ vehicles)
- **Vehicle Preview Panel** — shows vehicle image and info on the left side while browsing
- **Categories:** Supercars, Sports, Classic, Muscle, Offroad, SUVs, ATVs, Motorcycles (Sport, Choppers, Dirt), Mopeds, Bicycles, Military, Helicopters, Jets, Boats, Submarines
- Smooth scroll + fast-scroll (hold `↑`/`↓`)

### 🏠 Garage
- **5 save slots** — persistent between game sessions (`KBCheatMenu_Saves.ini`)
- **Full tuning & color restoration** — saves and restores exact vehicle colors (standard + custom RGB), mods, neon, xenon, wheels, and plates
- Press `→` to save, `Enter` to spawn, `←` to clear

### 🔧 Car Customs
- **Max Upgrade** — instantly max all mods
- **23 color presets**, **Random color**, **Metallic paint**
- **Custom plate**, **Repair**, **Clean vehicle**

### 🚙 Vehicle Settings
- **Invincible**, **Invisible**, **Rainbow Colors**
- **Infinite Nitro**, **Seatbelt**, **Freeze**, **Explode**

### 🛸 Ramp Spawner
- **20+ ramps & obstacles** placed at exact ground level, frozen in place

### 🕐 Time Settings
- **Hour / Minutes** — change the time with `←`/`→` (hours ±1, minutes ±5)
- **Freeze Time** — stop the in-game clock
- **Time Speed** — 6 modes: `Real time`, `Slow`, `Normal`, `Fast x2`, `Fast x4`, `Very fast`
- **Sync Real Time** — the game clock follows your real PC time
- **Weather** — `Auto`, `Extra Sunny`, `Clear`, `Clouds`, `Overcast`, `Rain`, `Thunder`, `Foggy`, `Smog`, `Light Snow`, `Snow`, `Blizzard`, `Xmas`
- **Quick time presets** — Morning (`06:00`), Noon (`12:00`), Evening (`18:00`), Midnight (`00:00`)

### ⚙️ Settings
- **3 color themes:** `Green/Orange` · `Blue/Yellow` · `Purple/Green`
- **Language:** `EN` / `UA`
- Auto-saved to `KBCheatMenu_Config.ini` — persists between game sessions

---

## Requirements

| Software | Download |
| :--- | :--- |
| **ScriptHookV** | http://www.dev-c.com/gtav/scripthookv/ |
| **ScriptHookVDotNet3 nightly** | https://github.com/scripthookvdotnet/scripthookvdotnet-nightly/releases |

> Use the **nightly build** (`v3.7.0-nightly` or newer) — stable v3.5.1/v3.6.0 are outdated on newer GTA V versions.

---

## Installation

1. Install **ScriptHookV** → copy `ScriptHookV.dll` + `dinput8.dll` to your GTA V root folder
2. Install **SHVDN3 nightly** → copy `.asi` files to your GTA V root folder and `.dll` files to `scripts\`
3. Download `KBCheatMenu.dll` and the `KBCheatMenu_Thumbs` folder from **Releases** → copy both to `scripts\`
4. Launch GTA V → press **F7**

---

## Controls

| Key | Action |
| :--- | :--- |
| **F7** | Open / Close |
| **↑ ↓** / **Num 8 / 2** | Navigate (hold = fast scroll) |
| **Enter** / **Num 5** | Confirm / Spawn / Teleport / Change Skin |
| **Backspace** / **Num 0** | Back / Close |
| **← →** / **Num 4 / 6** | Change value / Category / Save or Clear garage slot |

---

## Changelog

### v5.0 — Teleport, Skins & Performance Update
- Added **Teleport** section with Waypoint teleport (multi-height ground scan), Previous Position return, and 8 location categories
- Added **Skins** section with 8 categories (Story, Online, Police, Military, EMS, Animals, Special, Civilians), state/weapon preservation, and vehicle safety checks
- Optimized script performance: dynamic tick interval (`25 ms` idle), cached focus checks, early-exit for inactive modules, background thumbnail scanning, and sprite memory cleanup

### v4.0 — Time & Weapons Update
- Added **Time Settings** section: hour, minutes, freeze time, 6 time speeds, real-time sync, 13 weather types, and quick presets (`06:00` / `12:00` / `18:00` / `00:00`)
- Added **Weapons** section: give all weapons, give selected weapon, parachute, refill ammo, remove all weapons
- Added special bullet types: explosive, fire, and explosive + fire
- Added Infinite Ammo and No Reload toggles that also work for newly given weapons
- Custom time-speed system (works without relying on the native game-minute setting)

### v3.0 — Big Upgrade
- Vehicle preview panel in Car Spawner
- Settings persistence (`KBCheatMenu_Config.ini` for theme + language)
- Fixed and expanded Garage saving (`KBCheatMenu_Saves.ini` with full colors, RGB, neon, xenon, wheels, and all mods)

### v2.0
- Garage with 5 save slots
- Menu position memory
- Fast scroll

### v1.0
- Initial release

---

⚠️ **Single Player only. Do not use in GTA Online.**
