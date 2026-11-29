# KB Cheat Menu — GTA V Mod

A feature-rich cheat menu for GTA V Single Player, written in C# using ScriptHookVDotNet3.

> ⚠️ **Single Player only. Never use in GTA Online.**

---

## Preview

```
┌─────────────────┐
│  KB             │
│  CHEAT MENU     │
├─────────────────┤
│ ► Player Options│
│   Car Spawner   │
│   Car Customs   │
│   Vehicle Set.  │
│   Ramp Spawner  │
│   Settings      │
└─────────────────┘
```

---

## Features

### 👤 Player Options
- God Mode — become invincible
- Infinite Ammo — unlimited magazine
- Super Speed — run faster
- NoClip — fly through walls (W/S/A/D + Q up / E down)
- Never Wanted — wanted level stays at 0
- Wanted Level — set from 0 to 5 with arrow keys
- Heal Player — full health + armor
- **Fly Mode** — fly freely as a character (W/S/A/D + Space up / Ctrl down)

### 🚗 Car Spawner (150+ vehicles)
- Supercars, Sports, Classic, Muscle
- Offroad, SUVs, ATVs
- Motorcycles: Sport, Choppers, Dirt, Mopeds
- Bicycles
- Military: Tanks, APC, Khanjali
- Helicopters, Planes / Jets
- Boats, Submarines

### 🔧 Car Customs
- **Max Upgrade** — instantly max out engine, transmission, brakes, turbo, armor and all mods
- Repair Vehicle
- Primary / Secondary color (23 colors, change with ← →)
- Random Color
- Metallic Paint
- Custom Plate (KB MENU, GTA V, UKRAINE… change with ← →)
- Clean Vehicle

### 🚙 Vehicle Settings
- Invincible Vehicle
- Invisible Vehicle
- **Rainbow Colors** — smooth RGB color cycling every frame
- Infinite Nitro — hold gas for constant boost
- Seatbelt — never get ejected
- Freeze Vehicle
- Repair
- Explode Vehicle

### 🛸 Ramp Spawner (20+ objects)
- Small / Medium / Large / XL wedge ramps
- Full Loop
- Stunt tubes, dock ramps, biker ramps
- Barriers and cones
- Placed 8m in front of player, frozen in place

### ⚙️ Settings
- Interface Theme: **Green/Orange** | **Blue/Yellow** | **Purple/Green**
- Language: **UA** / **EN**
- Opacity slider

---

## Requirements

| Software | Download |
|---|---|
| **GTA V** (Steam / Rockstar) | — |
| **ScriptHookV** | http://www.dev-c.com/gtav/scripthookv/ |
| **ScriptHookVDotNet3** (nightly) | https://github.com/scripthookvdotnet/scripthookvdotnet-nightly/releases |

> ⚠️ Use the **nightly** version of ScriptHookVDotNet3 (v3.6.0-nightly.89 or newer).  
> Stable v3.5.1 and v3.6.0 are broken on newer GTA V versions.

---

## Installation

### Step 1 — Install ScriptHookV

1. Download **ScriptHookV** from http://www.dev-c.com/gtav/scripthookv/
2. Extract the archive
3. Copy these files to your **GTA V root folder**:
```
GTA V\
├── ScriptHookV.dll       ← copy here
└── dinput8.dll           ← copy here
```

### Step 2 — Install ScriptHookVDotNet3 (nightly)

1. Go to https://github.com/scripthookvdotnet/scripthookvdotnet-nightly/releases
2. Download the latest release (e.g. `ScriptHookVDotNet-v3.7.0-nightly.93.zip`)
3. Extract and copy files:
```
GTA V\
└── ScriptHookVDotNet3.asi    ← copy here (root folder)

GTA V\scripts\
└── ScriptHookVDotNet3.dll    ← copy here (scripts folder)
```
> If the `scripts` folder doesn't exist — **create it manually**.

### Step 3 — Install KB Cheat Menu

1. Download `KBCheatMenu.dll` from the [Releases](../../releases) page
2. Copy it to:
```
GTA V\scripts\
└── KBCheatMenu.dll    ← copy here
```

### Final folder structure

```
GTA V\
├── GTA5.exe
├── ScriptHookV.dll
├── dinput8.dll
├── ScriptHookVDotNet3.asi
└── scripts\
    ├── ScriptHookVDotNet3.dll
    └── KBCheatMenu.dll
```

---

## Controls

| Key | Action |
|---|---|
| `F7` | Open / Close menu |
| `↑` `↓` | Navigate sections / items |
| `Enter` or `Numpad 5` | Confirm / Select |
| `Backspace` or `Numpad 0` | Back / Close |
| `←` `→` | Change value (color, theme, wanted level…) |

### Fly Mode controls (while active)
| Key | Action |
|---|---|
| `W` / `S` | Fly forward / backward |
| `A` / `D` | Fly left / right |
| `Space` | Fly up |
| `Ctrl` | Fly down |

---

## Troubleshooting

**Menu does not open (F7 does nothing)**
- Make sure `ScriptHookVDotNet3.asi` is in the GTA V **root** folder
- Make sure `ScriptHookVDotNet3.dll` is in `scripts\` folder
- Check `ScriptHookVDotNet.log` in the GTA V root for errors
- Use the **nightly** version, not stable 3.5.1 / 3.6.0

**Game crashes on launch**
- Remove incompatible mods from `scripts\` (e.g. GTACoOp with old SHVDN)
- Make sure all 3 files (ScriptHookV.dll, .asi, .dll) are the correct versions

**Ramp spawns in the air**
- Stand on flat ground before spawning
- The ramp appears 8m in front of you at ground level

**Vehicle mod says "model not found"**
- Some vehicles require specific DLC — this is normal
- Just try a different vehicle

---

## Changelog

### v1.0
- Initial release
- 150+ vehicles across 14 categories
- Fly mode, NoClip, God Mode, Infinite Ammo
- Car Customs with Max Upgrade and color picker
- Vehicle Settings with Rainbow Colors and Infinite Nitro
- Ramp Spawner with 20+ objects
- 3 color themes (Green/Orange, Blue/Yellow, Purple/Green)
- UA / EN language support
- Scroll system for long lists

---

## License

For **single player use only**.  
Do not use in GTA Online — you risk a ban.
