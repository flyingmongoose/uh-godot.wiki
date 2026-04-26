# Community Maps and Map Manifest

This page documents how map discovery works in the Godot port and how contributors can add bundled or community maps.

## Overview

The New Game map list is dynamic and loads maps from multiple sources in a stable order.

Load order:

1. Bundled manifest (`res://Assets/World/maps_manifest.json`)
2. Bundled directory scan (`res://Assets/World/World*.tscn`)
3. User manifest (`user://maps/maps_manifest.json`)
4. User directory scan (`user://maps/World*.tscn`)

Notes:

- Bundled + user maps are deduplicated by scene path.
- Entries are sorted by display name.
- UI groups entries under non-selectable headers ("Bundled Maps" and "Community Maps").

## Why Manifest-First

In exported builds, explicit manifest scene paths are deterministic and should be the primary source of truth.
The additional `res://Assets/World/World*.tscn` scan is kept for convenience during development and for maps that are present but not yet listed in the manifest.

## Bundled Manifest Format

Path: `res://Assets/World/maps_manifest.json`

```json
{
  "maps": [
    {
      "name": "WorldDev2D",
      "path": "res://Assets/World/WorldDev2D.tscn"
    },
    {
      "name": "WorldDev2D_simple",
      "path": "res://Assets/World/WorldDev2D_simple.tscn"
    }
  ]
}
```

- `path` is required.
- `name` is optional (see display name rules below).

## Community Maps

Community maps are loaded from `user://maps` in two ways:

1. Preferred: `user://maps/maps_manifest.json`
2. Drop-in scenes: `user://maps/World*.tscn`

Suggested OS paths (`user://maps`):

- Linux: `~/.local/share/godot/app_userdata/Unknown Horizons/maps`
- Windows: `%APPDATA%\Godot\app_userdata\Unknown Horizons\maps`
- macOS: `~/Library/Application Support/Godot/app_userdata/Unknown Horizons/maps`

## Display Name Resolution

For each map, display name is resolved as:

1. Manifest `name` if present and non-empty
2. Root node metadata key `MapName` from the map scene (if set)
3. Scene file basename (fallback)

This allows creators to control UI labels without renaming scene files.

## Default Selection

When opening New Game:

- `res://Assets/World/WorldDev2D.tscn` is preferred if present
- otherwise the first available valid map is selected

## Creator Checklist

- Add/update map scene (`World*.tscn` recommended for directory-scan compatibility).
- For bundled maps, prefer adding an entry to `res://Assets/World/maps_manifest.json` (recommended for deterministic exports).
- For community maps, add a `user://maps/maps_manifest.json` entry or place scene in `user://maps`.
- Optional: set root node metadata `MapName` for a custom display label.
