# Overview

Configuration is saved in

- Windows: `%AppData%\Godot\app_userdata\Unknown Horizons`
- MacOS: `~/Library/Application Support/Godot/Unknown Horizons`
- Linux: `~/.local/share/godot/Unknown Horizons`

More info: https://docs.godotengine.org/de/stable/tutorials/io/data_paths.html

## Project structure

`Assets/Audio` contains all audio assets only. They are all invoked via the `Audio` singleton.

`Assets/Player` contains scenes/scripts dedicated specifically to the player (camera/HUD setup, input controls).

`Assets/UI` contains all UI assets and belonging scenes/scripts (theme, controls, menus).

`Assets/World` contains everything taking place on the actual map - units, buildings, GridMap assets (+ map scenes and global (singleton) classes).

`External` contains content not originally made for UH. Currently this only applies to fonts.

Most of the original assets have been imported to the Godot version.

Each entity in the world is supposed to inherit from `WorldThing`.
Units inherit from `Unit` > `WorldThing`.
Buildings inherit from `Building` > `WorldThing`.

Buildings can be rotated by 4 angles, units by 8.

Most (if not all) existing entities from the original UH have got equivalent classes in Godot already with basic behavior or animations (to be able to place them on the map and look nice), but are not interactable as of now.

## Current buildings

<https://unknown-horizons.readthedocs.io/en/latest/buildings.html>