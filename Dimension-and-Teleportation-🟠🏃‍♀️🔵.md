# Entering and exiting Bumblezone dimension! 🟠🏃‍♀️🔵

- **You can enter the dimension by** throwing Enderpearl at a Bee Hive/Beenest or by being squished into a Bee Hive/Beenest by a Piston. Any vehicle or mount you are riding when Piston-pushed into a hive will also be teleported with you to the dimension! There are lots of options to configure this behavior in the config files including requiring a specific block under the Beehives/Bee Nests to work. 

- **You can exit the dimension by** digging below y = 0 or digging above y = 255 in the dimension! Also works with any entity and you can be riding any vehicle too. You will be held at the spot safely while the game loads the destination spot out of the dimension. The mod will try to put the mob or player back in the original spot and original dimension they were at when they attempted to enter the Bumblezone dimension. If a mob that originated in Bumblezone tries to exit, they will be placed at 0, 0 spot in Overworld so you can still find them.

![Picture showing how to enter The Bumblezone by a player throwing an Enderpearl at a Bee Nest](https://user-images.githubusercontent.com/40846040/211060520-b5ab8526-1134-4f74-bc64-3940079228e9.jpg)

- Dimension itself contains 8 biomes: Hive Wall, Hive Pillar, Sugar Water Floor, Crystal Canyon, Pollinated Fields, Pollinated Pillar, Floral Meadow, and Howling Constructs biomes. (Last two are 1.20+ only) Generally, Hive Wall Biome creates the flat walls of the dimension. Hive Pillar biome creates the large support columns that upholds the space. Sugar Water Floor takes up the rest of the space with low land and filled with Sugar Water. The other biomes such as Crystal Canyon, Pollinated Fields, Floral Meadow, and Howling Constructs can be found scattered throughout the dimension so start exploring!

- Spawns Bees at a high rate, Beehemoths rarely, and Honey Slime uncommonly too. Will also spawn Spiders, Cave Spiders, Endermen, and Phantoms at a very low rate (with Phantoms be rarest) and regular Slime if below y = 40 in a slime chunk. Floral Meadow will spawn Rootmins over time.

- Vanilla maps can record the terrain in this dimension too! Use maps for exploration!

- (1.20+) Fishing in this dimension for special Bumblezone-specific fishing loot!

- (1.20+) Snow Golems will melt in this dimension because beehives are usually roughly 95°F!

- (1.20+) You can use the `/bumblezone_teleport <entity>` op command to teleport living entities to and from Bumblezone dimension! The command will check if entity is not in Bumblezone and if not, teleport them to it. And if the entity is already in Bumblezone, will teleport them out. This is using the beehive teleporting mechanics behind the scenes. 

- **Mod Compat Bonus:** Enderpearls thrown at entities/Armor Stands wearing certain mod's Bee Nest/Beehive armor or thrown at mobs that have Bee Nests in their model can also teleport you into Bumblezone dimension! There's some compat with other mod's teleporting projectiles, teleporting enchantments, and teleporting item right click behaviors so check out the Mod Compat section on the sidebar for what mod teleportation methods is known to work to send you to Bumblezone! This behavior is controlled by the following tags which you can configure to work with more mod's items or projectiles:


[the_bumblezone:dimension_teleportation/teleport_projectiles](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/dimension_teleportation/teleport_projectiles.json) - Entity tag

  
[the_bumblezone:dimension_teleportation/target_entity_hit_by_teleport_projectile_anywhere](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/dimension_teleportation/target_entity_hit_by_teleport_projectile_anywhere.json) - Entity tag

 
[the_bumblezone:dimension_teleportation/target_entity_hit_by_teleport_projectile_high](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/dimension_teleportation/target_entity_hit_by_teleport_projectile_high.json) - Entity tag
 
[the_bumblezone:dimension_teleportation/target_entity_hit_by_teleport_projectile_low](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_type/dimension_teleportation/target_entity_hit_by_teleport_projectile_low.json) - Entity tag


[the_bumblezone:dimension_teleportation/target_armor_hit_by_teleport_projectile](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/item/dimension_teleportation/target_armor_hit_by_teleport_projectile.json) - Item tag


[the_bumblezone:dimension_teleportation/target_with_held_item_hit_by_teleport_projectile](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/item/dimension_teleportation/target_with_held_item_hit_by_teleport_projectile.json) - Item tag

 
[the_bumblezone:dimension_teleportation/item_right_clicked_beehive](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/item/dimension_teleportation/item_right_clicked_beehive.json) - Item tag


[the_bumblezone:dimension_teleportation/item_right_clicked_beehive_crouching](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/item/dimension_teleportation/item_right_clicked_beehive_crouching.json) - Item tag

 
[the_bumblezone:dimension_teleportation/do_item_right_click_check_earlier](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/item/dimension_teleportation/do_item_right_click_check_earlier.json) - Item tag

  
[the_bumblezone:dimension_teleportation/item_special_dedicated_compat](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/item/dimension_teleportation/item_special_dedicated_compat.json) - Item tag
 
[the_bumblezone:dimension_teleportation/any_item_right_clicked_beehive_with_enchant](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/enchantment/dimension_teleportation/any_item_right_clicked_beehive_with_enchant.json) - Enchantment tag

 
[the_bumblezone:dimension_teleportation/any_item_right_clicked_beehive_with_enchant_crouching](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/enchantment/dimension_teleportation/any_item_right_clicked_beehive_with_enchant_crouching.json) - Enchantment tag

 
[the_bumblezone:dimension_teleportation/enchant_special_dedicated_compat](https://github.com/TelepathicGrunt/Bumblezone/blob/1.21-Arch/common/src/main/resources/data/the_bumblezone/tags/enchantment/dimension_teleportation/enchant_special_dedicated_compat.json) - Enchantment tag

