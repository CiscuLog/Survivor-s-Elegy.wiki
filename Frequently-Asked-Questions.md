## Menu
* [Setup](https://github.com/CiscuLog/Survivor-s-Elegy/wiki/Frequently-Asked-Questions#setup)
    * [How to install the datapack](#howto-install)
    * [Where to find the resourcepack](#resource-pack)
    * [Update between versions](#update)
    * [How to uninstall the datapack](#uninstall)
* [Gameplay](https://github.com/CiscuLog/Survivor-s-Elegy/wiki/Frequently-Asked-Questions#gameplay)
    * [How to disable features](#disable-features)
    * [Unlocking recipes](#unlock-recipes)
    * [Unattainable enchantments](#enchantments)
* [Compatibility](https://github.com/CiscuLog/Survivor-s-Elegy/wiki/Frequently-Asked-Questions#compatibility)

## Setup
### 📥 How do I install the datapack? <a name="howto-install"> </a>
Follow the instructions in the following link: [[LINK]](https://github.com/CiscuLog/Survivor-s-Elegy/blob/main/HOW_TO_INSTALL.txt)


### 🎨 Where can I find the resourcepack? <a name="resource-pack"> </a>
On the Modrinth download the resourcepack is in the "Files" section of every version download page.

On the CurseForge download (discontinued) the resourcepack comes with the datapack download. Unzip the file.


### ⛔ Why is it not working when I type `survivors_elegy:config` or `siscu:config`?
You need to have cheats enabled on your world (singleplayer) or operator permissions on a server.

To enable them on already existing worlds, open to LAN with cheats on. After configuring the pack, you can disable cheats by leaving the world and entering again.


### ⏫ How can I update between datapack versions? <a name="update"> </a>
In `%appdata%/.minecraft/saves/*world save*/datapacks` Remove the old version and replace it with the datapack with the new version. Make sure to also update your world to the minecraft version that's compatible with the datapack.


### ❓ How do I know if my datapack has been updated?
The version number can be found on the config menu. Type `survivors_elegy:config` and check the [ABOUT] menu. Both datapack versions and resourcepack versions are going to show up. If it's still the same, do `/reload` and check again. If nothing changes, open an [issue](https://github.com/CiscuLog/Survivor-s-Elegy/issues) or request for help in the [discord server](https://discord.gg/AQBdJTr).


### 🗑 How do I uninstall the Datapack without corrupting my world save? <a name="uninstall"> </a>
Follow the instructions in the following link: [[LINK]](https://github.com/CiscuLog/Survivor-s-Elegy/blob/main/HOW_TO_UNINSTALL.txt)


## Gameplay
### ❓ Why (generic thing) doesn't work?
* Make sure the minecraft version you're playing in is compatible with the datapack. Some features might not exist yet or make you unable to join the world.


### ⚙ Can I disable Withering/Phage/Rotting..? <a name="disable-features"> </a>
Yes, some mechanics can be disabled on the config menu. Type `survivors_elegy:config` and disable them on their respective menus. Features that can be disabled are the following:
* Current Day Announcement
* Fishing new items
* Last Death Message
* Phage
* Rotting
* Villager trade nerfs
* Withering

### 🔓 Is there a way to unlock all recipes? <a name="unlock-recipes"> </a>
As you would unlock all recipes, use the command `/recipe give @s *`.

### 😟 I cannot get an advancement in the "Survivor's Elegy tab"!
Don't worry, some invisible advancements only serve as connectors to organize the tab and can't be obtained.

### 🔨 (Item) from old version is not working correctly!
Some items get updated between versions and require certain situations to properly update. Try holding them on your mainhand, clicking them in the inventory or wearing them if they're an armor piece.

(Warning, items from minecraft versions previous to 1.20 might not get updated correctly at all)

### 🔮 I got an enchantment that says it's unattainable! <a name="enchantments"> </a>
Some custom enchanmtents exist to aid on entity behavior and other triggers. The pack has made sure those cannot be attained via vanilla means. Therefore, the acquisition of that enchantment is probably result of an overlooked enchantment filter in a third-party datapack.

Open an issue in GitHub or post it in Discord, making sure to write down all the relevant information in order to locate the origin of the problem.

### 👴 I have a legacy item in my world. Is this a problem?
Probably not. If a feature has been removed, because datapacks lack systems for removing old items, they might persist in old worlds where the player acquired them.

Some old features might keep their behaviors for several versions since their acquisition path removals. This is for players to keep those features and reach the end of their use organically, easing the transition until their complete termination.


## Compatibility <a name="compatibility"> </a>
### 👪 Is the pack multiplayer friendly?
Yes. Every feature has been designed to work on both servers and singleplayer worlds. While any server host will do, it's greatly recommended to run this datapack in a vanilla server. Feel free to report any issues on the [issue tracker](https://github.com/CiscuLog/Survivor-s-Elegy/issues).

### 🔙 Can you port the datapack to X version?
No. The datapack is always being developed in the latest released Minecraft version. Some features are possible due to the additions made in the game in recent versions, making backports impossible.

The datapack will evolve alongside the game, never looking back on old versions.

### 🤝 Is it compatible with Myriad/Terralith/Inferno..?
This datapack was originally designed as a standalone product without regards for other datapacks. It has slowly shifted towards compatibility with other projects following [**Smithed conventions**](https://docs.smithed.dev/conventions/), but some of the oldest features are invasive and claim ownership of several aspects of the game.

This project will be incompatible with packs that intend to replace, modify or claim ownership of:
- Nether dimension generation (noise settings and biomes).
- Nether fortresses.
- "Nether Complexes" structure set.
- Loot tables for: Drowned, frog, hoglin, husk, parched, skeleton, stray, wither_skeleton or zoglin.

Most of these incompatibilities will result on a race condition, where only one pack (the last one to be loaded) will claim ownership of the feature.

For example: 
- **Terralith**: Fully compatible if it only modifies overworld worldgen. 
- **Myriad/TCC**: Compatible, could contain conflicting gameplay. 
- **Incendium**: Incompatible.

Since SE 1.0.10 , the fishing system is also compatible with datapacks that change the vanilla fishing loot tables. SE's fishing module will disengage itself if it detects reeled fish items with custom data.
