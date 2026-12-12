# KB Cheat Menu — GTA V Mod (v8.0)

A feature-rich, lightweight cheat menu for **GTA V Single Player**, written in C# using **ScriptHookVDotNet3**.

> ⚠️ **Single Player only.** Never use in GTA Online.

---

## What's New in v8.0 — World Control Update

* **🌍 New World Section (`Світ / World`)** — complete real-time control over weather, city population, gravity, slow motion, and area cleanup directly from the menu.
* **🌤️ Instant Weather Switcher** — cycle through 8 weather presets (*Extra Sunny, Clear, Clouds, Rain, Thunder, Snow, Halloween, Foggy*) with instant application and automatic weather persistence cleanup (`CLEAR_WEATHER_TYPE_PERSIST`) on script unload.
* **🚗 Precision Traffic & Ped Density** — adjust vehicle and pedestrian/scenario spawn multipliers from `0%` to `100%` in exact `20%` steps without floating-point drift.
* **🔥 World Chaos & Physics Modifiers** — toggle **Riot Mode**, city-wide **Blackout** (all artificial lights off), **Moon Gravity**, and multi-stage **Slow Motion** (`OFF`, `75%`, `50%`, `25%`) with automatic time-scale reset if the player dies.
* **🧹 Smart Clear Area (`100 m` Radius)** — one-click removal of nearby vehicles and NPCs while automatically protecting your current vehicle, attached trailers, mission/persistent entities, and active bodyguards.
* **⚡ Zero-Overhead Tick Optimization** — `NeedsEveryFrame` ensures per-frame natives only run when density, gravity, or slow-motion modifiers are actively altered, keeping idle performance at zero cost.

---

## Features

### 🌍 World (New in v8.0)
* **Weather:** Instant switching between 8 presets (`Extra Sunny` → `Foggy`) using `←/→` or `Enter`.
* **Traffic Density (`0% – 100%`):** Scales both regular and random vehicle density multipliers in `20%` increments.
* **Ped Density (`0% – 100%`):** Scales ambient pedestrians as well as indoor and outdoor scenario NPCs in `20%` increments.
* **Riot Mode (`ON/OFF`):** Turns Los Santos into an all-out street riot and preserves the state across mission/game resets.
* **Blackout (`ON/OFF`):** Cuts all artificial city and street lighting across the map.
* **Moon Gravity (`ON/OFF`):** Lowers world gravity to lunar levels for high jumps and floaty vehicle physics.
* **Slow Motion (`OFF / 75% / 50% / 25%`):** Slows down game time for cinematic action; automatically resets to `100%` upon player death so the wasted screen doesn't drag.
* **Clear Area (`[Enter]`):** Deletes nearby non-persistent vehicles and NPCs within a `100 m` radius and displays a ticker summary of cleared entities, safely skipping your vehicle, trailer, mission NPCs, and squad members.

### 🎥 FreeCam (in Teleport Section)
* **Quick Toggle:** Press **`F6`** anywhere in-game or select **FreeCam (`ON/OFF`)** inside the **Teleport** menu.
* **Smooth Flight Physics:** FPS-independent acceleration and deceleration with mouse or gamepad right-stick look.
* **Live World Streaming:** Dynamically updates map focus (`SET_FOCUS_POS_AND_VEL`) so high-res textures, buildings, and traffic load properly wherever the camera flies.
* **Teleport to Camera:** Press **`Enter`** or **`F`** while flying to teleport your character or vehicle directly onto the ground at the camera's location (supports **Back (Previous Position)**).

### 📍 Teleport
* **FreeCam (`F6`)** — free-roaming camera with one-key teleportation to camera coordinates.
* **To Waypoint** — step-by-step ground height scan from top to bottom so you never fall under the map.
* **Back (Previous Position)** — switch back and forth between your last location and current spot.
* **8 Location Categories (100+ spots):** Landmarks, Story & Houses, Police & Medical, Buildings & Business, Apartments, Airports & Military, Mountains & Nature, Districts.
* **Vehicle Support** — teleports you together with your current vehicle and places it on the ground.

