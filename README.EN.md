Русский: [README.md](README.md)

<img src="https://raw.githubusercontent.com/Global-War-Addons/gwd_waypoints/main/catalog/icon.webp" width="112" align="right" alt="Personal Waypoints">

# gwd_waypoints — Personal Waypoints

**Global-War-Dev** · [Player guide](https://github.com/Global-War-Addons/gwd_waypoints/blob/main/catalog/description.en.md) · [Latest release](https://github.com/Global-War-Addons/gwd_waypoints/releases/latest)

In the launcher, open **Addons → Catalog**, or download `gwd_waypoints-<version>.zip` and install it from **Addons → Installed**.

A GlobalWar addon: your own marks on the PDA map and minimap with a name, a colour and an icon; notes on existing marks;
a "go to the mark" task. Settings — the tab "Personal waypoints".

## Features

- **A mark at the player's position.** A key (Num 5 by default; rebind it in Controls, the group "Personal waypoints")
  or the item "Place a mark here" in the right click menu of any spot on the PDA map. The window asks for the name (may
  be empty), the colour (6) and the icon (4). With the option "Ask for the name" off the mark is placed at once.
- **A note on an existing mark.** Right click a spot of the game (a smart, a squad, a stash…) → "My note on this mark":
  your own mark appears on that object (the object is not touched).
- **Your own mark:** right click → "Edit the mark", "Show the way" / "Cancel the way", "Delete the mark".
- **Show the way** is the PDA task "Go to the mark" (up to three at once, `gwd_waypoints_nav_1..3`). On arrival — a news
  item; by the option the mark removes itself.
- **The hint of a mark** — the name and the distance (or the location if the mark is on another one) — from
  `addons.map_spot_hint_provider`, survives a save.
- **The mark limit** — an option (20 for all the locations by default).

A right click on an **empty** place of the map is not supported: the engine has no such event (`UIMapWnd` shows the menu only
on an existing spot). The engine proposal is in the report / `gaps_engine`.

## How it works

A mark is a map spot on a server object. For "a mark in a point" the addon creates an invisible carrier object (a
`space_restrictor` with a tiny sphere, `alife():create`); it is released when the mark is removed. A note on a spot of the
game needs no carrier — the own spot goes on the same object. Records — `addons.state("gwd_waypoints")`:
`{marks = {[id] = {obj_id, level, x, y, z, lvid, gvid, text, color, icon, created, anchor = "own"|"spot"}}, seq, last_color, last_icon}`.
The map spot is a `_ser` spot (the engine saves it); the engine does not save the colour — `gwd_waypoints_core.sync()` sets it
again on every level start and every 10 s checks that the spots are in place (removed by someone — comes back; the object is
gone — the record is dropped).

## Options

| Option | Default | What it does |
|---|---|---|
| Mark limit | 20 | How many own marks at once (1–100) |
| Arrival radius, m | 15 | Radius of the task "Show the way" (read when the addon starts; tasks already given are not affected — the task API takes a number only) |
| Remove the mark on arrival | off | After the task is done the mark is removed |
| Distance in the mark hint | on | "Name (123 m)" |
| Ask for the name of the mark | on | The key opens the window; off — the mark at once |
| Item "Place a mark here" in the spot menu | on | An item in the menu of any spot |
| Item "My note on this mark" | on | An item in the menu of a spot of the game |

## Removing the addon

On disabling / `addon_reload` the marks leave the map (`on_unload`), the records stay in the save. The carriers stay in the
save as invisible objects.

> **Important.** The map spots are `_ser` spots: they are written to the save, and a save with an unknown spot type does
> not load (`R_ASSERT` in `map_location.cpp`). `on_unload` takes the spots off only in a running game. If the addon is
> disabled or removed from the main menu with the marks still on, a save with them may fail to load. So **before
> disabling** run `gwd_waypoints_clear_marks` in the console (deletes all marks, records and carriers) and save the game.

## Install

Install the complete release ZIP through the launcher. Keep the addon files separate from the base game.
