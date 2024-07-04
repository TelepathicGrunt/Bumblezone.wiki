## Compatibility between Bumblezone and other mods in 1.21! 🤝

<details>
<summary><b>🟠🏃‍♀️🔵 Dimension teleportation compatibility with other mods:</b></summary><blockquote>
<details>
<summary><b>Neoforge/Forge mods:</b></summary><blockquote>

- [Mekanism](https://www.curseforge.com/minecraft/mc-mods/mekanism)'s Meka Tool with Teleporting Module will teleport players to Bumblezone if used on Beehive/Bee Nest block.

- [Xtra Arrows](https://www.curseforge.com/minecraft/mc-mods/xtra-arrows)'s Ender Arrow variants when shot at Beehive/Bee Nest block or tagged entity

</blockquote></details>

<details>
<summary><b>Fabric/Quilt mods:</b></summary><blockquote>

- [Xtra Arrows](https://www.curseforge.com/minecraft/mc-mods/xtra-arrows)'s Ender Arrow variants when shot at Beehive/Bee Nest block or tagged entity

</blockquote></details>

<details>
<summary><b>These mod compat behavior are controlled by the following tags which you can configure to work with more mod's items or projectiles:</b></summary><blockquote>

- [the_bumblezone:dimension_teleportation/teleport_projectiles](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/dimension_teleportation/teleport_projectiles.json) - Entity tag

- [the_bumblezone:dimension_teleportation/target_entity_hit_by_teleport_projectile_anywhere](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/dimension_teleportation/target_entity_hit_by_teleport_projectile_anywhere.json) - Entity tag

- [the_bumblezone:dimension_teleportation/target_entity_hit_by_teleport_projectile_high](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/dimension_teleportation/target_entity_hit_by_teleport_projectile_high.json) - Entity tag
 
- [the_bumblezone:dimension_teleportation/target_entity_hit_by_teleport_projectile_low](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/dimension_teleportation/target_entity_hit_by_teleport_projectile_low.json) - Entity tag
 
- [the_bumblezone:dimension_teleportation/target_armor_hit_by_teleport_projectile](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/item/dimension_teleportation/target_armor_hit_by_teleport_projectile.json) - Item tag
 
- [the_bumblezone:dimension_teleportation/target_with_held_item_hit_by_teleport_projectile](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/item/dimension_teleportation/target_with_held_item_hit_by_teleport_projectile.json) - Item tag

- [the_bumblezone:dimension_teleportation/item_right_clicked_beehive](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/item/dimension_teleportation/item_right_clicked_beehive.json) - Item tag
  
- [the_bumblezone:dimension_teleportation/item_right_clicked_beehive_crouching](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/item/dimension_teleportation/item_right_clicked_beehive_crouching.json) - Item tag
 
- [the_bumblezone:dimension_teleportation/do_item_right_click_check_earlier](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/item/dimension_teleportation/do_item_right_click_check_earlier.json) - Item tag

- [the_bumblezone:dimension_teleportation/item_special_dedicated_compat](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/item/dimension_teleportation/item_special_dedicated_compat.json) - Item tag

- [the_bumblezone:dimension_teleportation/any_item_right_clicked_beehive_with_enchant](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/enchantment/dimension_teleportation/any_item_right_clicked_beehive_with_enchant.json) - Enchantment tag
  
- [the_bumblezone:dimension_teleportation/any_item_right_clicked_beehive_with_enchant_crouching](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/enchantment/dimension_teleportation/any_item_right_clicked_beehive_with_enchant_crouching.json) - Enchantment tag
  
- [the_bumblezone:dimension_teleportation/enchant_special_dedicated_compat](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/enchantment/dimension_teleportation/enchant_special_dedicated_compat.json) - Enchantment tag
</blockquote></details>
</blockquote></details>










<details>
<summary><b>🌸 Plants that Pollen Puff can spawn when hitting certain modded mobs:</b></summary><blockquote>



- The compat can be found in this folder. I organized it where the mob's mod to target for Pollen Puff compat is file name. Click file to see what entities are compatible and what plants they can spawn when hit with Pollen Puff! There's too many mods to list out here so take a look!

  - [https://github.com/TelepathicGrunt/Bumblezone/tree/1.21-Arch/common/src/main/resources/data/the_bumblezone/bz_pollen_puff_entity_flowers](https://github.com/TelepathicGrunt/Bumblezone/tree/1.21-Arch/common/src/main/resources/data/the_bumblezone/bz_pollen_puff_entity_flowers)
</blockquote></details>











<details>
<summary><b>🐞 Modded mobs that can spawn in the Hanging Garden structure in the dimension:</b></summary><blockquote>

- Hanging Garden will also spawn some extra bug mobs from other mods! Such as butterflies, snails, fireflies, or other small cute bug.

- This is controlled by a entity tag called 
[the_bumblezone:hanging_gardens/initial_spawn_entities](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/hanging_garden/initial_spawn_entities.json) where you can see the currently supported mobs that can spawn in the structure along with bees. You can use datapack to add more mobs to this tag.
</blockquote></details>











<details>
<summary><b>⛓️ Modded mobs spawners that can appear rarely in some structures in the dimension:</b></summary><blockquote>

- Some of Bumblezone's structures has mob spawners that typically are Spider or Cave Spider spawners. However, with certain mods on, a small number of these spawners may become spawners for the other mod's mobs! To see what mods and mobs these few randomly chosen spawners can become, see the entity tags below! The name of the files is used for what structure can have those modded mob spawners.

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/battle_cubes_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/battle_cubes_rare_spawner_type.json)

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/pollinated_stream_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/pollinated_stream_rare_spawner_type.json)

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/cell_maze_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/cell_maze_rare_spawner_type.json)

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/battle_cubes_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/battle_cubes_rare_spawner_type.json)

