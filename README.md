# KB Cheat Menu — GTA V Mod

A feature-rich cheat menu for GTA V Single Player, written in C# using ScriptHookVDotNet3.

> ⚠️ **Single Player only. Never use in GTA Online.**

---

## What's New in v3.0 — Big Upgrade

- 🖼️ **Vehicle Preview Panel** — when browsing Car Spawner, a panel appears on the left showing the selected vehicle name, category and icon
- 💾 **Settings Persistence** — theme and language are saved to `KBCheatMenu_Config.ini` and restored automatically on every game launch
- 🎨 **Garage Color Fix** — saved vehicles now remember their exact colors (standard + custom RGB), restored perfectly when spawned

---

## Features

### 👤 Player Options
- God Mode, Infinite Ammo, Super Speed
- NoClip — fly through walls (W/S/A/D + Q/E)
- Never Wanted, Set Wanted Level (0–5)
- Heal Player — full HP + armor
- **Fly Mode** — fly freely as a character (W/S/A/D + Space/Ctrl)

### 🚗 Car Spawner (150+ vehicles)
- **Vehicle Preview Panel** — shows vehicle info on left side while browsing
- Supercars, Sports, Classic, Muscle, Offroad, SUVs, ATVs
- Motorcycles: Sport, Choppers, Dirt, Mopeds
- Bicycles, Military, Helicopters, Jets, Boats, Submarines
- Smooth scroll + fast-scroll (hold ↑↓)

### 🏠 Garage
- 5 save slots — persistent between game sessions
- **Full color restoration** — saves and restores exact vehicle colors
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
- **Saved automatically** — persist between sessions
- Language: EN / UA — **saved automatically**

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
3. Download `KBCheatMenu.dll` from [Releases](../../releases) → copy to `scripts\`
4. Launch GTA V → press **F7**

```
GTA V\
├── ScriptHookV.dll
├── dinput8.dll
├── ScriptHookVDotNet3.asi
└── scripts\
    ├── ScriptHookVDotNet3.dll
    ├── KBCheatMenu.dll
    ├── KBCheatMenu_Saves.ini     ← auto-created
    └── KBCheatMenu_Config.ini    ← auto-created
```

---

## Controls

| Key | Action |
|---|---|
| `F7` | Open / Close |
| `↑` `↓` | Navigate (hold = fast scroll) |
| `Enter` | Confirm |
| `Backspace` | Back / Close |
| `←` `→` | Change value / Save to garage |

---

## Changelog

### v3.0 — Big Upgrade
- Vehicle preview panel in Car Spawner
- Settings persistence (theme + language saved)
- Garage color save/restore fix

### v2.0
- Garage with 5 save slots
- Menu position memory
- Fast scroll

### v1.0
- Initial release

---

> ⚠️ Single Player only. Do not use in GTA Online.
