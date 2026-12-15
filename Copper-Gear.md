Copper Gear has gained some properties. The textures of copper items have been redesigned to feature a different copper color. Worn Armor has been retextured to look more scrap-like.

## Oxidization
Copper gear will oxidize over time when worn on the hand or any armor slot. Each item will go through the 4 stages of oxidization, each stage lasting around 25 minutes on tools, and 50 on armor.

Each item will check the oxidization levels of the rest of the armor items and the held item when trying to oxidize. If there are copper items with lower oxidization levels, it won't oxidize.

Oxidation will be halted if the entity wearing the copper gear is standing on a honeycomb block. On the other hand, oxidation will be 5 times faster if the entity wearing it is underwater or standing in rain.

This feature is purely cosmetic, and doesn't change any significant characteristics of the item.

Custom items can integrate into the Oxidisation progress by following the following [data format](https://github.com/CiscuLog/Survivor-s-Elegy/tree/main/addon_examples/oxidisable_items/data/addon/loot_table).

## Electrical Discharges
Copper armor can store electrical charges on them to be released when an entity hits the player to hurt the attacker.

When crafting a copper armor, it will be completely discharged. If the player is wearing the armor under a thunderstorm, every lightning that strikes 128 blocks around it will add 3 charges to every copper armor piece. When the armor charges up, it will perform an area attack damaging 4 hp to all entities in a 5 block radius. A copper armor piece can hold up to 512 charges.

If a player gets hurt by an entity while wearing a charged copper armor, the armor will damage the attacker dealing [copper discharge damage](https://github.com/CiscuLog/Survivor-s-Elegy/blob/main/Datapack_Survivors_Elegy/data/siscu/damage_type/copper_discharge.json), and a single charge from the full equipment will be spent. Not all entities can be [targeted](https://github.com/CiscuLog/Survivor-s-Elegy/blob/main/Datapack_Survivors_Elegy/data/siscu/tags/entity_type/dischargeable_entities.json) or [damaged](https://github.com/CiscuLog/Survivor-s-Elegy/blob/main/Datapack_Survivors_Elegy/data/siscu/tags/entity_type/discharge_immune.json) by a discharge. The charges will start depleting from boots first, following leggings, armor and helmet. If one piece of armor is missing, it will skip that item and spend a charge from the next on the list.

The damage dealt to the entity depends on the gear the target is wearing. It will just deal the damage that comes first, in this order:
* Gold will deal 1 HP of damage
* Iron will deal 2 HP of damage
* Netherite will deal 5 HP of damage
* In any other case, a discharge will deal 3 HP of damage

It doesn't matter how far the attacking entity is, the charge will always reach and damage it. For instance, being shot by a skeleton will shock the skeleton, not the arrow, and the same applies with ranged attacks like llama spit, fireballs, etc. When discharging, a trail of electric sparks and blue flame fire between the player and the attacker will visualize which entity has received the discharge.

## Advancements
"Shocking Encounter" will be granted for getting attacked while wearing a piece of charged copper armor