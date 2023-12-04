## Setup
### How do I install the datapack?
Follow the instructions in the following link: [[LINK]](https://github.com/CiscuLog/Survivor-s-Elegy/blob/main/HOW_TO_INSTALL.txt)


### Where can I find the resourcepack?
On the CurseForge download the resourcepack comes with the datapack download. Unzip the file.

On the Modrinth download the resourcepack is in the "Files" section of every version download page. Scroll a bit and you'll find it.


### Why is it not working when I type `siscu:config` or `survivors_elegy:config`?
You need to have cheats enabled on your world (singleplayer) or OP permissions on a server.

### How can I update between datapack versions?
In `%appdata%/.minecraft/saves/*world save*/datapacks` Remove the old version and replace it with the datapack with the new version. Make sure to also update your world to the minecraft version that's compatible with the datapack.


### How do I know if my datapack has been updated?
The version number can be found on the config menu. Type `siscu:config` and check the last lines.


### How do I uninstall the Datapack without corrupting my world save?
Follow the instructions in the following link: [[LINK]](https://github.com/CiscuLog/Survivor-s-Elegy/blob/main/HOW_TO_UNINSTALL.txt)


## Gameplay
### Why (generic question)?
* Make sure the minecraft version you're playing in is compatible with the datapack. Some features might not exist yet or make you unable to join the world

### Can I disable Withering/Phage/Rotting..?
Yes, some mechanics can be disabled on the config menu. Type `siscu:config` and disable them on their respective menus. Features that can be disabled are the following:
* Current Day Announcement
* Last Death Message
* Phage
* Rotting
* Withering

### Is there a way to unlock all recipes?
Not the recipes shown on the crafting table, but you can unlock the advancement entries.

Type `/advancement grant @s from minecraft:datapack_recipes/root`


### Why are copper armor textures broken?
The internal shader used to render the armor breaks when using other Shaders. Remove your Shaders.


### Why are thrown copper trident textures broken?
When using Optifine some textures might not get resolved correctly for the tridents. This isn't permanent and reloading the game should fix it.

## Compatibility
### Is the pack multiplayer friendly?
It is. Any issues feel free to report them on the [issue tracker](https://github.com/CiscuLog/Survivor-s-Elegy/issues)


### Is it compatible with CreepersCode/Terralith/Inferno..?
This datapack has been designed as a standalone product without regards for other datapacks. Some features might clash, so approach with caution.

For now: fully compatible with Terralith if it only modifies overworld worldgen. Partially compatible with TCC. Incompatible with Inferno, unless you manually remove the worldgen files of one of the datapacks.