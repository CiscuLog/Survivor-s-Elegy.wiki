Cauldron Broth Cooking is a mechanic that allows creating custom foods with different saturation, satiation and potion effects. It can produce the best food items in the game.

## Activation
Broth is cooked in a Cauldron that has the cooking functionality enabled. This is done interacting with the cauldron while holding a [Ladle](https://github.com/CiscuLog/Survivor-s-Elegy/wiki/Ladle), which will be placed inside the cauldron to signify the feature is ready to be used.

Interacting with the cauldron with an item that cannot be added will move the ladle around, stirring the cauldron.

## Cooking
The Cauldron must **always be interacted from the top** in order to interact with the cooking mechanics. Interacting from the side or bottom will result into interacting with the cauldron itself using regular vanilla mechanics, which might mess up the broth inside it.
### Water Level
Water can be added to the cauldron either using regular vanilla means or through the top of the cauldron. A cooking cauldron can contain up to 3 water levels. The higher the water level, the more food it can be added to the broth.

### Temperature
A broth needs to simmer in order to be cooked. For this the cauldron must be placed in a location where it gets heated from external factors. The more heat, the faster a broth will be cooked
There are 3 levels of heating conditions:
* Low heating. Cauldron directly on top of torches, cauldron in the nether or cauldron on open sky in a desert during daytime. Takes a broth 01:40 minutes to be ready.
* Medium heating. Cauldron directly on top of magma block, fire, soul torches, lit furnaces, lit smokers or lit campfires. Takes a broth 50 seconds to be ready.
* Strong heating. Cauldron directly on top of lava, lava cauldrons, soul fire, lit blast furnaces or lit soul campfires. Takes a broth 25 seconds to be ready.

All those heating requirements stack, meaning an environmental factor of low heating will get added to conditions of medium or strong heating. This effectively means the shortest a broth can take to be ready is 20 seconds.

The broth starts at a temperature of 0º when empty, and increases in relation to the heating conditions until it reaches 100º. If it's medium heated, it can rise up to 125º, and 150º if it's heated strongly.

When a broth surpasses 100º it's considered ready for consumption, and will display some bubble particles on the surface of the water as it simmers.

Adding ingredients to the broth or filling up the cauldron will half the cauldron's temperature. A broth can heat up even if it has no ingredients in it and is just water.

**Stirring** has a low chance of increasing the broth temperature by 1 on every click. Therefore, stirring can be used to heat up the broth faster.

### Ingredients
Adding an ingredient to the broth will add the item's food properties of satiation and saturation to the cauldron. A cauldron is only able to hold a total of 14 satiation and 25 saturation points per water level.

Adding an ingredient to the cauldron will tint the water with a brownish color. When the broth is ready, the broth will have a vivid orange color.

Adding an ingredient will also half the broth temperature.
#### Special ingredients
* Any food with inherent status effects will transfer those to the broth. Example: rotten flesh, spider eyes, golden apples
* Honey Bottles will remove poison effects in the broth
* Chorus Fruit will add teleportation properties to the broth

Effects added by food ingredients will extend the existing effects in the broth.

### Scooping
A broth can be scooped using a bowl, glass bottle or bucket. Scooping using a bowl or glass bottle will decrease a single water level from the cauldron and take the proportional amount of the broth's properties. 

Scoping using a bucket will take the entire cauldron's contents. The resulting food can be eaten and will take 10 seconds to consume. This superfood is able to contain full potion effects, 42 satiation points and 77 saturation points.

A broth can only be scooped if it has a minimum of satiation. Attempting to scoop a broth with near to zero benefits will not work.

### Potion Effects
A potion effect can be diluted into the broth and pass its properties to the scooped item. For this, the player must use a regular vanilla potion. Adding a potion to the cauldron will increase a single water level. Therefore, a potion can only be added if there is already water in the cauldron, but is not full. 

Multiple potion effects can be added, and all will be transfered to the finished product. However, all potions will be added separately, meaning they won't extend the duration or potency of existing effects. Potions won't interfere with the effects added by food ingredients either.

A cauldron that has a potion effect will display generic potion particles emanating from the broth, the same color as the water. Those can be deactivated by adding a phantom membrane to the broth.

Adding a milk bucket to the broth will clear it from the potion effects, and the broth level will increase. If the cauldron is full, the milk bucket won't be added.

The scooped broth will not have the full potion effect, but the proportional division of the potion effect's duration in relation to the water level. For example: scooping a broth that contains a potion that lasts 3:00 minutes on a cauldron with 3 water levels will return a broth with a potion effect that lasts 01:00 minutes (03:00 / 3), and the cauldron will retain 02:00 minutes of potion effect (03:00 - 01:00). Re-filling the cauldron with water and scooping it again will return a broth with 00:40 minutes of potion effect (02:00 / 3), and the cauldron will retain 01:20 minutes of duration (02:00 - 00:40).

### Cleaning
Every time the player scoops up, the cauldron will become stained. Every 10 scoops, the stains amount will increase. 

It has 3 stages, stains starting from the bottom of the cauldron until they overflow from it.

Stains don't effect the broth in any way, as they're just a cosmetic factor. They can be cleaned up using a **Wet Sponge** when the cauldron is empty. The last stage can be cleaned whenever.

A **Debug Stick** can be used on the interaction to change the stain amount.

### Special behaviors
- Broths with both the Weakness and Absorption effects can be used to cure a player from [Phage](https://github.com/CiscuLog/Survivor-s-Elegy/wiki/Phage)

## Breaking
Breaking a broth cauldron will make the broth disappear. It will always drop the Ladle.

If the cauldron has water in it, breaking it will interact with the block below by:
* Extinguishing Fire blocks, Campfires and Soul Campfires
* Turning lava into obsidian
* Turning Lava Cauldrons into obsidian and dropping the cauldron
* Turning Magma Blocks into Netherrack
* Breaking Torches


## Advancements
The advancement "Cooking Pot" will be granted by placing down a Ladle or interacting with a Broth Cauldron

The advancement "A Warm Meal" will be granted for scooping a broth serving

The advancement "Witch!" will be granted for dilluting a potion in a broth

The advancement "Escapism" will be granted for eating a broth with teleporting properties

The advancement "Medicinal Stew" will be granted for being cured of Phage from a stew

The advancement "Scrub Scrub Scrub" will be granted for cleaning a dirty cauldron using a wet sponge