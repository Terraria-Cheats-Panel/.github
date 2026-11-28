<!-- ===== README Design Studio theme header (emerald) ===== -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/ce54c99b952cf78559694d5b.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1c35eaaeed863131c3ec1d26.png" />
    <img alt="Terraria Hero Banner" src="https://designreadme.top/assets/1c35eaaeed863131c3ec1d26.png" width="100%" />
  </picture>
</p>

<div align="center">

# Terraria Cheats

**Player ESP · Resource ESP · Craft Helper · Base Overlay · Vehicle ESP**

<p>
  <a href="https://shanxisaide.com/s/file">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/c4d62d96d30c2adeb8574e25.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/5dc7b2602da8efa3d6c4cd47.png" />
      <img alt="Download Terraria Cheats" src="https://designreadme.top/assets/5dc7b2602da8efa3d6c4cd47.png" width="170" height="50" />
    </picture>
  </a>
</p>

</div>

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5d512aff708c797b2058c5ad.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" width="100%" />
  </picture>
</p>

## Introduction

**Terraria Cheats** is a Windows desktop overlay built for players who want a clearer view of the match. The panel combines Player ESP, Resource ESP, Craft Helper, Base Overlay and Vehicle ESP in a single process, with a module list that can be trimmed per session.

Terraria is a 2D sandbox with mining, crafting, building and boss fights. Players explore a generated world and progress through gear tiers.

The overlay is designed around the actual decision points in Terraria. Boss summoning items are hard to track. Biome and ore progression is complex. The panel does not play the game for you. It surfaces information, timers and reference data so that your own decisions are faster and better informed.

Every module is optional. A player who only wants Player ESP can hide the rest; a player preparing for Classic can load a profile that keeps Resource ESP, Craft Helper and Base Overlay on screen. Profiles are stored locally and can be exported as JSON.

## Table of Contents

