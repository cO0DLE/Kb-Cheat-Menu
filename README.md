# KB Cheat Menu — GTA V Mod

A feature-rich cheat menu for GTA V Single Player, written in C# using ScriptHookVDotNet3.

⚠️ **Single Player only. Never use in GTA Online.**

---

## What's New in v6.0 Mini — Bodyguards & Smart Convoy Update

- 🛡️ **Bodyguards Section (up to 20 guards)** — brand new section: spawn a custom squad of up to 20 bodyguards across 12 models (SWAT, Marines, Black Ops, FBI, Security, Police, Gangs, Rottweiler, Chop, Alien) with 8 weapon choices
- 🚙 **Escort Convoy (1–10 vehicles)** — spawn a multi-vehicle escort convoy (Black SUV, Insurgent, FBI SUV, Barrage, Dubsta 6x6, Tailgater, Gang Burrito) that follows behind your car using road navigation, matches your braking speed, and ignores police sirens
- ⚔️ **Combat Vanguard & Anti-Air** — in gunfights, guards push ahead of you (`+5 m` shield formation) to clear enemies and automatically shoot down hostile or police helicopters within `150 m`
- 🚘 **Auto-Boarding & Traffic Hijacking** — when you enter a vehicle, nearby guards automatically fill your free passenger seats first, while remaining guards hijack nearby traffic vehicles (pulling civilian drivers out) to form a new escort with green radar blips
- 🚑 **Dead Driver Replacement & Convoy Repair** — if an escort driver is killed behind the wheel, another guard pulls the body out and takes over driving; repair and wash all escort vehicles anytime with one button
- 🗺️ **Smart Radar Blips** — orange blips for guards on foot, green blips for escort vehicles, and red markers where guards fall in battle (auto-cleared once you move `150 m` away)

---

## Features

### 👤 Player Options
- **God Mode**, **Super Speed**
- **NoClip** — fly through walls (`W/S/A/D` + `Q/E`)
- **Never Wanted**, **Set Wanted Level (0–5)**
- **Heal Player** — full HP + armor
- **Fly Mode** — fly freely as a character (`W/S/A/D` + `Space/Ctrl`)

### 🛡️ Bodyguards & Convoy (up to 20 guards)
- **Guard Models (12):** `SWAT`, `Marine`, `Black Ops`, `FBI Agent`, `Security`, `Cop`, `Families`, `Ballas`, `Lost MC`, `Rottweiler`, `Chop`, `Alien`
- **Weapons (8):** `Carbine`, `Minigun`, `RPG`, `Shotgun`, `Micro SMG`, `Heavy Pistol`, `Bat`, `Unarmed` (animals spawn unarmed)
- **Squad Limits & Formations:** adjustable guard limit (`1–20`), invincible toggle (`ON`/`OFF`), and 3 group formations (`Loose`, `Circle`, `Line`)
- **My Car Seating:** choose how many guards (`1–7`) to seat into your own vehicle (`Seat In My Vehicle`), plus automatic passenger seat filling when you enter any car
- **Escort Convoy (1–10 vehicles):** spawn 1 to 10 black escort vehicles (`Black SUV`, `Insurgent`, `FBI SUV`, `Barrage`, `Dubsta 6x6`, `Tailgater`, `Gang Burrito`) in a spaced column behind you
- **Smart Combat AI:**
  - **Assault Vanguard:** guards advance `5 m` ahead of you as a protective shield during foot gunfights and stay with you on foot until you enter a vehicle
  - **Anti-Air Defense:** guards with heavy weapons or rifles automatically target and shoot down police/hostile helicopters within `150 m`
  - **Retreat & Pursuit:** getting into your car and driving away immediately recalls guards into their vehicles to chase after you without panicking from police sirens
- **Traffic Hijacking:** if you have no escort vehicles (or yours are destroyed) and your car is full, free guards sprint to nearby cars (`95 m` radius), pull out the driver, and commandeer the vehicle into your convoy
- **Driver Takeover & Repair:** if an escort driver dies behind the wheel, another guard pulls the body out and takes the wheel; use **Repair Escort Cars** to instantly fix, wash, and flip all convoy vehicles
- **Radar Blips:** orange blips for guards on foot, green blips for active escort vehicles, and temporary red markers at casualty locations (disappear after `150 m`)
- **Teleport & Cleanup:** teleport all guards to your position or delete the entire squad and convoy at once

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

### v6.0 Mini — Bodyguards & Smart Convoy Update
- Added **Bodyguards** section: spawn up to 20 guards (12 models, 8 weapons), invincibility toggle, 3 formations, teleport, and cleanup
- Added **Escort Convoy** system (`1–10` vehicles across 7 models) with road-following AI, braking speed sync, dead-driver replacement, and one-click convoy repair
- Added **Combat Vanguard & Anti-Air**: guards push `5 m` ahead during gunfights and shoot down hostile/police helicopters within `150 m`
- Added automatic passenger seat filling in your car and **traffic hijacking** when extra guards need transport
- Added radar blips: orange for guards on foot, green for escort vehicles, and auto-expiring red casualty markers (`150 m` range)

### v5.0 — Teleport, Skins & Performance Update
- Added **Teleport** section with Waypoint teleport (multi-height ground scan), Previous Position return, and 8 location categories
- Added **Skins** section with 8 categories (Story, Online, Police, Military, EMS, Animals, Special, Civilians), state/weapon preservation, and vehicle safety checks
- Optimized script performance: dynamic tick interval (`25 ms` idle), cached focus checks, early-exit for inactive modules, background thumbnail scanning, and sprite memory cleanup

### v4.0 — Time & Weapons Update
- Added **Time Settings** section: hour, minutes, freeze time, 6 time speeds, real-time sync, 13 weather types, and quick presets (`06:00` / `12:00` / `18:00` / `00:00`)
- Added **Weapons** section: give all weapons, give selected weapon, parachute, refill ammo, remove all weapons