</blockquote></details>











<details>
<summary><b>🧥 Modded armor, Curios, and Trinkets that boosts Bee Armor's effects:</b></summary><blockquote>

- There are 4 pieces of bee armor in Bumblezone. These are:
  - Stingless Bee Helmet
  - Bumblebee Chestplate
  - Honeybee Leggings
  - Carpenter Bee Boots

- These armor each have their own abilities such as flight, mining below blocks, decreasing duration of certain negative effects, and highlighting bees. Putting on more of these armor at once will strengthen the abilities to make them faster, longer, or more powerful. But some modded bee-themed armors, curios, and trinkets also will count towards improving the abilities of Bumblezone's armor! These ability-enchaning items are defined in this item tag: [the_bumblezone:bee_armors/bz_armor_ability_enhancing_wearables](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/item/bee_armors/bz_armor_ability_enhancing_wearables.json)

-  Search `$the_bumblezone:bee_armors/bz_armor_ability_enhancing_wearables` in <a href="https://www.curseforge.com/minecraft/mc-mods/jei">JEI</a> and <a href="https://www.curseforge.com/minecraft/mc-mods/roughly-enough-items">REI</a> to see all bee wearables that can boost Bumblezone's bee armor's abilities in-game! <a href="https://www.curseforge.com/minecraft/mc-mods/emi">EMI</a> search requires `#the_bumblezone:bee_armors/bz_armor_ability_enhancing_wearables`

</details>










<details>
<summary><b>General Neoforge mod compats:</b></summary><blockquote>
<details>
<summary><b> <a href="https://www.curseforge.com/minecraft/mc-mods/jei">JEI</a>, <a href="https://www.curseforge.com/minecraft/mc-mods/roughly-enough-items">REI</a>, and <a href="https://www.curseforge.com/minecraft/mc-mods/emi">EMI</a></b></summary><blockquote>

- All of Bumblezone’s blocks, items, and fluids have an info page about them in both recipe viewer mods. Can see details of Bumblezone’s stuff while in-game!

- Bee Queen trades are visible in both recipe viewers mods! Left click on an item to see what trades gives that item. Right click on an item to see what rewards a trade will give you in exchange for the item. If you right click on the Bee Queen Spawn Egg, you can see all the Bee Queen trades!
</blockquote></details>

<details>
<summary><b>SlimyBoyos - <a href="https://www.curseforge.com/minecraft/mc-mods/slimyboyos">https://www.curseforge.com/minecraft/mc-mods/slimyboyos</a></b></summary><blockquote>

- Honey Slime will now pickup and hold an item until death!
</blockquote></details>

<details>
<summary><b>Friends and Foes - <a href="https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-forge">https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-forge</a></b></summary><blockquote>

- Bumblezone items will now appear in Friends and Foes's Beekeeper Villager's trades! This can be turned off in Bumblezone's mod compat config.
</blockquote></details>

</blockquote></details>











<details>
<summary><b>General Fabric/Quilt mod compats:</b></summary><blockquote>
<details>
<summary><b> <a href="https://www.curseforge.com/minecraft/mc-mods/jei">JEI</a>, <a href="https://www.curseforge.com/minecraft/mc-mods/roughly-enough-items">REI</a>, and <a href="https://www.curseforge.com/minecraft/mc-mods/emi">EMI</a></b></summary><blockquote>

- All of Bumblezone’s blocks, items, and fluids have an info page about them in both recipe viewer mods. Can see details of Bumblezone’s stuff while in-game!

- Bee Queen trades are visible in both recipe viewers mods! Left click on an item to see what trades gives that item. Right click on an item to see what rewards a trade will give you in exchange for the item. If you right click on the Bee Queen Spawn Egg, you can see all the Bee Queen trades!
</blockquote></details>

<details>
<summary><b>SlimyBoyos - <a href="https://www.curseforge.com/minecraft/mc-mods/slimyboyos">https://www.curseforge.com/minecraft/mc-mods/slimyboyos</a></b></summary><blockquote>

- Honey Slime will now pickup and hold an item until death!
</blockquote></details>

<details>
<summary><b>Eating Animation - <a href="https://www.curseforge.com/minecraft/mc-mods/eating-animation-fabric">https://www.curseforge.com/minecraft/mc-mods/eating-animation-fabric</a></b></summary><blockquote>

<br/>
- They added support for when eating Bumblezone items!
</blockquote></details>

<details>
<summary><b>Friends and Foes - <a href="https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-quilt">https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-quilt</a></b></summary><blockquote>

- Bumblezone items will now appear in Friends and Foes's Beekeeper Villager's trades! This can be turned off in Bumblezone's mod compat config.
</blockquote></details>

</blockquote></details>
