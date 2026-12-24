# crx_pedscale — FiveM Character Scaling Script

Adjust your players' height and build dynamically using a live NUI slider menu powered by `SetEntityMatrix`. Overhauled from `tgiann-ped-scale` with a unified command, real-time previewing, body presets, and multi-framework support.

## Features

- **Unified Single Command (`/pedscale`)**  
  Opens a clean NUI slider interface for adjusting both height and weight/width in one place.
- **Live Character Preview & Camera Orbit**  
  Changes preview on your ped in real time as you drag the sliders; hold **Right-Click** to rotate the camera around your character, or press **ESC** to cancel and revert unsaved changes.
- **Imperial Height Readout & Body Presets**  
  Displays approximate height in feet and inches alongside the scale multiplier, plus one-click presets (`Default`, `Short`, `Tall`, `Slim`, `Stocky`, `Heavy`).
- **Admin Target Scaling**  
  Staff can run `/pedscale [id]` or look up any online Server ID directly inside the menu to adjust another player's scale live.
- **Multi-Framework & Automatic SQL**  
  Works out of the box with **QBCore**, **ESX**, and **Standalone** servers, and automatically creates the `crx_pedscale` database table on startup.
- **Full State Bag Sync & Exports**  
  Synchronizes player proportions across all nearby clients and provides client/server exports for character creators and multicharacter menus.

## Known Limitations

Because this resource relies on GTA V's `SetEntityMatrix` native, the following engine limitations apply:

- **Unchanged Hitbox:** The character's collision bounds remain at the default ped size.
- **Animation Glitches:** Certain animations or ragdoll states may briefly reset the ped's visual proportions.
- **In-Vehicle Reversion:** Scaling is paused while seated inside a vehicle and automatically reapplies upon exiting.
- **Extreme Weight Values:** Pushing the build/width multiplier too high can cause noticeable limb or clothing distortion.

## Requirements

- [ox_lib](https://github.com)
- [oxmysql](https://github.com)

## Installation

1. Download or clone `crx_pedscale` into your server's `resources` directory.
2. *(Optional)* Import the SQL below if `Config.AutoCreateTable` is disabled:

```sql
CREATE TABLE IF NOT EXISTS `crx_pedscale` (
    `identifier` VARCHAR(64) NOT NULL,
    `height` FLOAT NOT NULL DEFAULT 1.0,
    `weight` FLOAT NOT NULL DEFAULT 1.0,
    `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`identifier`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
```

3. Add the following to your `server.cfg` **after** `ox_lib` and `oxmysql`:

```cfg
ensure crx_pedscale
```

4. Configure permissions, limits, and presets in `config.lua`, then restart your server.

## Commands & Permissions

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/pedscale` | Opens the Body Scale slider menu for yourself | Everyone *(configurable via `Config.Command.adminOnly`)* |
| `/pedscale [id]` | Opens the Body Scale menu targeting another online player | `group.admin` or QBCore `admin` |

## Exports

### Client Exports

```lua
-- Opens the Body Scale NUI menu for the local player
exports['crx_pedscale']:OpenScaleMenu()
```

### Server Exports

```lua
-- Set and optionally save a player's scale (persist defaults to true)
exports['crx_pedscale']:SetPlayerScale(source, 1.08, 0.95, true)

-- Returns { height = number, weight = number }
local scale = exports['crx_pedscale']:GetPlayerScale(source)
```

## Credits & License

- Based on [tgiann-ped-scale](https://github.com) by **TGIANN**, overhauled into **crx_pedscale**.
- Licensed under the **GPL-3.0 License**.
