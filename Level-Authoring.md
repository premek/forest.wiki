## Prerequisities
* GitHub account
* git client installed
* [Tiled](http://www.mapeditor.org/) installed 

## Contributing
* Fork this repository on GitHub
* Clone your fork it to your computer
* Make your changes or new levels (see below)
* `commit` and `pull`
* Make **Pull request** on Github 

## Level Editing
* Source .TMX files for levels are at `resources/tiled`
* Open a TMX file in Tiled and make your changes
* **Save** (or "save as") the modified TMX
* **Export** .LUA file to `src/map` folder
* Edit or create a file in `src/level/` folder and set a `mapfile` pointing to the .LUA export from previous step
* Edit `levels` table in `src/main.lua` file if you need to add a new .LUA file or change order. This points to the files in `src/level` from previous step.
* Graphics are currently made in Aseprite
 * Eource (.ASE) files are in `resources` folder 
 * Exported PNGs (used in Tiled and in game) are in `src/img`

## Rules for creating levels 
* One layer (ground) with `collidable` property set to `true`
 * No interaction except collisions with tiles in this layer
* Optional background (sky) and foreground layers
 * No interaction at all
* Objects layer
 * For player, collectible item, action items, ...
 * Object layer called `objects`
 * `collidable = true`

### Possible objects:
For name and type see objects tab.
These may change. It would be the best if you copy a level you like and modify it.

* type = `char`
 * name = `shaman`
 * name = `flappyflap`
 * name = `snake`
 * (Property) `controlled  = true` - set this character to be controlled by player on the beginning
* type = `collect`
 * name = `key`
* type = `action`
 * name = `door`
 * name = `finish`
 * name = `lava`
* type = `move`




