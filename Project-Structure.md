The project currently is structured as follows:
**Assets/Audio** contains all audio assets only. They are all invoked via the Audio singleton.
**Assets/Player** contains scenes/scripts dedicated specifically to the player (camera/HUD setup, input controls).
**Assets/UI** contains all UI assets and belonging scenes/scripts (theme, controls, menus).
**Assets/World** contains everything taking place on the actual map - units, buildings, GridMap assets (+ map scenes and global (singleton) classes).

Most of the original assets have been imported to the Godot version.

Each entity in the world is supposed to inherit from WorldThing.
Units inherit from Unit > WorldThing.
Buildings inherit from Building > WorldThing.

Buildings can be rotated by 4 angles, units by 8.

All existing entities from the original UH have got equivalent classes in Godot already with basic behaviour or animations (to be able to place them on the map and look nice), but are not interactable as of now.

It would be useful to have the original UH alongside, so you could start by adding simple features that are missing in Godot and going on larger tasks from there once getting more confident with the project.