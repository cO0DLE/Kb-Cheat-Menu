# KB Cheat Menu — GTA V Mod

A feature-rich cheat menu for GTA V Single Player, written in C# using ScriptHookVDotNet3.

> ⚠️ **Single Player only. Never use in GTA Online.**

---

## What's New in v4.0 — Time & Weapons Update

- 🕐 **Time Settings** — brand new section: set the exact hour and minutes, freeze time, change the speed of the in-game clock, sync the game clock with your real PC time, and pick any weather
- 🔫 **Weapons Section** — brand new section: give every weapon in the game at once, pick a single weapon from the full list, get a parachute, refill ammo, and remove all weapons
- 💥 **Special Bullet Types** — switch between Normal, Explosive (bombs), Fire, and Explosive + Fire bullets
- ♾️ **Infinite Ammo & No Reload** — separate toggles that also apply to weapons you receive after enabling them

---

## Features

### 👤 Player Options
- God Mode, Infinite Ammo, Super Speed
- NoClip — fly through walls (W/S/A/D + Q/E)
- Never Wanted, Set Wanted Level (0–5)
- Heal Player — full HP + armor
- **Fly Mode** — fly freely as a character (W/S/A/D + Space/Ctrl)

### 🔫 Weapons
- **Give All Weapons** — every weapon from the game, 9999 ammo each, plus a parachute
- **Selected Weapon** — browse the full alphabetical weapon list with ←/→ and give it with Enter
- **Parachute** — gives a parachute and a reserve parachute
- **Refill Ammo** — tops up ammo for all weapons you currently own
- **Infinite Ammo** — never run out of bullets (applies to newly received weapons too)
- **No Reload** — shoot without reloading
- **Bullet Type** — Normal / Bombs (explosive) / Fire / Bombs + Fire
- **Remove All Weapons** — clears your inventory

### 🕐 Time Settings
- **Hour / Minutes** — change the time with ←/→ (hours ±1, minutes ±5)
- **Freeze Time** — stop the in-game clock
- **Time Speed** — 6 modes: Real time, Slow, Normal, Fast x2, Fast x4, Very fast
- **Sync Real Time** — the game clock follows your real PC time
- **Weather** — Auto, Extra Sunny, Clear, Clouds, Overcast, Rain, Thunder, Foggy, Smog, Light Snow, Snow, Blizzard, Xmas
- **Quick time presets** — Morning (06:00), Noon (12:00), Evening (18:00), Midnight (00:00)

### 🚗 Car Spawner (150+ vehicles)
- **Vehicle Preview Panel** — shows vehicle info on the left side while browsing
- Supercars, Sports, Classic, Muscle, Offroad, SUVs, ATVs
- Motorcycles: Sport, Choppers, Dirt, Mopeds
- Bicycles, Military, Helicopters, Jets, Boats, Submarines
- Smooth scroll + fast-scroll (hold ↑↓)

### 🏠 Garage
- 5 save slots — persistent between game sessions (`KBCheatMenu_Saves.ini`)
- **Full tuning & color restoration** — saves and restores exact vehicle colors (standard + custom RGB), mods, neon, xenon, wheels, and plates
- Press **→** to save, **Enter** to spawn, **←** to clear

### 🔧 Car Customs
- Max Upgrade — instantly max all mods
- 23 color presets, Random color, Metallic paint
- Custom plate, Repair, Clean vehicle

### 🚙 Vehicle Settings
- Invincible, Invisible, Rainbow Colors
- Infinite Nitro, Seatbelt, Freeze, Explode

### 🛸 Ramp Spawner
- 20+ ramps placed at exact ground level, frozen in place

### ⚙️ Settings
- 3 color themes: Green/Orange · Blue/Yellow · Purple/Green
- Language: EN / UA
- **Auto-saved** to `KBCheatMenu_Config.ini` — persists between game sessions

---

## Requirements

| Software | Download |
|---|---|
| **ScriptHookV** | http://www.dev-c.com/gtav/scripthookv/ |
| **ScriptHookVDotNet3 nightly** | https://github.com/scripthookvdotnet/scripthookvdotnet-nightly/releases |

> Use **nightly** build — stable v3.5.1/v3.6.0 are broken on newer GTA V.

---

## Installation

1. Install **ScriptHookV** → copy `ScriptHookV.dll` + `dinput8.dll` to GTA V root
2. Install **SHVDN3 nightly** → copy `.asi` to GTA V root, `.dll` to `scripts\`
3. Download `KBCheatMenu.dll` and the `KBCheatMenu_Thumbs` folder from [Releases](../../releases) → copy both to `scripts\`
4. Launch GTA V → press **F7**

---

## Controls

| Key | Action |
|---|---|
| `F7` | Open / Close |
| `↑` `↓` | Navigate (hold = fast scroll) |
| `Enter` | Confirm / Spawn saved vehicle / Give weapon |
| `Backspace` | Back / Close |
| `←` `→` | Change value / Save or Clear garage slot |

---

## Changelog

### v4.0 — Time & Weapons Update
- Added **Time Settings** section: hour, minutes, freeze time, 6 time speeds, real-time sync, 13 weather types, and quick presets (06:00 / 12:00 / 18:00 / 00:00)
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

> ⚠️ Single Player only. Do not use in GTA Online.