### 🛡️ Bodyguards & Convoy (up to 20 guards)
* **Guard Models (12):** SWAT, Marine, Black Ops, FBI Agent, Security, Cop, Families, Ballas, Lost MC, Rottweiler, Chop, Alien.
* **Weapons (8):** Carbine, Minigun, RPG, Shotgun, Micro SMG, Heavy Pistol, Bat, Unarmed (animals spawn unarmed).
* **Squad Limits & Formations:** Adjustable guard limit (`1–20`), invincible toggle (`ON/OFF`), and 3 group formations (`Loose`, `Circle`, `Line`).
* **My Car Seating:** Choose how many guards (`1–7`) to seat into your own vehicle (`Seat In My Vehicle`), plus automatic passenger seat filling when you enter any car.
* **Escort Convoy (`1–10` vehicles):** Spawn 1 to 10 black escort vehicles (*Black SUV, Insurgent, FBI SUV, Barrage, Dubsta 6x6, Tailgater, Gang Burrito*) in a spaced column behind you.
* **Smart Combat & Driving AI:**
  * **Assault Vanguard:** Guards advance 5 m ahead of you as a protective shield during foot gunfights and stay with you on foot until you enter a vehicle.
  * **Anti-Air Defense:** Guards with heavy weapons or rifles automatically target and shoot down police/hostile helicopters within 150 m.
  * **Retreat & Pursuit:** Getting into your car and driving away immediately recalls guards into their vehicles to chase after you without panicking from police sirens, cutting corners off-road, matching braking speed, and reversing if stuck.
  * **Traffic Hijacking:** If you have no escort vehicles (or yours are destroyed) and your car is full, free guards sprint to nearby cars (95 m radius), pull out the driver, and commandeer the vehicle into your convoy.
  * **Driver Takeover & Repair:** If an escort driver dies behind the wheel, another guard pulls the body out and takes the wheel; use **Repair Escort Cars** to instantly fix, wash, and flip all convoy vehicles.
* **Radar Blips:** Orange blips for guards on foot, green blips for active escort vehicles, and temporary red markers at casualty locations (auto-expire after 45 s).
* **Teleport & Cleanup:** Teleport all guards to your position or delete the entire squad and convoy at once.

### 👤 Player Options
* **God Mode**, **Super Speed**
* **NoClip** — fly through walls (`W/S/A/D` + `Q/E`)
* **Never Wanted**, **Set Wanted Level (`0–5`)**
* **Heal Player** — full HP + armor
* **Fly Mode** — fly freely as a character (`W/S/A/D` + `Space/Ctrl`)

### 🎭 Skins (100+ models)
* **Default Skin (Reset)** — restores Michael, Franklin, or Trevor.
* **8 Categories:** Story, GTA Online / Characters, Police & FIB, Military, EMS & Fire, Animals, Special & Monsters, Civilians & Gangs.
* **State Preservation** — keeps your weapons, ammo, health percentage, armor, invincibility, and vehicle seat when switching human models.
* **Safety Checks** — blocks animal models inside vehicles to prevent game freezes and resets animations cleanly.

### 🔫 Weapons
* **Give All Weapons** — every weapon from the game, 9999 ammo each, plus a parachute.
* **Selected Weapon** — browse the full alphabetical weapon list with `←/→` and give it with `Enter`.
* **Parachute** — gives a parachute and a reserve parachute.
* **Refill Ammo** — tops up ammo for all weapons you currently own.
* **Infinite Ammo** — never run out of bullets (applies to newly received weapons too).
* **No Reload** — shoot without reloading.
* **Bullet Type** — `Normal` / `Bombs (explosive)` / `Fire` / `Bombs + Fire`.
* **Remove All Weapons** — clears your inventory.

### 🚗 Car Spawner (150+ vehicles)
* **Vehicle Preview Panel** — shows vehicle image and info on the left side while browsing.
* **Categories:** Supercars, Sports, Classic, Muscle, Offroad, SUVs, ATVs, Motorcycles (Sport, Choppers, Dirt), Mopeds, Bicycles, Military, Helicopters, Jets, Boats, Submarines.
* Smooth scroll + fast-scroll (hold `↑/↓`).

### 🏠 Garage
* **5 save slots** — persistent between game sessions (`KBCheatMenu_Saves.ini`).
* **Full tuning & color restoration** — saves and restores exact vehicle colors (standard + custom RGB), mods, neon, xenon, wheels, and plates.
* Press `→` to save, `Enter` to spawn, `←` to clear.