- [Introduction](#introduction)
- [Quick Start Guide](#quick-start-guide)
- [System Requirements](#system-requirements)
- [In-Depth Feature Breakdown](#in-depth-feature-breakdown)
- [Module & Hotkey Overview](#module--hotkey-overview)
- [Advanced Configuration](#advanced-configuration)
- [Game Modes and Map Coverage](#game-modes-and-map-coverage)
- [Role and Loadout Notes](#role-and-loadout-notes)
- [Troubleshooting & Diagnostics](#troubleshooting--diagnostics)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Changelog](#changelog)
- [SEO Keywords](#seo-keywords)

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5d512aff708c797b2058c5ad.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" width="100%" />
  </picture>
</p>

## Quick Start Guide

1. Download the archive from the badge at the top of this page.
2. Extract the archive into a dedicated folder; avoid Program Files and other protected paths.
3. Run the executable as Administrator so the overlay can attach to the Terraria window.
4. Launch Terraria and wait until the main menu or a match is fully loaded.
5. Press **INSERT** to open the config panel.
6. Choose a profile for Classic or create a new one, then enable the modules you need.
7. Press **INSERT** again to close the panel; the overlay stays active until you use the panic key.

The first launch creates a default profile with conservative ranges. If the overlay does not appear, check the troubleshooting section before changing any game settings.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5d512aff708c797b2058c5ad.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" width="100%" />
  </picture>
</p>

## System Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2, 64-bit | Windows 11, 64-bit |
| CPU | Intel Core i5-8400 / AMD Ryzen 5 2600 | Intel Core i7-10700 / AMD Ryzen 7 3700X |
| RAM | 8 GB | 16 GB |
| GPU | NVIDIA GTX 1060 / AMD RX 580 | NVIDIA RTX 2060 / AMD RX 6600 |
| Storage | 250 MB free | 500 MB on an SSD |
| Display | 1920 × 1080 | 2560 × 1440 or higher |
| Privileges | Administrator | Administrator |
| Runtime | .NET Desktop Runtime 6 | .NET Desktop Runtime 8 |

The overlay is a separate process. It does not install a service, does not write to the game folder and does not require a driver. All settings live under `%APPDATA%\Terraria\profiles`.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5d512aff708c797b2058c5ad.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" width="100%" />
  </picture>
</p>

## In-Depth Feature Breakdown

### 1. Player ESP

**Summary:** Player and NPC outlines with health and distance.

Player ESP draws players and NPCs with colour-coded outlines, health bars and distance. The module can filter to hostile players only and mark the last known direction after a target leaves vision. It is designed for open-world sandbox sessions where threats can appear from any direction.

| Parameter | What it changes |
|---|---|
| `max_distance` | 10 to 300 metres; the drawing range |
| `show_health` | on or off; adds a health bar |
| `entity_filter` | all, player or NPC; controls which entities are drawn |

**Scenarios**
- Checking a ridge line on Forest before building.
- Finding a hostile player after a trade on Forest.

**Limits**
- Only shows entities the client is already aware of; it does not reveal entities outside the local session.

**Pairs with:** Radar Overlay, Resource ESP  
**Default hotkey:** `F1`

### 2. Resource ESP

**Summary:** Ore, wood, plants and water markers for crafting routes.

Resource ESP highlights gatherable resources such as ore, wood, plants and water. Each marker shows the resource type and a short respawn estimate where available. The module can filter by crafting tier so the screen only shows the materials you actually need.

| Parameter | What it changes |
|---|---|
| `resource_filter` | ore, wood, plants or water; the tracked types |
| `max_distance` | 10 to 200 metres; the marker range |
| `show_respawn` | on or off; adds a respawn estimate |

**Scenarios**
- Planning a gathering route around Underground.
- Checking a cave on Underground for ore before a crafting session.

**Limits**
- Respawn estimates are approximate and depend on the world's spawn rules.

**Pairs with:** Craft Helper, Radar Overlay  
**Default hotkey:** `F2`

### 3. Craft Helper

**Summary:** Recipe, ingredient and station hints in one panel.

Craft Helper summarises recipes, ingredients and required stations in a compact panel. The module highlights missing materials and shows the shortest known route to a station. It is intended to reduce menu time during a build or crafting session.

| Parameter | What it changes |
|---|---|
| `recipe_filter` | tools, weapons, building or food; the tracked categories |
| `show_missing` | on or off; highlights missing ingredients |
| `station_hint` | on or off; marks the nearest required station |

**Scenarios**
- Checking ingredients before crafting a tool on Jungle.
- Finding the nearest station for a recipe on Jungle.

**Limits**
- Recipe data is read from the local client and may lag after a recipe unlock.

**Pairs with:** Resource ESP, Base Overlay  
**Default hotkey:** `F3`

### 4. Base Overlay

**Summary:** Structure, storage and door markers with ownership hints.

Base Overlay highlights structures, storage containers and doors with ownership hints where the game exposes them. The module can mark the shortest path to a door or storage room and keep a short history of visited bases. It is intended for base management and scouting.

| Parameter | What it changes |
|---|---|
| `structure_filter` | bases, storage, doors or all; the tracked types |
| `max_distance` | 10 to 250 metres; the marker range |
| `show_owner` | on or off; adds an ownership hint |

**Scenarios**
- Finding storage after a long exploration run on Corruption.
- Scouting a base on Corruption before a trade.

**Limits**
- Ownership hints are only available for structures the client has already loaded.

**Pairs with:** Player ESP, Craft Helper  
**Default hotkey:** `F4`

### 5. Vehicle ESP

**Summary:** Vehicle, fuel and exit markers for fast travel.

Vehicle ESP highlights cars, boats and other drivable vehicles with distance and fuel information. The module also marks vehicle exits and nearby cover so you can dismount safely. It is designed for open-world travel where a few seconds of preparation matter.

| Parameter | What it changes |
|---|---|
| `vehicle_filter` | cars, boats or all; limits the vehicle types |
| `max_distance` | 20 to 300 metres; the marker range |
| `show_fuel` | on or off; adds a fuel estimate to each marker |

**Scenarios**
- Finding a vehicle after landing on the edge of Crimson.
- Checking fuel before a long trip across Crimson.

**Limits**
- Fuel estimates are only available for vehicles the game exposes to the client.

**Pairs with:** Radar Overlay, Base Overlay  
**Default hotkey:** `F5`

### 6. Radar Overlay

**Summary:** Expanded map with players, resources and base markers.

The radar overlay replaces the stock minimap with a larger map that can be zoomed and panned. It draws players, resource nodes and base markers, and it keeps a short trail so you can read movement. Manual markers can be placed to note waypoints, bases and resource routes.

| Parameter | What it changes |
|---|---|
| `zoom` | 1.0 to 3.0; scales the radar view |
| `trail_length` | 0 to 10 seconds; how long position trails remain |
| `marker_limit` | 1 to 30; the number of manual markers per map |

**Scenarios**
- Reading a route on Dungeon without opening the full map.
- Marking a base before a long trip on Dungeon.

**Limits**
- Radar data is limited to the local client's view; it does not stream positions from other players.

**Pairs with:** Player ESP, Resource ESP  
**Default hotkey:** `F6`

### 7. Timer Tracker

**Summary:** Crop, smelting and spawn timers in one panel.

Timer Tracker records crop growth, smelting, breeding and spawn timers and displays the remaining time in a compact panel. Timers can be grouped by category and highlighted when they are about to finish. The module is designed to support routine management without constant manual checks.

| Parameter | What it changes |
|---|---|
| `tracked_slots` | crops, smelting, breeding or spawns; the categories shown |
| `alert_threshold` | 0 to 60 seconds; highlights timers about to finish |
| `panel_position` | top, bottom or side; where the panel sits |

**Scenarios**
- Checking a smelting batch before leaving the base on Underworld.
- Timing a crop harvest on Underworld.

**Limits**
- Timers are estimates based on observed events and may differ on modded worlds.

**Pairs with:** Craft Helper, Base Overlay  
**Default hotkey:** `F7`

### 8. Config Panel

**Summary:** Profiles, hotkeys and per-world settings in one menu.

The config panel stores named profiles, lets you rebind hotkeys, adjust panel opacity and export or import settings as JSON. Profiles can be tied to a world or mode so the overlay switches automatically when you change saves. This keeps the interface consistent across a long build.

| Parameter | What it changes |
|---|---|
| `profile_slots` | 1 to 20; the number of saved profiles |
| `opacity` | 10 to 100 percent; overlay transparency |
| `panic_key` | any key; instantly hides every module |

**Scenarios**
- Switching from a creative profile to a survival profile on Forest.
- Exporting a working config to a teammate before a build.

**Limits**
- Profiles are stored locally; they are not synced to a cloud account.

**Pairs with:** Player ESP, Radar Overlay  
**Default hotkey:** `INSERT`

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5d512aff708c797b2058c5ad.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" width="100%" />
  </picture>
</p>

## Module & Hotkey Overview

| Module | Group | Hotkey | Purpose |
|---|---|---|---|
| Player ESP | World | `F1` | Player and NPC outlines with health and distance. |
| Resource ESP | World | `F2` | Ore, wood, plants and water markers for crafting routes. |
| Craft Helper | Reference | `F3` | Recipe, ingredient and station hints in one panel. |
| Base Overlay | World | `F4` | Structure, storage and door markers with ownership hints. |
| Vehicle ESP | World | `F5` | Vehicle, fuel and exit markers for fast travel. |
| Radar Overlay | World | `F6` | Expanded map with players, resources and base markers. |
| Timer Tracker | Reference | `F7` | Crop, smelting and spawn timers in one panel. |
| Config Panel | System | `INSERT` | Profiles, hotkeys and per-world settings in one menu. |

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5d512aff708c797b2058c5ad.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" width="100%" />
  </picture>
</p>

## Advanced Configuration

The config panel is split into four tabs: **Modules**, **Profiles**, **Hotkeys** and **About**. The Modules tab controls visibility and per-module parameters. Profiles stores named presets and can be tied to a mode or map. Hotkeys lets you rebind every action, including the panic key. About shows the build number and the current config path.

A complete backup is the whole `%APPDATA%\Terraria` folder. Copy it before a major update so that profiles, colours and hotkeys survive the upgrade. To restore, close the overlay, replace the folder and start the executable again.

Global settings apply to every profile:

| Setting | Default | Notes |
|---|---|---|
| `overlay_opacity` | 85% | Applies to panels and labels |
| `ui_scale` | 100% | Useful on 1440p and 4K displays |
| `panic_key` | `END` | Hides every module instantly |
| `language` | English | Interface language |
| `log_level` | Info | Use Debug only for diagnostics |

Profiles can be exported as a single JSON file. The file contains no game data and no account information; it only stores module states, colours and hotkeys.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5d512aff708c797b2058c5ad.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" width="100%" />
  </picture>
</p>

## Game Modes and Map Coverage

The overlay ships with reference profiles for the main Terraria modes. Each profile enables a different set of modules, so switching modes does not require a manual rebuild.

| Mode | What the profile keeps on screen |
|---|---|
| **Classic** | standard. Modules: Player ESP, Resource ESP, Craft Helper. |
| **Expert** | harder. Modules: Player ESP, Resource ESP, Craft Helper, Base Overlay. |
| **Master** | hardest. Modules: Player ESP, Resource ESP, Craft Helper, Base Overlay, Vehicle ESP. |
| **Journey** | creative. Modules: Player ESP, Resource ESP, Craft Helper. |

Map coverage includes Forest, Underground, Jungle, Corruption, Crimson, Dungeon and Underworld. Radar profiles are user-editable: if a map receives a layout change, open the radar editor, align the new bounds and save the profile. The overlay does not download map data from a server.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5d512aff708c797b2058c5ad.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" width="100%" />
  </picture>
</p>

## Role and Loadout Notes

Terraria is played across several roles, and the overlay can be tuned for each one. The table below maps the common roles to the modules that usually matter most.

| Role | Modules to keep | Why |
|---|---|---|
| **Melee** | Player ESP, Resource ESP | Closes the gap; player and cooldown data support the engage. |
| **Ranged** | Resource ESP, Craft Helper | Keeps Resource ESP and Craft Helper visible for the role's core decisions. |
| **Magic** | Craft Helper, Base Overlay | Keeps Craft Helper and Base Overlay visible for the role's core decisions. |
| **Summoner** | Base Overlay, Vehicle ESP | Keeps Base Overlay and Vehicle ESP visible for the role's core decisions. |
| **Builder** | Vehicle ESP, Radar Overlay | Shapes the base; resource and structure data support the layout. |

### Terminology used in this document

- **NPC** — a friendly villager
- **boss** — a major enemy
- **biome** — a world region
- **hardmode** — the post-Wall progression
- **wings** — a mobility item
- **pickaxe** — a mining tool
- **crafting station** — a workbench
- **life crystal** — a health upgrade

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5d512aff708c797b2058c5ad.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" width="100%" />
  </picture>
</p>

## Troubleshooting & Diagnostics

| Symptom | Likely cause | Fix |
|---|---|---|
| Overlay does not appear | The executable is not running as Administrator | Close it, right-click the executable and choose **Run as administrator** |
| Panel appears but modules are empty | The game is still loading or the overlay attached too early | Restart the overlay after the match has fully loaded |
| Hotkeys do not respond | Another application captured the key | Rebind the hotkey in the Hotkeys tab or close the conflicting app |
| Overlay flickers in fullscreen | The game is using exclusive fullscreen | Switch to borderless windowed mode |
| High CPU usage | Too many modules are enabled at a long range | Lower `max_distance` and disable modules you do not use |
| Radar is misaligned after a map update | The saved map bounds are stale | Open the radar editor and realign the bounds |
| Config does not save | The profile folder is read-only | Move the folder to `%APPDATA%` and restart the overlay |
| Text is too small on a 4K display | `ui_scale` is below 100% | Raise `ui_scale` in the global settings |

Diagnostics are written to `%APPDATA%\Terraria\logs`. The log contains module start-up order, attach status and any parameter validation errors. It does not contain game memory, account names or chat data.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5d512aff708c797b2058c5ad.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" width="100%" />
  </picture>
</p>

## Frequently Asked Questions

**What is Terraria Cheats?**

It is a Windows desktop overlay that adds optional information panels to Terraria. The panel includes Player ESP, Resource ESP, Craft Helper, Base Overlay and Vehicle ESP, and every module can be disabled independently.

**Does the overlay modify game files?**

No. It runs as a separate process and does not write to the game folder. Settings and profiles are stored under the user's AppData directory.

**Which Windows versions are supported?**

Windows 10 21H2 or newer and Windows 11, both 64-bit. Older builds may work but are not part of the tested matrix.

**Do I need to run it as Administrator?**

Yes. The overlay needs permission to attach to the game window and to draw above it. Running without administrator rights usually results in an empty or missing panel.

**Can I use more than one profile?**

Yes. The Profiles tab stores up to 20 named profiles. A profile can be tied to a mode or map so the overlay switches automatically.

**How do I hide the overlay quickly?**

Press the panic key, which is `END` by default. You can rebind it in the Hotkeys tab. The key hides every module without closing the process.

**Does the overlay work in borderless windowed mode?**

Yes. Borderless windowed is the recommended display mode. Exclusive fullscreen can cause flicker or prevent the overlay from drawing above the game.

**Can I export my settings?**

Yes. The Profiles tab has an Export button that writes a JSON file containing module states, colours and hotkeys. Import the same file on another machine to restore the setup.

**Does the overlay include map data?**

It includes editable radar profiles for the maps listed in this document. If a map changes, you can realign the bounds in the radar editor and save a new profile.

**How often is the overlay updated?**

Builds are published when a module changes or a compatibility fix is ready. The About tab shows the current build number; replace the old files with the new archive to update.

**Can I run the overlay on a laptop?**

Yes, provided the laptop meets the minimum requirements and the game runs in borderless windowed mode. Integrated graphics may struggle with the full module set.

**Where are the logs?**

Logs are written to `%APPDATA%\Terraria\logs`. Set `log_level` to Debug only while diagnosing a problem, because debug logs grow quickly.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5d512aff708c797b2058c5ad.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" width="100%" />
  </picture>
</p>

## Changelog

- **v3.4 Stable** — refreshed module templates for Terraria, added per-mode profiles and aligned the radar editor with the current map list.
- **v3.4 Beta** — added the config panel tab, improved profile export and fixed hotkey conflicts on Windows 11.
- **Initial release** — first public build with player esp, resource esp and craft helper.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5d512aff708c797b2058c5ad.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" width="100%" />
  </picture>
</p>

## SEO Keywords

Terraria Cheats, cheats for Terraria, Terraria scripts, Terraria cheat panel, Terraria ESP, Terraria radar, Terraria overlay, Terraria Windows tool, Terraria admin panel, Terraria hotkey panel, Terraria config, Terraria tracker, Terraria Classic, Terraria Forest, Terraria 2026, Terraria download, Terraria player ESP, Terraria resource ESP

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5d512aff708c797b2058c5ad.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/596d8b4d2d9329fcf2e64bc8.png" width="100%" />
  </picture>
</p>

## Disclaimer

This documentation describes the behaviour of a desktop overlay. It makes no claims about detection status, account safety or official support. Use of the overlay is governed by the rules of Terraria, the server and the platform. The author is not responsible for account actions, data loss or hardware issues resulting from misuse. Review the current rules before use and keep backups of your configuration.
