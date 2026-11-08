## Compatibility between Bumblezone and other mods in 1.21 and newer! 🤝

<details>
<summary><b>🟠🏃‍♀️🔵 Dimension teleportation compatibility with other mods:</b></summary><blockquote>
<details>
<summary><b>Neoforge/Forge mods:</b></summary><blockquote>

- [Ars Nouveau](https://www.curseforge.com/minecraft/mc-mods/ars-nouveau) when using a spell with **Blink**. **Projectile + Blink** will work on a Beehive/Bee Nest block. **Orbit + Sensitive + Blink** will work. **Touch + Blink** will work if crouch clicking Beehive/Bee Nest. **Underfoot + Blink** will also work if standing on Beehive/Bee Nest. The projectiles are controlled by [the_bumblezone:dimension_teleportation/teleport_projectiles](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/dimension_teleportation/teleport_projectiles.json) entity type tag. Touch and Underfoot are controlled by [the_bumblezone:dimension_teleportation/item_right_clicked_beehive](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/item/dimension_teleportation/item_right_clicked_beehive.json) item tag only if player is holding the tagged spell books.

- [Mekanism](https://www.curseforge.com/minecraft/mc-mods/mekanism)'s Meka Tool with Teleporting Module will teleport players to Bumblezone if used on Beehive/Bee Nest block.

- [Xtra Arrows](https://www.curseforge.com/minecraft/mc-mods/xtra-arrows)'s Ender Arrow variants when shot at Beehive/Bee Nest block or tagged entity

- [Bosses of Mass Destruction](https://www.curseforge.com/minecraft/mc-mods/bosses-of-mass-destruction-forge)'s Earthdiver Spear when right clicking Beehive/Bee Nest block or tagged entity. Their Charged Ender Pearl also works when thrown at Beehive/Bee Nest block or tagged entity.

- [Mutant Monsters](https://www.curseforge.com/minecraft/mc-mods/mutant-monsters)'s Endersoul Hands when crouch right clicking Beehive/Bee Nest block or tagged entity.

</blockquote></details>

<details>
<summary><b>Fabric/Quilt mods:</b></summary><blockquote>

- [Xtra Arrows](https://www.curseforge.com/minecraft/mc-mods/xtra-arrows)'s Ender Arrow variants when shot at Beehive/Bee Nest block or tagged entity

- [Bosses of Mass Destruction](https://www.curseforge.com/minecraft/mc-mods/bosses-of-mass-destruction)'s Earthdiver Spear when right clicking Beehive/Bee Nest block or tagged entity. Their Charged Ender Pearl also works when thrown at Beehive/Bee Nest block or tagged entity.

- [Mutant Monsters](https://www.curseforge.com/minecraft/mc-mods/mutant-monsters)'s Endersoul Hands when crouch right clicking Beehive/Bee Nest block or tagged entity.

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

- Some of Bumblezone's structures has mob spawners that typically are Spider or Cave Spider spawners. Sometimes has Silverfish or Endermite spawners too. However, with certain mods on, a small number of these spawners may become spawners for the other mod's mobs! To see what mods and mobs these few randomly chosen spawners can become, see the entity tags below! The name of the files is used for what structure can have those modded mob spawners.

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/battle_cubes_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/battle_cubes_rare_spawner_type.json)

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/pollinated_stream_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/pollinated_stream_rare_spawner_type.json)

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/cell_maze_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/cell_maze_rare_spawner_type.json)

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/battle_cubes_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/battle_cubes_rare_spawner_type.json)

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/mite_fortress_rift_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/mite_fortress_rift_rare_spawner_type.json)

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/mite_fortress_spike_ball_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/structure_spawner_mobs/mite_fortress_spike_ball_rare_spawner_type.json)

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
<summary><b>Productive Bees - <a href="https://www.curseforge.com/minecraft/mc-mods/productivebees">https://www.curseforge.com/minecraft/mc-mods/productivebees</a></b></summary><blockquote>

- Enderpearls thrown at their hive blocks or their Expansion Boxes attached to a hive will now teleport you to The Bumblezone!

- Enderpearls hitting top hitbox portion of players/mobs wearing Productive Bees's Bee Nest Helmets will teleport players to Bumblezone dimension! Works with Armor Stands too!

- Productive Bees's bees will also rarely spawn in The Bumblezone dimension from regular spawning or from Honeycomb Brood Blocks in the dimension. All of their types of bees (specified in Bumblezone config file) have equal chances of spawning.

- Productive Bees' Honey Treat item has a 40% chance of removing the Wrath of the Hive effect from you when you feed the treats to bees unlike the Honey Bottle's 30% chance. The treat will also heal bees a lot more too!

- The Honey Treat can also be fed to Honeycomb Brood Blocks to grow the larva! In fact, there's a 20% chance the larva may grow two stages at a time instead of 1 when fed this item.

- Productive Bees's many Honeycomb variants will spawn in The Bumblezone dimension!

- Some honeycomb variants can only spawn in Spider Infested Bee Dungeons.

- Bee Queen will trade for lots of Productive Bees's items.

- Using a Bee Cage with a bee inside on an Empty Honeycomb Brood Block will empty the item and turn the block into a filled Honeycomb Brood Block with a bee larva inside! Can be done by hand or dispenser. (Dispenser compat can be turned off in config for modpack automation balancing if needed)

- Adult Productive Bees with their stinger still attached will drop the stinger upon death. Can be turned off in config if desired. The item drop is controlled by this loot table: [the_bumblezone:entities/bee_stinger_drops](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/loot_table/entities/bee_stinger_drops.json)

<details>
<summary><b>Configuration options with Productive Bees compat</b></summary><blockquote>

- See Bumblezone's mod compat config file to configure what Productive Bees mob and combs can spawn naturally in Bumblezone!

- More fine-tuning compat options for the world generation side are now available by datapacking to change how comb veins spawn in Bumblezone. Here's the rundown:

  - Worldgen combs veins can be disabled by overriding this [the_bumblezone:productive_bees_combs](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/neoforge/src/main/resources/datapacks/productive_bees_compat/data/the_bumblezone/tags/worldgen/placed_feature/productive_bees_combs.json) PlacedFeature tag file, set replace to true, and remove the entry. 

  - You can change a comb's rarity and range in height that they spawn at by datapacking the files under [data/the_bumblezone/worldgen/placed_feature/productivebees/](https://github.com/TelepathicGrunt/Bumblezone/tree/1.21-Arch/neoforge/src/main/resources/datapacks/productive_bees_compat/data/the_bumblezone/worldgen/placed_feature/productivebees) folder. `minecraft:rarity_filter` state how rare it is to do a spawn attempt in the chunk which is calculated by 1/chance. Change of 3 is 1/3 which is one third chance of a chunk attempting to spawn comb vein. The height range is specified by `above_bottom` and `below_top`.  They work off of the bottom of the world and top of the world. So above bottom 50 and below top 100 means the comb can spawn between Y = 50 and Y = 155. `min_inclusive` final Y value must always be below `max_inclusive`'s final Y value.

  - The type of comb to spawn and how large the vein is can be controlled by datapacking the files under [data/the_bumblezone/worldgen/configured_feature/productivebees](https://github.com/TelepathicGrunt/Bumblezone/tree/1.21-Arch/neoforge/src/main/resources/datapacks/productive_bees_compat/data/the_bumblezone/worldgen/configured_feature/productivebees) folder. The state_nbt's type is the actual Productive Bee comb type to spawn.

 - All together, you can add more combs of your own by making a new ConfiguredFeature file with the type, a PlacedFeature file with the spawn rates and spawn height range, and then add the PlacedFeature to the [the_bumblezone:productive_bees_combs](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/neoforge/src/main/resources/datapacks/productive_bees_compat/data/the_bumblezone/tags/worldgen/placed_feature/productive_bees_combs.json) placedfeature tag file. Now the new combs will spawn in the dimension automatically!

</blockquote></details>

<br/>

</blockquote></details>

<details>
<summary><b>Potion of Bees - <a href="https://www.curseforge.com/minecraft/mc-mods/potion-of-bees">https://www.curseforge.com/minecraft/mc-mods/potion-of-bees</a></b></summary><blockquote>

- Bee potions can be used to revive Empty Honeycomb Brood Blocks into the living larva form! Can be done by hand or with dispensers.

- Splash will revive brood blocks in a 3x3x3 area. Lingering will revive brood blocks in a 7x7x7 area.
</blockquote></details>

<details>
<summary><b>SlimyBoyos - <a href="https://www.curseforge.com/minecraft/mc-mods/slimyboyos">https://www.curseforge.com/minecraft/mc-mods/slimyboyos</a></b></summary><blockquote>

- Honey Slime will now pickup and hold an item until death!
</blockquote></details>

<details>
<summary><b>Friends and Foes - <a href="https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-forge">https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-forge</a></b></summary><blockquote>

- Bumblezone items will now appear in Friends and Foes's Beekeeper Villager's trades! This can be turned off in Bumblezone's mod compat config.
</blockquote></details>

<details>
<summary><b>Create - <a href="https://www.curseforge.com/minecraft/mc-mods/create">https://www.curseforge.com/minecraft/mc-mods/create</a></b></summary><blockquote>

- Honey Fluid and Royal Jelly Fluid, when they touch Lava, will now spawn Create's Limestone block! This automatic compat can be disabled in config by turning off `allowCreateLimestoneForHoneyLavaCompat` config option.
</blockquote></details>

<details>
<summary><b>Forestry: CE - <a href="https://www.curseforge.com/minecraft/mc-mods/forestry-community-edition">https://www.curseforge.com/minecraft/mc-mods/forestry-community-edition</a></b></summary><blockquote>

- Spikes will appear throughout Bumblezone dimension! The spikes can contain various types of Honeystone and Wax blocks.

- Caves in Bumblezone Dimension will have lots of various types of Honeystone and sometimes have Chiseled Wax Bricks blocks on the cave surfaces.

- Forestry hive blocks can be used to enter Bumblezone

- Some Forestry logs and leaves will be in Hanging Gardens structure.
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

<details>
<summary><b>Create - <a href="https://www.curseforge.com/minecraft/mc-mods/create-fabric">https://www.curseforge.com/minecraft/mc-mods/create-fabric</a></b></summary><blockquote>

- Honey Fluid and Royal Jelly Fluid, when they touch Lava, will now spawn Create's Limestone block! This automatic compat can be disabled in config by turning off `allowCreateLimestoneForHoneyLavaCompat` config option.
</blockquote></details>

<details>
<summary><b>EnvironmentZ - <a href="https://www.curseforge.com/minecraft/mc-mods/environmentz">https://www.curseforge.com/minecraft/mc-mods/environmentz</a></b></summary><blockquote>

- By incorporating KrimZik's EnvironmentZ compat JSON file, Bumblezone dimension will now try to be around 96 degrees Fahrenheit!
</blockquote></details>

</blockquote></details>