### 🔧 Car Customs
* **Max Upgrade** — instantly max all mods.
* 23 color presets, Random color, Metallic paint.
* Custom plate, Repair, Clean vehicle.

### 🚙 Vehicle Settings
* Invincible, Invisible, Rainbow Colors.
* Infinite Nitro, Seatbelt, Freeze, Explode.

### 🛸 Ramp Spawner
* 20+ ramps & obstacles placed at exact ground level, frozen in place.

### 🕐 Time Settings
* **Hour / Minutes** — change the time with `←/→` (hours `±1`, minutes `±5`).
* **Freeze Time** — stop the in-game clock.
* **Time Speed** — 6 modes: `Real time`, `Slow`, `Normal`, `Fast x2`, `Fast x4`, `Very fast`.
* **Sync Real Time** — the game clock follows your real PC time.
* **Weather** — Auto, Extra Sunny, Clear, Clouds, Overcast, Rain, Thunder, Foggy, Smog, Light Snow, Snow, Blizzard, Xmas.
* **Quick time presets** — Morning (`06:00`), Noon (`12:00`), Evening (`18:00`), Midnight (`00:00`).

### ⚙️ Settings
* **3 color themes:** `Green/Orange` · `Blue/Yellow` · `Purple/Green`
* **Language:** `EN` / `UA`
* Auto-saved to `KBCheatMenu_Config.ini` — persists between game sessions.

---

## Requirements

