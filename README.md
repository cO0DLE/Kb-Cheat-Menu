# KB Cheat Menu — GTA V Mod

A feature-rich cheat menu for GTA V Single Player, written in C# using ScriptHookVDotNet3.

> ⚠️ **Single Player only. Never use in GTA Online.**

---

## What's New in v3.0 — Big Upgrade

- 🖼️ **Vehicle Preview Panel** — when browsing Car Spawner, a panel appears on the left showing the selected vehicle name, category, and icon
- 💾 **Settings Persistence** — your selected theme and language are automatically saved to `KBCheatMenu_Config.ini` and restored on every game launch
- 🏠 **Full Garage Tuning & Color Save (`KBCheatMenu_Saves.ini`)** — saved vehicles now reliably store and restore all customization: standard & custom RGB colors, pearlescent, wheels, turbo, xenon headlights, neon lights & colors, tire smoke, window tint, license plate, liveries, and all visual/performance mods

---

## Features

### 👤 Player Options
- God Mode, Infinite Ammo, Super Speed
- NoClip — fly through walls (W/S/A/D + Q/E)
- Never Wanted, Set Wanted Level (0–5)
- Heal Player — full HP + armor
- **Fly Mode** — fly freely as a character (W/S/A/D + Space/Ctrl)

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
| `Enter` | Confirm / Spawn saved vehicle |
| `Backspace` | Back / Close |
| `←` `→` | Change value / Save or Clear garage slot |

---

## Changelog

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
