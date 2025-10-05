Rotting is a natural process that all zombie-like entities experience. Those entities will rot over time, eventually turning into skeletons.The rotten skeleton will have the same equipment and traits from the previous entity, except from its UUID and other minor tags.

Rotting entities include: drowneds, husks, zoglins, zombies, zombie horses, zombie villagers, zombified piglins and zombified wolves.

## Rotting Time
The default time for an entity to rot since spawn is 15 minutes minus a random amount between 0 and 10. This can be configured by accessing the config panel typing `/function siscu:config` or directly `/function siscu:rotting`

Rotting is halted while the entity is standing on a honeycomb block.

## Rotting differences
Not all entities that rot will turn into normal skeletons. Only Drowneds and Zombies will turn into regular skeletons, while other entities will be treated differently.

### Husks
Husks will turn into regular Skeletons with Husk robes. Those skeletons won't burn under sunlight.

### Zombie Villagers
Zombie Villagers will turn into regular skeletons with long, villager-like skulls. Since that skulls are worn by the skeleton and count as a hat, they won't burn under sunlight. There's an individual skull for each villager profession.

A zombie villager that's being cured will halt its rotting process.

### Zombified Piglins
Zombified Piglins will turn into regular skeletons with wide, piglin-like skulls. Since that skulls are worn by the skeleton and count as a hat, they won't burn under sunlight. If the zombified piglin is wearing a helmet at the moment of the transformation, a special skull with the helmet texture will be worn by the new skeleton. This only happens if the piglin is wearing golden, chainmail or netherite helmets.

### Zombie Horses
Zombie Horses will turn into skeleton horses. A zombie horse will not rot if they had the [wax horse armor](https://github.com/CiscuLog/Survivor-s-Elegy/wiki/Wax-Horse-Armor) on when they got zombified.

### Zoglins
Zoglins will just die when they rot completely, since there's no equivalent skeleton-like entity for them.

### Zombified Wolves, Cats, Chickens, Cows, Frogs, Pigs
Zombified mobs will turn into their Skeleton variants. Those will keep their owner and traits, and will only suffer a reskin. They won't burn on sunlight.