| Software | Download |
| :--- | :--- |
| **ScriptHookV** | [http://dev-c.com](http://dev-c.com) |
| **ScriptHookVDotNet3 nightly** | [https://github.com](https://github.com) |

> Use the **nightly build** (`v3.7.0-nightly` or newer) — stable `v3.5.1`/`v3.6.0` are outdated on newer GTA V versions.

---

## Installation

1. Install **ScriptHookV** → copy `ScriptHookV.dll` + `dinput8.dll` to your GTA V root folder.
2. Install **SHVDN3 nightly** → copy `.asi` files to your GTA V root folder and `.dll` files to `scripts\`.
3. Download `KBCheatMenu.dll` and the `KBCheatMenu_Thumbs` folder from **Releases** and place both inside your GTA V `scripts\` folder.
4. Launch GTA V Story Mode and press **`F7`** to open the menu.

---

## Controls

### Menu & Hotkeys

| Key | Action |
| :--- | :--- |
| **`F7`** | Open / Close Menu |
| **`F6`** | Toggle FreeCam (`ON` / `OFF`) |
| **`↑` `↓`** / **`Num 8` `2`** | Navigate (hold = fast scroll) |
| **`Enter`** / **`Num 5`** | Confirm / Spawn / Teleport / Change Skin / Clear Area |
| **`Backspace`** / **`Num 0`** | Back / Close |
| **`←` `→`** / **`Num 4` `6`** | Change value / Category / Save or Clear garage slot |

### FreeCam Controls (when active)

| Key / Input | Action |
| :--- | :--- |
| **Mouse** / **Right Stick** | Look around (Pitch / Yaw) |
| **`W` `A` `S` `D`** / **Left Stick** | Fly Forward / Left / Backward / Right |
| **`Space`** or **`E`** | Fly Up |
| **`Q`** | Fly Down |
| **`Left Shift`** | Speed Boost (`×4`) |
| **`Left Ctrl`** | Slow Precision Mode (`×0.25`) |
| **Mouse Wheel** | Adjust base flight speed (`1–300 m/s`) |
| **`Enter`** or **`F`** | Teleport player/vehicle to camera position (snaps to ground) |
| **`F6`** / **`Backspace`** / **`Esc`** | Exit FreeCam and return camera to player |

---

## Changelog

### v8.0 — World Control Update
* Added **World (`Світ / World`)** section with instant switching between 8 weather presets (*Extra Sunny, Clear, Clouds, Rain, Thunder, Snow, Halloween, Foggy*) and automatic weather persistence cleanup (`CLEAR_WEATHER_TYPE_PERSIST`) on unload.
* Added precision **Traffic Density** and **Ped Density** controls (`0%` to `100%` in `20%` steps) affecting vehicles, ambient pedestrians, and indoor/outdoor scenario NPCs.
* Added **Riot Mode**, **Blackout** (city-wide artificial lights off), **Moon Gravity**, and multi-stage **Slow Motion** (`OFF`, `75%`, `50%`, `25%`) with automatic time-scale reset on player death.
* Added **Clear Area** (`100 m` radius) with safe protection for your current vehicle, attached trailer, mission/persistent entities, and active bodyguards.
* Added `NeedsEveryFrame` tick optimization so per-frame world natives consume zero overhead when idle.

### v7.0 Mini — FreeCam Update
* Added **FreeCam** mode in the **Teleport** section and instant **`F6`** hotkey toggle with smooth FPS-independent camera flight, live world streaming (`SET_FOCUS_POS_AND_VEL`), entity freezing, speed controls (`Shift`/`Ctrl`/Mouse Wheel), and ground-snapped teleportation (`Enter`/`F`).
* Refined Bodyguards & Convoy AI: added direct off-road & wrong-way pursuit flags (`IgnoreRoads` + `TakeShortestPath`), smoother braking sync without bumper collisions, auto-reverse when stuck on obstacles, and 2-seater passenger capacity fixes.

### v6.0 Mini — Bodyguards & Smart Convoy Update
* Added **Bodyguards** section: spawn up to 20 guards (12 models, 8 weapons), invincibility toggle, 3 formations (`Loose`, `Circle`, `Line`), teleport, and cleanup.
* Added **Escort Convoy** system (`1–10` vehicles across 7 models) with road-following AI, braking speed sync, dead-driver replacement, and one-click convoy repair.
* Added **Combat Vanguard & Anti-Air**: guards push 5 m ahead during gunfights and shoot down hostile/police helicopters within 150 m.
* Added automatic passenger seat filling in your car and traffic hijacking when extra guards need transport.
* Added radar blips: orange for guards on foot, green for escort vehicles, and auto-expiring red casualty markers (`150 m` / `45 s`).

### v5.0 Mini — Teleport Update
* Added **Teleport** section with 8 location categories (100+ locations) and smart ground-height detection.
* Added **To Waypoint** teleportation with multi-altitude ground scanning (`1000 m` down to `30 m`) to prevent falling under the map.
* Added **Back (Previous Position)** toggle to switch between your last and current locations.
* Added full vehicle teleportation support with automatic ground placement.

### v4.0 — Skins & State Preservation Update
* Added **Skins** section with 100+ models across 8 categories (*Story, GTA Online, Police & FIB, Military, EMS & Fire, Animals, Special & Monsters, Civilians & Gangs*).
* Added **Default Skin (Reset)** to restore Michael, Franklin, or Trevor.
* Added automatic state preservation (weapons, ammo, health, armor, invincibility, and vehicle seat) and animal-in-vehicle freeze protection.

### v3.0 — Garage, Car Customs & Preview Update
* Added **Garage** section with 5 persistent save slots (`KBCheatMenu_Saves.ini`), restoring custom RGB/standard colors, tuning mods, neon, xenon, wheels, and license plates.
* Added **Car Customs** section (Max Upgrade, 23 color presets, Random color, Metallic paint, Custom plate, Repair, Clean).
* Added live vehicle preview panel (`KBCheatMenu_Thumbs`) to **Car Spawner** and expanded vehicle catalog to 150+ models.

### v2.0 — Weapons, Ramps, Time & Settings Update
* Added **Weapons** section (Give All Weapons, individual weapon browser, Infinite Ammo, No Reload, Explosive/Fire bullet types, Parachute).
* Added **Ramp Spawner** with 20+ ground-snapped ramps and obstacles.
* Added **Time Settings** (clock control, Freeze Time, 6 time speeds, Real-Time Sync, 13 weather presets).
* Added **Settings** section with 3 UI color themes, **EN / UA** bilingual support, and persistent configuration (`KBCheatMenu_Config.ini`).

### v1.0 — Initial Release
* Core lightweight menu framework (`F7`) with dynamic idle interval optimization (`0 ms` active / `25 ms` idle) for zero FPS impact.
* Added **Player Options** (God Mode, Super Speed, NoClip, Fly Mode, Wanted Level control, Heal) and **Vehicle Settings** (Invincible, Invisible, Rainbow Colors, Infinite Nitro, Seatbelt, Freeze, Explode).
