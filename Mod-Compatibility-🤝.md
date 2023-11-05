# Compatibility between Bumblezone and other mods! 🤝


<details>
<summary><b>1.20.1 MC (Neoforge, Forge, Fabric, Quilt)</b></summary><blockquote>
<details>
<summary><b>🟠🏃‍♀️🔵 Dimension teleportation compatibility with other mods:</b></summary><blockquote>
<details>
<summary><b>Neoforge/Forge mods:</b></summary><blockquote>

- [Ars Nouveau](https://www.curseforge.com/minecraft/mc-mods/ars-nouveau) when using a spell with **Blink**. **Projectile + Blink** will work. **Orbit + Sensitive + Blink** will work. **Touch + Blink** will work if crouch clicking Beehive/Bee Nest. **Underfoot + Blink** will also work if standing on Beehive/Bee Nest. The projectiles are controlled by [the_bumblezone:dimension_teleportation/teleport_projectiles](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/dimension_teleportation/teleport_projectiles.json) entity type tag. Touch and Underfoot are controlled by [the_bumblezone:dimension_teleportation/item_right_clicked_beehive](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/items/dimension_teleportation/item_right_clicked_beehive.json) item tag only if player is holding the tagged spell books.

- [Ars Elemental](https://www.curseforge.com/minecraft/mc-mods/ars-elemental) when using spells with **Blink**. **Arc Projectile + Blink** will work. **Homing Projectile + Blink** will work. The projectiles are controlled by [the_bumblezone:dimension_teleportation/teleport_projectiles](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/dimension_teleportation/teleport_projectiles.json) entity type tag.

- [Mekanism](https://www.curseforge.com/minecraft/mc-mods/mekanism)'s Meka Tool with Teleporting Module will teleport players to Bumblezone if used on Beehive/Bee Nest block.

- [Enderman Overhaul](https://www.curseforge.com/minecraft/mc-mods/enderman-overhaul)'s Icy, Warped, and Crimson Pearls can teleport player to Bumblezone when hitting Beehives/Bee Nests.

- [Origins (Forge)](https://www.curseforge.com/minecraft/mc-mods/origins-forge)'s Enderian ability to throw Ender Pearls at Beehive/Bee Nest block or tagged entity

- [Travel Anchors](https://www.curseforge.com/minecraft/mc-mods/travel-anchors)'s Travel Staff when crouched right clicked on Beehive/Bee Nest. Same with their Teleportation enchantment on any tool. Also requires crouch right click.

- [Xtra Arrows](https://www.curseforge.com/minecraft/mc-mods/xtra-arrows)'s Ender Arrow variants when shot at Beehive/Bee Nest block or tagged entity

- [Evilcraft](https://www.curseforge.com/minecraft/mc-mods/evilcraft)'s Blood Pearl of Teleportation projectile thrown at Beehive/Bee Nest block or tagged entity

- [Twilight Forest](https://www.curseforge.com/minecraft/mc-mods/the-twilight-forest)'s Ender Bow but only when it shoots another entity tagged for allowing teleportation into Bumblezone such as Llamarama's Bumble Llama or Dreamland Biomes's Bumble Beast

- [Amethyst Imbuement](https://www.curseforge.com/minecraft/mc-mods/amethyst-imbuement)'s spell casted Ender Pearls thrown at Beehive/Bee Nest block or tagged entity

- [AdventureZ](https://www.curseforge.com/minecraft/mc-mods/adventurez)'s Prime Eye thrown at Beehive/Bee Nest block or tagged entity

- [Productive Bees](https://www.curseforge.com/minecraft/mc-mods/productivebees)'s Bee Helmet when worn by an entity will teleport anyone that throws a tagged projectile at the top half of the armor wearer. (Also works with Armor Stands) And throwing an tagged projectile at a Bee Hive mob will teleport players to Bumblezone dimension! 
</blockquote></details>

<details>
<summary><b>Fabric/Quilt mods:</b></summary><blockquote>

- [Enderman Overhaul](https://www.curseforge.com/minecraft/mc-mods/enderman-overhaul)'s Icy, Warped, and Crimson Pearls can teleport player to Bumblezone when hitting Beehives/Bee Nests.

- [Origins](https://www.curseforge.com/minecraft/mc-mods/origins)'s Enderian ability to throw Ender Pearls at Beehive/Bee Nest block or tagged entity

- [Xtra Arrows](https://www.curseforge.com/minecraft/mc-mods/xtra-arrows)'s Ender Arrow variants when shot at Beehive/Bee Nest block or tagged entity

- [Twilight Forest](https://www.curseforge.com/minecraft/mc-mods/the-twilight-forest)'s Ender Bow but only when it shoots another entity tagged for allowing teleportation into Bumblezone such as Llamarama's Bumble Llama or Dreamland Biomes's Bumble Beast

- [Amethyst Imbuement](https://www.curseforge.com/minecraft/mc-mods/amethyst-imbuement)'s spell casted Ender Pearls thrown at Beehive/Bee Nest block or tagged entity

- [AdventureZ](https://www.curseforge.com/minecraft/mc-mods/adventurez)'s Prime Eye thrown at Beehive/Bee Nest block or tagged entity

- [MC Dungeons Armors](https://www.curseforge.com/minecraft/mc-mods/mcda)'s Bee Armor when worn by an entity will teleport anyone that throws a tagged projectile at the armor wearer. (Also works with Armor Stands)

</blockquote></details>

<details>
<summary><b>These mod compat behavior are controlled by the following tags which you can configure to work with more mod's items or projectiles:</b></summary><blockquote>

- [the_bumblezone:dimension_teleportation/teleport_projectiles](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/dimension_teleportation/teleport_projectiles.json) - Entity tag

- [the_bumblezone:dimension_teleportation/target_entity_hit_by_teleport_projectile_anywhere](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/dimension_teleportation/target_entity_hit_by_teleport_projectile_anywhere.json) - Entity tag

- [the_bumblezone:dimension_teleportation/target_entity_hit_by_teleport_projectile_high](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/dimension_teleportation/target_entity_hit_by_teleport_projectile_high.json) - Entity tag
 
- [the_bumblezone:dimension_teleportation/target_entity_hit_by_teleport_projectile_low](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/dimension_teleportation/target_entity_hit_by_teleport_projectile_low.json) - Entity tag
 
- [the_bumblezone:dimension_teleportation/target_armor_hit_by_teleport_projectile](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/items/dimension_teleportation/target_armor_hit_by_teleport_projectile.json) - Item tag
 
- [the_bumblezone:dimension_teleportation/target_with_held_item_hit_by_teleport_projectile](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/items/dimension_teleportation/target_with_held_item_hit_by_teleport_projectile.json) - Item tag

- [the_bumblezone:dimension_teleportation/item_right_clicked_beehive](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/items/dimension_teleportation/item_right_clicked_beehive.json) - Item tag
  
- [the_bumblezone:dimension_teleportation/item_right_clicked_beehive_crouching](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/items/dimension_teleportation/item_right_clicked_beehive_crouching.json) - Item tag
 
- [the_bumblezone:dimension_teleportation/do_item_right_click_check_earlier](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/items/dimension_teleportation/do_item_right_click_check_earlier.json) - Item tag

- [the_bumblezone:dimension_teleportation/item_special_dedicated_compat](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/items/dimension_teleportation/item_special_dedicated_compat.json) - Item tag

- [the_bumblezone:dimension_teleportation/any_item_right_clicked_beehive_with_enchant](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/enchantment/dimension_teleportation/any_item_right_clicked_beehive_with_enchant.json) - Enchantment tag
  
- [the_bumblezone:dimension_teleportation/any_item_right_clicked_beehive_with_enchant_crouching](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/enchantment/dimension_teleportation/any_item_right_clicked_beehive_with_enchant_crouching.json) - Enchantment tag
  
- [the_bumblezone:dimension_teleportation/enchant_special_dedicated_compat](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/enchantment/dimension_teleportation/enchant_special_dedicated_compat.json) - Enchantment tag
</blockquote></details>
</blockquote></details>










<details>
<summary><b>🌸 Plants that Pollen Puff can spawn when hitting certain modded mobs:</b></summary><blockquote>

<details>
<summary><b>Neoforge/Forge mods:</b></summary><blockquote>

- **Bovines and Buttercups** - [https://www.curseforge.com/minecraft/mc-mods/bovines-and-buttercups](https://www.curseforge.com/minecraft/mc-mods/bovines-and-buttercups)

  - Moobloom mob → Spawn a flower nearby based on the Moobloom type!

- **Moobloom's (FlowerCow)** - [https://www.curseforge.com/minecraft/mc-mods/mooblooms-flowercow](https://www.curseforge.com/minecraft/mc-mods/mooblooms-flowercow)

  - Moobloom mob → Spawn a vanilla flower nearby based on the Moobloom type! (Adult Moobloom only)

- **Friends and Foes** - [**https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-forge**](https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-forge)

  - Moobloom mob → Spawn a flower nearby based on the Moobloom type! (Adult Moobloom only)

  - Glare mob → Moss Carpet

- **Tropicraft** - [**https://www.curseforge.com/minecraft/mc-mods/tropicraft**](https://www.curseforge.com/minecraft/mc-mods/tropicraft)

  - Cowktail mob → Spawn Iris flower nearby

- **Earth Mobs** - [https://www.curseforge.com/minecraft/mc-mods/earth-mobs](https://www.curseforge.com/minecraft/mc-mods/earth-mobs)

  - Moolip mob → Pink Tulip flower

  - Moobloom mob → Buttercup flower

  - Cluck Shroom mob → Red Mushroom

  - Muddy Pig mob → Pink, Red, Orange, or White Tulips flowers

  - Melon Golem mob → Spawns Melon Stem plant on nearby Farmland/valid blocks if Melon Golem has Melon still on its head

- **Lost Features** - [https://www.curseforge.com/minecraft/mc-mods/lost-features](https://www.curseforge.com/minecraft/mc-mods/lost-features)

  - Moobloom mob → Spawn a Dandelion nearby

- **Trails and Tales +** - [https://www.curseforge.com/minecraft/mc-mods/trails-and-tales](https://www.curseforge.com/minecraft/mc-mods/trails-and-tales)

  - Skeleton Sniffer mob → Spawn a Moss Carpet nearby

- **More Babies** - [https://www.curseforge.com/minecraft/mc-mods/more-babies](https://www.curseforge.com/minecraft/mc-mods/more-babies)

  - Snow Golem mob → Spawns Pumpkin Stem plant on nearby Farmland/valid blocks if Snow Golem has Pumpkin still on its head

- **Melon Golem** - [https://www.curseforge.com/minecraft/mc-mods/melon-golem](https://www.curseforge.com/minecraft/mc-mods/melon-golem)

  - Melon Golem mob → Spawns Melon Stem plant on nearby Farmland/valid blocks

- **Extra Golems** - [https://www.curseforge.com/minecraft/mc-mods/extra-golems](https://www.curseforge.com/minecraft/mc-mods/extra-golems)

  - Mushroom Golems mob → Spawn Red or Brown Mushrooms based on golem's texture

  - Log Golems mob → Spawn vanilla Saplings based on golem's texture

  - Leaves Golems mob → Oak Saplings plant

  - (Crimson/Warped) Stem Golems mob → Spawns Crimson or Warped Fungus based on golem's texture

  - Nether Wart Golems mob → Crimson Roots or Nether Wart

  - Warped Wart Golems mob → Warped Roots or Nether Sprouts

  - Moss Golems mob → Spawn Red or Brown Mushrooms based on golem's texture

  - Hay Golems mob → Wheat plant on nearby Farmland/valid blocks

  - Melon Golems mob → Melon Stem plant on nearby Farmland/valid blocks

- **Creeper Overhaul** - [https://www.curseforge.com/minecraft/mc-mods/creeper-overhaul](https://www.curseforge.com/minecraft/mc-mods/creeper-overhaul)

  - Jungle Creeper mob → Poppy, Dandelion, or Grass plant

  - Bamboo Creeper mob → Bamboo Sapling plant

  - Spruce Creeper mob → Brown Mushroom

  - Dark Oak Creeper mob → Brown Mushroom, Red Mushroom, or Vine plant (Vine on nearby walls)

  - Swamp Creeper mob → Lily Pad plant on nearby water

  - Mushroom Creeper mob → Red Mushroom

  - Hills Creeper mob → Grass plant

  - Badlands Creeper mob → Tiny Cactus plant

  - Desert Creeper mob → Tiny Cactus plant

- **Stalwart Dungeons** - [https://www.curseforge.com/minecraft/mc-mods/stalwart-dungeons](https://www.curseforge.com/minecraft/mc-mods/stalwart-dungeons)

  - Nether Keeper mob → Nether Wart plant

  - Nether Wart Cocoon mob → Nether Wart plant

- **Ars Nouveau** - [https://www.curseforge.com/minecraft/mc-mods/ars-nouveau](https://www.curseforge.com/minecraft/mc-mods/ars-nouveau)

  - Blazing Weald Walker mob → Blazing Archwood Sapling

  - Florishing Weald Walker mob → Florishing Archwood Sapling

  - Cascading Weald Walker mob → Cascading Archwood Sapling

  - Vexing Weald Walker mob → Vexing Archwood Sapling

- **Ars Elemental** - [https://www.curseforge.com/minecraft/mc-mods/ars-elemental](https://www.curseforge.com/minecraft/mc-mods/ars-elemental)

  - Flashing Weald Walker mob → Flashing Archwood Sapling

- **Blue Skies** - [https://www.curseforge.com/minecraft/mc-mods/blue-skies](https://www.curseforge.com/minecraft/mc-mods/blue-skies)

  - Shrumpty mob → Snowcap Pinhead mushroom

- **The Twilight Forest** - [https://www.curseforge.com/minecraft/mc-mods/the-twilight-forest](https://www.curseforge.com/minecraft/mc-mods/the-twilight-forest)

  - Minoshroom mob → Red Mushroom

  - Skeleton Druid mob → Moss Carpet

- **Enderman Overhaul** - [https://www.curseforge.com/minecraft/mc-mods/enderman-overhaul](https://www.curseforge.com/minecraft/mc-mods/enderman-overhaul)

  - Mushroom Fields Enderman → Red Mushroom

  - Swamp Enderman → Red and Brown Mushroom

  - Crimson Forest Enderman → Crimson Fungus

  - Warped Forest Enderman → Warped Fungus

  - Dark Oak Enderman → Dark Oak Sapling

  - Flower Fields Enderman → Poppy, Oxeye Daisy, and Sunflowers

- **Alchemist's Garden [Forge]** - [https://www.curseforge.com/minecraft/mc-mods/alchemists-garden](https://www.curseforge.com/minecraft/mc-mods/alchemists-garden)

  - Red Shroom mob → Red Mushroom

  - Brown Shroom mob → Brown Mushroom

  - Alpha Shroom mob → Red and Brown Mushroom

  - Ent mob → Oak Sapling

- **Biome Makeover** - [https://www.curseforge.com/minecraft/mc-mods/biome-makeover-forge](https://www.curseforge.com/minecraft/mc-mods/biome-makeover-forge)

  - Mushroom Trader mob → Green Glowshroom mushroom

  - Blightbat mob → Purple Glowshroom mushroom

  - Decayed mob → Vine plant on nearby walls

- **Alex's Mobs** - [https://www.curseforge.com/minecraft/mc-mods/alexs-mobs](https://www.curseforge.com/minecraft/mc-mods/alexs-mobs)

  - Flutter mob → Azalea, Flowering Azalea, or Spore Blossom plant nearby (Spore Blossom on nearby low ceilings)

  - Bunfungus mob → Red Mushroom

- **Cave Enhancements** - [https://www.curseforge.com/minecraft/mc-mods/cave-enhancements](https://www.curseforge.com/minecraft/mc-mods/cave-enhancements)

  - Cruncher mob → Moss Carpet

- **Extended Mushrooms** - [https://www.curseforge.com/minecraft/mc-mods/extended-mushrooms](https://www.curseforge.com/minecraft/mc-mods/extended-mushrooms)

  - Mushroom Sheep mob → Spawn a Red or Brown Mushrooms based on the Mushroom Sheep's type

</blockquote></details>


<details>
<summary><b>Fabric/Quilt mods:</b></summary><blockquote>

- **Bovines and Buttercups** - [https://www.curseforge.com/minecraft/mc-mods/bovines-and-buttercups](https://www.curseforge.com/minecraft/mc-mods/bovines-and-buttercups)

  - Moobloom mob → Spawn a flower nearby based on the Moobloom type!

- **Friends and Foes** - [https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-quilt](https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-quilt)

  - Moobloom mob → Spawn a flower nearby based on the Moobloom type! (Adult Moobloom only)

  - Glare mob → Moss Carpet 

- **Earth2Java** - [https://www.curseforge.com/minecraft/mc-mods/earth2java-fabric](https://www.curseforge.com/minecraft/mc-mods/earth2java-fabric)

  - Moolip mob → Pink Tulip flower

  - Moobloom mob → Buttercup flower

  - Cluck Shroom mob → Red Mushroom

  - Muddy Pig mob → Poppy flowers

- **Moobloom's (FlowerCow)** - [https://www.curseforge.com/minecraft/mc-mods/mooblooms-flowercow](https://www.curseforge.com/minecraft/mc-mods/mooblooms-flowercow)

  - Moobloom mob → Spawn a vanilla flower nearby based on the Moobloom type! (Adult Moobloom only)

- **Flowers and Mooblooms** - [https://www.curseforge.com/minecraft/mc-mods/flowers-and-mooblooms](https://www.curseforge.com/minecraft/mc-mods/flowers-and-mooblooms)

  - Moobloom mob → Spawn a vanilla flower nearby based on the Moobloom type! (Adult Moobloom with fully grown flower on its back only)

- **Lost Features** - [https://www.curseforge.com/minecraft/mc-mods/lost-features](https://www.curseforge.com/minecraft/mc-mods/lost-features)

  - Moobloom mob → Spawn a Dandelion nearby

- **Promenade** - [https://www.curseforge.com/minecraft/mc-mods/promenade](https://www.curseforge.com/minecraft/mc-mods/promenade)

  - Lush Creeper mob → Azalea, Flowering Azalea, or Moss Carpet 

- **Adventurez** - [https://www.curseforge.com/minecraft/mc-mods/Adventurez](https://www.curseforge.com/minecraft/mc-mods/Adventurez)

  - Red Fungus mob → Red Mushroom

  - Brown Fungus mob → Brown Mushroom

- **The Twilight Forest** - [https://www.curseforge.com/minecraft/mc-mods/the-twilight-forest](https://www.curseforge.com/minecraft/mc-mods/the-twilight-forest)

  - Minoshroom mob → Red Mushroom

  - Skeleton Druid mob → Moss Carpet

- **Enderman Overhaul** - [https://www.curseforge.com/minecraft/mc-mods/enderman-overhaul](https://www.curseforge.com/minecraft/mc-mods/enderman-overhaul)

  - Mushroom Fields Enderman → Red Mushroom

  - Swamp Enderman → Red and Brown Mushroom

  - Crimson Forest Enderman → Crimson Fungus

  - Warped Forest Enderman → Warped Fungus

  - Dark Oak Enderman → Dark Oak Sapling

  - Flower Fields Enderman → Poppy, Oxeye Daisy, and Sunflowers

- **Biome Makeover** - [https://www.curseforge.com/minecraft/mc-mods/biome-makeover](https://www.curseforge.com/minecraft/mc-mods/biome-makeover)

  - Mushroom Trader mob → Green Glowshroom mushroom

  - Blightbat mob → Purple Glowshroom mushroom

  - Decayed mob → Vine plant on nearby walls

- **Bosses of Mass Destruction** - [https://www.curseforge.com/minecraft/mc-mods/bosses-of-mass-destruction](https://www.curseforge.com/minecraft/mc-mods/bosses-of-mass-destruction)

  - Void Blossom mob → Spore Blossom plant (Spore Blossom on nearby low ceilings)

- **Better End** - [https://www.curseforge.com/minecraft/mc-mods/betterend](https://www.curseforge.com/minecraft/mc-mods/betterend)

  - End Slime mob → Chorus Grass plant

- **Better Nether** - [https://www.curseforge.com/minecraft/mc-mods/betternether](https://www.curseforge.com/minecraft/mc-mods/betternether)

  - Jungle Skeleton mob → Jungle Plant from Better Nether

</blockquote></details>
</blockquote></details>











<details>
<summary><b>🐞 Modded mobs that can spawn in the Hanging Garden structure in the dimension:</b></summary><blockquote>

- Hanging Garden will also spawn some extra bug mobs from other mods! Such as butterflies, snails, fireflies, or other small cute bug.

- This is controlled by a entity tag called 
[the_bumblezone:hanging_gardens/initial_spawn_entities](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/hanging_garden/initial_spawn_entities.json) where you can see the currently supported mobs that can spawn in the structure along with bees. You can use datapack to add more mobs to this tag.
</blockquote></details>











<details>
<summary><b>⛓️ Modded mobs spawners that can appear rarely in some structures in the dimension:</b></summary><blockquote>

- Some of Bumblezone's structures has mob spawners that typically are Spider or Cave Spider spawners. However, with certain mods on, a small number of these spawners may become spawners for the other mod's mobs! To see what mods and mobs these few randomly chosen spawners can become, see the entity tags below! The name of the files is used for what structure can have those modded mob spawners.

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/battle_cubes_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/battle_cubes_rare_spawner_type.json)

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/pollinated_stream_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/pollinated_stream_rare_spawner_type.json)

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/cell_maze_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/cell_maze_rare_spawner_type.json)

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/battle_cubes_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/battle_cubes_rare_spawner_type.json)

</blockquote></details>











<details>
<summary><b>🧥 Modded armor, Curios, and Trinkets that boosts Bee Armor's effects:</b></summary><blockquote>

- There are 4 pieces of bee armor in Bumblezone. These are:
  - Stingless Bee Helmet
  - Bumblebee Chestplate
  - Honeybee Leggings
  - Carpenter Bee Boots

- These armor each have their own abilities such as flight, mining below blocks, decreasing duration of certain negative effects, and highlighting bees. Putting on more of these armor at once will strengthen the abilities to make them faster, longer, or more powerful. But some modded bee-themed armors, curios, and trinkets also will count towards improving the abilities of Bumblezone's armor! These ability-enchaning items are defined in this item tag: [the_bumblezone:bee_armors/bz_armor_ability_enhancing_wearables](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/items/bee_armors/bz_armor_ability_enhancing_wearables.json)

-  Search `$the_bumblezone:bee_armors/bz_armor_ability_enhancing_wearables` in <a href="https://www.curseforge.com/minecraft/mc-mods/jei">JEI</a> and <a href="https://www.curseforge.com/minecraft/mc-mods/roughly-enough-items">REI</a> to see all bee wearables that can boost Bumblezone's bee armor's abilities in-game! <a href="https://www.curseforge.com/minecraft/mc-mods/emi">EMI</a> search requires `#the_bumblezone:bee_armors/bz_armor_ability_enhancing_wearables`

<details>
<summary><b>Neoforge/Forge mods:</b></summary><blockquote>

  - [Traveler's Backpack](https://www.curseforge.com/minecraft/mc-mods/travelers-backpack)'s Bee Backpack (Requires backpack to be in Curios/Trinkets slot. Enable Curios/Trinkets compat in Traveler's Backpack's config)

  - [Backpacked](https://www.curseforge.com/minecraft/mc-mods/backpacked)'s Honey themed Backpack (Requires backpack to be in Curios/Trinkets slot) Other backpack themes do not give the ability boost.

  - [Productive Bees](https://www.curseforge.com/minecraft/mc-mods/productivebees)'s Bee Nest Diamond Helmet.

  - [Queen Bee](https://www.curseforge.com/minecraft/mc-mods/queen-bee)'s Bee Antenna Helmet.

  - [Simple Hats](https://www.curseforge.com/minecraft/mc-mods/simplehats)'s Bee Hat.

  - [Jonn's Trophies](https://www.curseforge.com/minecraft/mc-mods/jonns-trophies)'s Bee, Beehemoth, Bee Queen, or other Bee-based mob trophies on your head.

  - [Dungeons Content](https://www.curseforge.com/minecraft/mc-mods/minecraft-dungeons-content)'s Bee Nest and Beehive armor set.

</blockquote></details>
<details>
<summary><b>Fabric/Quilt mods:</b></summary><blockquote>

  - [Traveler's Backpack](https://www.curseforge.com/minecraft/mc-mods/travelers-backpack-fabric)'s Bee Backpack (Requires backpack to be in Curios/Trinkets slot. Enable Curios/Trinkets compat in Traveler's Backpack's config)

  - [Backpacked](https://www.curseforge.com/minecraft/mc-mods/backpacked-fabric)'s Honey themed Backpack (Requires backpack to be in Curios/Trinkets slot) Other backpack themes do not give the ability boost.

  - [Simple Hats](https://www.curseforge.com/minecraft/mc-mods/simplehats)'s Bee Hat.

  - [MC Dungeons Armors](https://www.curseforge.com/minecraft/mc-mods/mcda)'s Bee Nest and Beehive armor set.

</blockquote></details>
</blockquote></details>










<details>
<summary><b>General Neoforge/Forge mod compats:</b></summary><blockquote>

<details>
<summary><b> <a href="https://www.curseforge.com/minecraft/mc-mods/jei">JEI</a>, <a href="https://www.curseforge.com/minecraft/mc-mods/roughly-enough-items">REI</a>, and <a href="https://www.curseforge.com/minecraft/mc-mods/emi">EMI</a></b></summary><blockquote>

- All of Bumblezone’s blocks, items, and fluids have an info page about them in both recipe viewer mods. Can see details of Bumblezone’s stuff while in-game!

- Bee Queen trades are visible in both recipe viewers mods! Left click on an item to see what trades gives that item. Right click on an item to see what rewards a trade will give you in exchange for the item. If you right click on the Bee Queen Spawn Egg, you can see all the Bee Queen trades!
</blockquote></details>

<details>
<summary><b>Lootr - <a href="https://www.curseforge.com/minecraft/mc-mods/lootr">https://www.curseforge.com/minecraft/mc-mods/lootr</a></b></summary><blockquote>

- Special Lootr compat added by Nooby! Any worldgen spawned Honey Cocoon in Bumblezone that has a loot table will now get a silver border and be hooked up to lootr for per-player loot!
</blockquote></details>

<details>
<summary><b>Friends and Foes - <a href="https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-forge">https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-forge</a></b></summary><blockquote>

- Bumblezone items will now appear in Friends and Foes's Beekeeper Villager's trades! This can be turned off in Bumblezone's mod compat config.
</blockquote></details>

<details>
<summary><b>Cobblemon - <a href="https://www.curseforge.com/minecraft/mc-mods/cobblemon">https://www.curseforge.com/minecraft/mc-mods/cobblemon</a></b></summary><blockquote>

- Lots of Cobblemon's Pokemon will spawn throughout Bumblezone!
</blockquote></details>

<details>
<summary><b>Tropicraft - <a href="https://www.curseforge.com/minecraft/mc-mods/tropicraft">https://www.curseforge.com/minecraft/mc-mods/tropicraft</a></b></summary><blockquote>

- Tropibee will spawn randomly throughout Bumblezone and from Honeycomb Brood Blocks! Has config option for controlling rates or disabling this.

- Tropi Spider spawners can be found in some placing in the dimension.

- Cowktail will spawn Iris nearby if hit with Pollen Puff.
</blockquote></details>

<details>
<summary><b>Beekeeper - <a href="https://www.curseforge.com/minecraft/mc-mods/beekeeper">https://www.curseforge.com/minecraft/mc-mods/beekeeper</a></b></summary><blockquote>

- Bumblezone items will now appear in Beekeeper's Beekeeper Villager's trades! This can be turned off in Bumblezone's mod compat config.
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

- See config for changing what Productive Bee's bees and combs that can spawn in The Bumblezone and their rates!

- See Bumblezone's mod compat config file to configure what Productive Bees mob and combs can spawn naturally in Bumblezone.

- Bee Queen will trade for lots of Productive Bees's items.

- Using a Bee Cage with a bee inside on an Empty Honeycomb Brood Block will empty the item and turn the block into a filled Honeycomb Brood Block with a bee larva inside! Can be done by hand or dispenser. (Dispenser compat can be turned off in config for modpack automation balancing if needed)

- Adult Productive Bees with their stinger still attached will drop the stinger upon death. Can be turned off in config if desired. The item drop is controlled by this loot table: [the_bumblezone:entities/bee_stinger_drops](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/loot_tables/entities/bee_stinger_drops.json)

<details>
<summary><b>Configuration options with Productive Bees compat</b></summary><blockquote>

- In 1.19.2, see the mod compatibility config file in the config folder above the mod folder. There are lots of options about what compat to turn on or off for this mod and what combs are allowed to spawn. The config has comments to explain what each config option is for.

- In 1.19.4, the mod compatibility config file has many options still but more fine-tuning options are now available by datapacking for spawning comb veins in Bumblezone. Here's the rundown:

  - Worldgen combs veins can be disabled by overriding this [the_bumblezone:productive_bees_combs](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/forge/src/main/resources/data/the_bumblezone/tags/worldgen/placed_feature/productive_bees_combs.json) PlacedFeature tag file, set replace to true, and remove the entry. 

  - You can change a comb's rarity and range in height that they spawn at by datapacking the files under [data/the_bumblezone/worldgen/placed_feature/productivebees/](https://github.com/TelepathicGrunt/Bumblezone/tree/1.20-Arch/forge/src/main/resources/data/the_bumblezone/worldgen/placed_feature/productivebees) folder. `minecraft:rarity_filter` state how rare it is to do a spawn attempt in the chunk which is calculated by 1/chance. Change of 3 is 1/3 which is one third chance of a chunk attempting to spawn comb vein. The height range is specified by `above_bottom` and `below_top`.  They work off of the bottom of the world and top of the world. So above bottom 50 and below top 100 means the comb can spawn between Y = 50 and Y = 155. `min_inclusive` final Y value must always be below `max_inclusive`'s final Y value.

  - The type of comb to spawn and how large the vein is can be controlled by datapacking the files under [data/the_bumblezone/worldgen/configured_feature/productivebees](https://github.com/TelepathicGrunt/Bumblezone/tree/1.20-Arch/forge/src/main/resources/data/the_bumblezone/worldgen/configured_feature/productivebees) folder. The state_nbt's type is the actual Productive Bee comb type to spawn.

 - All together, you can add more combs of your own by making a new ConfiguredFeature file with the type, a PlacedFeature file with the spawn rates and spawn height range, and then add the PlacedFeature to the [the_bumblezone:productive_bees_combs](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/forge/src/main/resources/data/the_bumblezone/tags/worldgen/placed_feature/productive_bees_combs.json) placedfeature tag file. Now the new combs will spawn in the dimension automatically!

</blockquote></details>

<br/>

</blockquote></details>

<details>
<summary><b>Resourceful Bees - <a href="https://www.curseforge.com/minecraft/mc-mods/resourceful-bees">https://www.curseforge.com/minecraft/mc-mods/resourceful-bees</a></b></summary><blockquote>

- Enderpearls thrown at their hive blocks or their Tier 1-4 Apairy will teleport you to The Bumblezone!

- Resourceful Bees's bees will also rarely spawn in The Bumblezone dimension from regular spawning or from Honeycomb Brood Blocks in the dimension. The spawnrates or complete disabling of this feature can be done in Bumblezone's config file. The types of bees that can spawn is controlled by these two entity tags:<br />[the_bumblezone:resourcefulbees/spawnable_from_chunk_creation](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/resourcefulbees/spawnable_from_chunk_creation.json)<br /> [the_bumblezone:resourcefulbees/spawnable_from_brood_block](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/resourcefulbees/spawnable_from_brood_block.json)

- Resourceful Bees's many Honeycomb variants will spawn in The Bumblezone dimension! Some combs spawn at different height ranges and rarity so explore around! The kinds of comb veins that can spawn are controlled by this worldgen placedfeature tag:<br /> [the_bumblezone:resourceful_bees_combs](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/worldgen/placed_feature/resourceful_bees_combs.json)

- Bee Dungeons can spawn many bright colored combs and some honeycomb variants can only spawn in Spider Infested Bee Dungeons! These combs are controlled by these block tags:<br /> [the_bumblezone:resourcefulbees/spawns_in_bee_dungeons](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/blocks/resourcefulbees/spawns_in_bee_dungeons.json)<br /> [the_bumblezone:resourcefulbees/spawns_in_spider_infested_bee_dungeons](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/blocks/resourcefulbees/spawns_in_spider_infested_bee_dungeons.json)

- See config for changing rates and broad disabling of these comb and bee spawning features.

- Bee Queen will trade for lots of Resourceful Bees's items.

- Using a Bee Jar with a bee inside on an Empty Honeycomb Brood Block will empty the item and turn the block into a filled Honeycomb Brood Block with a bee larva inside! Can be done by hand or dispenser. (Dispenser compat can be turned off in config for modpack automation balancing if needed)

- Adult Resourceful Bees with their stinger still attached will drop the stinger upon death. Can be turned off in config if desired. The item drop is controlled by this loot table: [the_bumblezone:entities/bee_stinger_drops](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/loot_tables/entities/bee_stinger_drops.json)

<details>
<summary><b>Configuration options with Resourceful Bees compat</b></summary><blockquote>

- See the mod compatibility config file in the config folder above the mod folder. There are lots of options about what compat to turn on or off for this mod. The config has comments to explain what each config option is for. There is also more fine-tuning options available with datapacking for how to spawn the comb veins in Bumblezone or disabling comb veins. Here's the rundown:

  - Worldgen combs veins can be disabled by overriding this [the_bumblezone:resourceful_bees_combs](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/worldgen/placed_feature/resourceful_bees_combs.json) PlacedFeature tag file, set replace to true, and remove the entry. 

  - You can change a comb's rarity and range in height that they spawn at by datapacking the files under [data/the_bumblezone/worldgen/placed_feature/resourcefulbees/](https://github.com/TelepathicGrunt/Bumblezone/tree/1.20-Arch/common/src/main/resources/data/the_bumblezone/worldgen/placed_feature/resourcefulbees) folder. `minecraft:rarity_filter` state how rare it is to do a spawn attempt in the chunk which is calculated by 1/chance. Change of 3 is 1/3 which is one third chance of a chunk attempting to spawn comb vein. The height range is specified by `above_bottom` and `below_top`. They work off of the bottom of the world and top of the world. So above bottom 50 and below top 100 means the comb can spawn between Y = 50 and Y = 155. `min_inclusive` final Y value must always be below `max_inclusive`'s final Y value.

  - The type of comb to spawn and how large the vein is can be controlled by datapacking the files under [data/the_bumblezone/worldgen/configured_feature/resourcefulbees](https://github.com/TelepathicGrunt/Bumblezone/tree/1.20-Arch/common/src/main/resources/data/the_bumblezone/worldgen/configured_feature/resourcefulbees) folder. The state's Name entry is the actual Resourceful Bee comb block to spawn.

 - All together, you can add more combs of your own by making a new ConfiguredFeature file with the type, a PlacedFeature file with the spawn rates and spawn height range, and then add the PlacedFeature to the [the_bumblezone:resourceful_bees_combs](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/worldgen/placed_feature/resourceful_bees_combs.json) PlacedFeature tag file. Now the new combs will spawn in the dimension automatically!

</blockquote></details>

<br/>

</blockquote></details>

<details>
<summary><b>Potion of Bees - <a href="https://www.curseforge.com/minecraft/mc-mods/potion-of-bees">https://www.curseforge.com/minecraft/mc-mods/potion-of-bees</a></b></summary><blockquote>

- Bee potions can be used to revive Empty Honeycomb Brood Blocks into the living larva form! Can be done by hand or with dispensers.

- Splash will revive brood blocks in a 3x3x3 area. Lingering will revive brood blocks in a 7x7x7 area.
</blockquote></details>

<details>
<summary><b>Queen Bee - <a href="https://www.curseforge.com/minecraft/mc-mods/queen-bee">https://www.curseforge.com/minecraft/mc-mods/queen-bee</a></b></summary><blockquote>

- This Queen Bee mod's Stinger item can be used to make or repair Stinger Spear.

- Their Bee Antenna Helmet item negates the effects of Wrath of the Hive by making Bees not be angry at player wearing the helmet even if they have the wrath effect. This item's effect can be disabled for Bumblezone's dimension in Queen Bee's config file.
</blockquote></details>

<details>
<summary><b>OpenBlocks Trophies - <a href="https://www.curseforge.com/minecraft/mc-mods/openblocks-trophies">https://www.curseforge.com/minecraft/mc-mods/openblocks-trophies</a></b></summary><blockquote>

<br/>

- When you befriend a Beehemoth so much that it becomes a Queen Beehemoth, OpenBlocks Trophies will reward you with the Queen Beehemoth trophy! You can only get this once as the advancement is not repeatable.

- Upon completing the Queen's Desire advancement line, OpenBlocks Trophies will reward you with the Bee Queen trophy right away! You can get more by repeating the Queen's Desire advancement line by resetting it at the Bee Queen.

<img src="https://user-images.githubusercontent.com/40846040/229974938-25da1451-3872-49bb-924a-9a2d21414f85.png" width="660" />
</blockquote></details>

<details>
<summary><b>Jonn's Trophies - <a href="https://www.curseforge.com/minecraft/mc-mods/jonns-trophies">https://www.curseforge.com/minecraft/mc-mods/jonns-trophies</a></b></summary><blockquote>

<br/>

- When you befriend a Beehemoth so much that it becomes a Queen Beehemoth, Jonn's Trophies will reward you with the Beehemoth trophy!

- Upon completing the Queen's Desire advancement line, Jonn's Trophies will reward you with the Bee Queen trophy right away! You can get more by repeating the Queen's Desire advancement line by resetting it at the Bee Queen.

- Wearing a Bee, Beehemoth, Bee Queen, or other Bee-based mob trophies on your head will contribute to boosting the abilities of Bumblezone's bee armors!

<img src="https://user-images.githubusercontent.com/40846040/233880819-dbc3c72a-f52d-420b-a514-73d827677c79.png" width="660" />
</blockquote></details>


<details>
<summary><b>Guns Without Roses Additions - <a href="https://www.curseforge.com/minecraft/mc-mods/guns-without-roses-additions">https://www.curseforge.com/minecraft/mc-mods/guns-without-roses-additions</a></b></summary><blockquote>

- Crafting 4 Honey Crystal Shards with 1 Gunpowder will create 32 Honey Crystal Bullets you can use for this gun mod! The bullets will inflict Wrath of the Hive effect to the shot victim. Watch them be swarmed with angry bees in Bumblezone dimension!
</blockquote></details>

<details>
<summary><b>Quark - <a href="https://www.curseforge.com/minecraft/mc-mods/quark">https://www.curseforge.com/minecraft/mc-mods/quark</a></b></summary><blockquote>

- Bumblezone's Honey Crystal Shield, Crystal Cannon, Stinger Spear, and Bee Armors will show up in Quark's Enchantment Tooltip when hovering over an Enchanted Book that can be applied to one of Bumblezone's tool!
</blockquote></details>

<details>
<summary><b>SlimyBoyos - <a href="https://www.curseforge.com/minecraft/mc-mods/slimyboyos">https://www.curseforge.com/minecraft/mc-mods/slimyboyos</a></b></summary><blockquote>

- Honey Slime will now pickup and hold an item until death!
</blockquote></details>

<details>
<summary><b>Supplementaries - <a href="https://www.curseforge.com/minecraft/mc-mods/supplementaries">https://www.curseforge.com/minecraft/mc-mods/supplementaries</a></b></summary><blockquote>

- Supplementaries's Sugar Block will transform any source water fluid that it touches into Bumblezone's Sugar Water fluid!

- Honey Slime can be lured and bred with Sugar Block.

- Bee Queen will randomize trade with many of Supplementaries's dyable items!
</blockquote></details>

<details>
<summary><b>Dreamland Biomes - <a href="https://www.curseforge.com/minecraft/mc-mods/dreamland-biomes">https://www.curseforge.com/minecraft/mc-mods/dreamland-biomes</a></b></summary><blockquote>

- Throwing an Enderpearl at the top portion of the Bumble Beast mob will teleport players to Bumblezone dimension!
&nbsp;Controlled by this entity tag: [the_bumblezone:enderpearl_teleporting/target_entity_hit_high](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/enderpearl_teleporting/target_entity_hit_high.json)

- Bee Queen will trade for the Bumble Block from Dreamland Biomes.
</blockquote></details>

<details>
<summary><b>Token Enchanter - <a href="https://www.curseforge.com/minecraft/mc-mods/token-enchanter">https://www.curseforge.com/minecraft/mc-mods/token-enchanter</a></b></summary><blockquote>

- Bumblezone's Enchantments can be crafted from tokens! See this file for what the recipe ingredients json are: [https://github.com/TelepathicGrunt/Bumblezone/tree/1.20-Arch/forge/src/main/resources/data/the_bumblezone/recipes/enchanted_token](https://github.com/TelepathicGrunt/Bumblezone/tree/1.20-Arch/forge/src/main/resources/data/the_bumblezone/recipes/enchanted_token)

- Comb Cutter is crafted from Gold Token + 5 honeycomb tagged items (not the block) + 1 Blaze Powder

- Potent Poison is crafted from Gold Token + 8 Poisonous Potatoes + 16 Spider Eyes

- Neurotoxins is crafted from Gold Token + 16 Fermented Spider Eye + 6 Pufferfish + 4 Lightning Rod + 1 Suspicious Stew

</blockquote></details>

<details>
<summary><b>Forbidden and Arcanus - <a href="https://www.curseforge.com/minecraft/mc-mods/forbidden-arcanus">https://www.curseforge.com/minecraft/mc-mods/forbidden-arcanus</a></b></summary><blockquote>

<br/>

- Using a Bee Bucket item on an Empty Honeycomb Brood Block will empty the item and turn the block into a filled Honeycomb Brood Block with a bee larva inside! Can be done by hand or dispenser. (Dispenser compat can be turned off in config for modpack automation balancing if needed)
</blockquote></details>

<details>
<summary><b>Projectile Damage Attribute- <a href="https://www.curseforge.com/minecraft/mc-mods/projectile-damage-attribute">https://www.curseforge.com/minecraft/mc-mods/projectile-damage-attribute</a></b></summary><blockquote>

<br/>

- Added compat with this attribute mod with Bumblezone's Crystal Cannon. This means that if mods or datapacks add `projectile_damage:generic` attribute to any armor item or the Crystal Cannon, it'll now change the damage power of the weapon! Good for modpack customizing.
</blockquote></details>
</blockquote></details>











<details>
<summary><b>General Fabric/Quilt mod compats:</b></summary><blockquote>

<details>
<summary><b> <a href="https://www.curseforge.com/minecraft/mc-mods/jei">JEI</a>, <a href="https://www.curseforge.com/minecraft/mc-mods/roughly-enough-items">REI</a>, and <a href="https://www.curseforge.com/minecraft/mc-mods/emi">EMI</a></b></summary><blockquote>

- All of Bumblezone’s blocks, items, and fluids have an info page about them in all 3 recipe viewer mods. Can see details of Bumblezone’s stuff while in-game!

- Bee Queen trades are visible in all 3 recipe viewer mods! Left click on an item to see what trades gives that item. Right click on an item to see what rewards a trade will give you in exchange for the item. If you right click on the Bee Queen Spawn Egg, you can see all the Bee Queen trades!
</blockquote></details>

<details>
<summary><b>Lootr - <a href="https://www.curseforge.com/minecraft/mc-mods/lootr-fabric">https://www.curseforge.com/minecraft/mc-mods/lootr-fabric</a></b></summary><blockquote>

- Special Lootr compat added by Nooby! Any worldgen spawned Honey Cocoon in Bumblezone that has a loot table will now get a silver border and be hooked up to lootr for per-player loot!
</blockquote></details>

<details>
<summary><b>Friends and Foes - <a href="https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-quilt">https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-quilt</a></b></summary><blockquote>

- Bumblezone items will now appear in Friends and Foes's Beekeeper Villager's trades! This can be turned off in Bumblezone's mod compat config.
</blockquote></details>

<details>
<summary><b>Cobblemon - <a href="https://www.curseforge.com/minecraft/mc-mods/cobblemon">https://www.curseforge.com/minecraft/mc-mods/cobblemon</a></b></summary><blockquote>

- Lots of Cobblemon's Pokemon will spawn throughout Bumblezone!
</blockquote></details>

<details>
<summary><b>SlimyBoyos - <a href="https://www.curseforge.com/minecraft/mc-mods/slimyboyos">https://www.curseforge.com/minecraft/mc-mods/slimyboyos</a></b></summary><blockquote>

- Honey Slime will now pickup and hold an item until death!
</blockquote></details>

<details>
<summary><b>Supplementaries - <a href="https://www.curseforge.com/minecraft/mc-mods/supplementaries">https://www.curseforge.com/minecraft/mc-mods/supplementaries</a></b></summary><blockquote>

- Supplementaries's Sugar Block will transform any source water fluid that it touches into Bumblezone's Sugar Water fluid!

- Honey Slime can be lured and bred with Sugar Block.

- Bee Queen will randomize trade with many of Supplementaries's dyable items!
</blockquote></details>

<details>
<summary><b>MC Dungeons Weapons - <a href="https://www.curseforge.com/minecraft/mc-mods/mcdw">https://www.curseforge.com/minecraft/mc-mods/mcdw</a></b></summary><blockquote>

- Bee Stinger from MC Dungeons Weapons mod can be used to craft and repair Bumblezone's Bee Stinger!
</blockquote></details>

<details>
<summary><b>MC Dungeons Armors - <a href="https://www.curseforge.com/minecraft/mc-mods/mcda">https://www.curseforge.com/minecraft/mc-mods/mcda</a></b></summary><blockquote>

- Throwing Enderpearl at a mob or armor stand wearing MC Dungeons Armors's Bee Nest/Beehive will teleport the thrower into Bumblezone dimension! Just be sure to hit where the armor actually is!

- Controlled by this item tag: [the_bumblezone:enderpearl_teleporting/target_armor](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20-Arch/common/src/main/resources/data/the_bumblezone/tags/items/enderpearl_teleporting/target_armor.json)

</blockquote></details>

<details>
<summary><b>Goodall - <a href="https://www.curseforge.com/minecraft/mc-mods/goodall">https://www.curseforge.com/minecraft/mc-mods/goodall</a></b></summary><blockquote>

<br/>

- Using a Bottled Bee item on an Empty Honeycomb Brood Block will empty the item and turn the block into a filled Honeycomb Brood Block with a bee larva inside! Can be done by hand or dispenser. (Dispenser compat can be turned off in config for modpack automation balancing if needed)
</blockquote></details>

<details>
<summary><b>Projectile Damage Attribute- <a href="https://www.curseforge.com/minecraft/mc-mods/projectile-damage-attribute">https://www.curseforge.com/minecraft/mc-mods/projectile-damage-attribute</a></b></summary><blockquote>

<br/>

- Added compat with this attribute mod with Bumblezone's Crystal Cannon. This means that if mods or datapacks add `projectile_damage:generic` attribute to any armor item or the Crystal Cannon, it'll now change the damage power of the weapon! Good for modpack customizing.
</blockquote></details>
</blockquote></details>
</blockquote></details>
















<details>
<summary><b>1.19.2 & 1.19.4 MC (Forge, Fabric, Quilt)</b></summary><blockquote>
<details>
<summary><b>🟠🏃‍♀️🔵 Dimension teleportation compatibility with other mods:</b></summary><blockquote>
<details>
<summary><b>Forge mods:</b></summary><blockquote>

- [Ars Nouveau](https://www.curseforge.com/minecraft/mc-mods/ars-nouveau) when using a spell with **Blink**. **Projectile + Blink** will work. **Orbit + Sensitive + Blink** will work. **Touch + Blink** will work if crouch clicking Beehive/Bee Nest. **Underfoot + Blink** will also work if standing on Beehive/Bee Nest. The projectiles are controlled by [the_bumblezone:dimension_teleportation/teleport_projectiles](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/dimension_teleportation/teleport_projectiles.json) entity type tag. Touch and Underfoot are controlled by [the_bumblezone:dimension_teleportation/item_right_clicked_beehive](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/items/dimension_teleportation/item_right_clicked_beehive.json) item tag only if player is holding the tagged spell books.

- [Ars Elemental](https://www.curseforge.com/minecraft/mc-mods/ars-elemental) when using spells with **Blink**. **Arc Projectile + Blink** will work. **Homing Projectile + Blink** will work. The projectiles are controlled by [the_bumblezone:dimension_teleportation/teleport_projectiles](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/dimension_teleportation/teleport_projectiles.json) entity type tag.

- [Mekanism](https://www.curseforge.com/minecraft/mc-mods/mekanism)'s Meka Tool with Teleporting Module will teleport players to Bumblezone if used on Beehive/Bee Nest block.

- [Origins (Forge)](https://www.curseforge.com/minecraft/mc-mods/origins-forge)'s Enderian ability to throw Ender Pearls at Beehive/Bee Nest block or tagged entity

- [Nock Enough Arrows](https://www.curseforge.com/minecraft/mc-mods/nock-enough-arrows)'s Teleportation Arrow when shot at Beehive/Bee Nest block or tagged entity

- [Travel Anchors](https://www.curseforge.com/minecraft/mc-mods/travel-anchors)'s Travel Staff when crouched right clicked on Beehive/Bee Nest. Same with their Teleportation enchantment on any tool. Also requires crouch right click.

- [Xtra Arrows](https://www.curseforge.com/minecraft/mc-mods/xtra-arrows)'s Ender Arrow variants when shot at Beehive/Bee Nest block or tagged entity

- [Evilcraft](https://www.curseforge.com/minecraft/mc-mods/evilcraft)'s Blood Pearl of Teleportation projectile thrown at Beehive/Bee Nest block or tagged entity

- [Twilight Forest](https://www.curseforge.com/minecraft/mc-mods/the-twilight-forest)'s Ender Bow but only when it shoots another entity tagged for allowing teleportation into Bumblezone such as Llamarama's Bumble Llama or Dreamland Biomes's Bumble Beast

- [Unusual End](https://www.curseforge.com/minecraft/mc-mods/unusual-end)'s Wandering Pearls thrown at Beehive/Bee Nest block or tagged entity

- [Amethyst Imbuement](https://www.curseforge.com/minecraft/mc-mods/amethyst-imbuement)'s spell casted Ender Pearls thrown at Beehive/Bee Nest block or tagged entity

- [AdventureZ](https://www.curseforge.com/minecraft/mc-mods/adventurez)'s Prime Eye thrown at Beehive/Bee Nest block or tagged entity

- [Dragon Enchants](https://www.curseforge.com/minecraft/mc-mods/dragon-enchants)'s End Step bow/crossbow enchantment will work if shooting at Beehive/Bee Nest. (Note: Update Dragon Enchant to v1.0.5 version for this compat)

- [Dreamland Biomes](https://www.curseforge.com/minecraft/mc-mods/dreamland-biomes)'s Bumble Beast when its top half is hit with a tagged projectile will teleport the thrower!

- [Dungeons Gear](https://www.curseforge.com/minecraft/mc-mods/dungeons-gear)'s Beehive Armor and Bee Nest Armor when worn by an entity will teleport anyone that throws a tagged projectile at the armor wearer. (Also works with Armor Stands)

- [Dungeon's Content](https://www.curseforge.com/minecraft/mc-mods/minecraft-dungeons-content)'s Bee Armor when worn by an entity will teleport anyone that throws a tagged projectile at the armor wearer. (Also works with Armor Stands) And throwing an tagged projectile at a Bee Hive mob will teleport players to Bumblezone dimension! 

- [Productive Bees](https://www.curseforge.com/minecraft/mc-mods/productivebees)'s Bee Helmet when worn by an entity will teleport anyone that throws a tagged projectile at the top half of the armor wearer. (Also works with Armor Stands) And throwing an tagged projectile at a Bee Hive mob will teleport players to Bumblezone dimension! 

- [Pokecube](https://www.curseforge.com/minecraft/mc-mods/pokecube-aoi)'s Combee and lower half of Vespiquen when hit with a tagged projectile will teleport thrower to Bumblezone dimension!
</blockquote></details>

<details>
<summary><b>Fabric/Quilt mods:</b></summary><blockquote>

- [Origins](https://www.curseforge.com/minecraft/mc-mods/origins)'s Enderian ability to throw Ender Pearls at Beehive/Bee Nest block or tagged entity

- [Staff of Traveling](https://www.curseforge.com/minecraft/mc-mods/staff-of-traveling)'s Travel Staff when crouched right clicked on Beehive/Bee Nest. Same with their Teleportation enchantment on any tool. Also requires crouch right click.

- [Xtra Arrows](https://www.curseforge.com/minecraft/mc-mods/xtra-arrows)'s Ender Arrow variants when shot at Beehive/Bee Nest block or tagged entity

- [Twilight Forest](https://www.curseforge.com/minecraft/mc-mods/the-twilight-forest)'s Ender Bow but only when it shoots another entity tagged for allowing teleportation into Bumblezone such as Llamarama's Bumble Llama or Dreamland Biomes's Bumble Beast

- [Amethyst Imbuement](https://www.curseforge.com/minecraft/mc-mods/amethyst-imbuement)'s spell casted Ender Pearls thrown at Beehive/Bee Nest block or tagged entity

- [AdventureZ](https://www.curseforge.com/minecraft/mc-mods/adventurez)'s Prime Eye thrown at Beehive/Bee Nest block or tagged entity

- [Llamarama](https://www.curseforge.com/minecraft/mc-mods/llamarama)'s Bumble Llama when hit with a tagged projectile will teleport the thrower!

- [MC Dungeons Armors](https://www.curseforge.com/minecraft/mc-mods/mcda)'s Bee Armor when worn by an entity will teleport anyone that throws a tagged projectile at the armor wearer. (Also works with Armor Stands)

</blockquote></details>

<details>
<summary><b>These mod compat behavior are controlled by the following tags which you can configure to work with more mod's items or projectiles:</b></summary><blockquote>

- [the_bumblezone:dimension_teleportation/teleport_projectiles](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/dimension_teleportation/teleport_projectiles.json) - Entity tag

- [the_bumblezone:dimension_teleportation/target_entity_hit_by_teleport_projectile_anywhere](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/dimension_teleportation/target_entity_hit_by_teleport_projectile_anywhere.json) - Entity tag

- [the_bumblezone:dimension_teleportation/target_entity_hit_by_teleport_projectile_high](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/dimension_teleportation/target_entity_hit_by_teleport_projectile_high.json) - Entity tag
 
- [the_bumblezone:dimension_teleportation/target_entity_hit_by_teleport_projectile_low](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/dimension_teleportation/target_entity_hit_by_teleport_projectile_low.json) - Entity tag
 
- [the_bumblezone:dimension_teleportation/target_armor_hit_by_teleport_projectile](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/items/dimension_teleportation/target_armor_hit_by_teleport_projectile.json) - Item tag
 
- [the_bumblezone:dimension_teleportation/target_with_held_item_hit_by_teleport_projectile](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/items/dimension_teleportation/target_with_held_item_hit_by_teleport_projectile.json) - Item tag

- [the_bumblezone:dimension_teleportation/item_right_clicked_beehive](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/items/dimension_teleportation/item_right_clicked_beehive.json) - Item tag
  
- [the_bumblezone:dimension_teleportation/item_right_clicked_beehive_crouching](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/items/dimension_teleportation/item_right_clicked_beehive_crouching.json) - Item tag
 
- [the_bumblezone:dimension_teleportation/do_item_right_click_check_earlier](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/items/dimension_teleportation/do_item_right_click_check_earlier.json) - Item tag

- [the_bumblezone:dimension_teleportation/item_special_dedicated_compat](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/items/dimension_teleportation/item_special_dedicated_compat.json) - Item tag

- [the_bumblezone:dimension_teleportation/any_item_right_clicked_beehive_with_enchant](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/enchantment/dimension_teleportation/any_item_right_clicked_beehive_with_enchant.json) - Enchantment tag
  
- [the_bumblezone:dimension_teleportation/any_item_right_clicked_beehive_with_enchant_crouching](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/enchantment/dimension_teleportation/any_item_right_clicked_beehive_with_enchant_crouching.json) - Enchantment tag
  
- [the_bumblezone:dimension_teleportation/enchant_special_dedicated_compat](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/enchantment/dimension_teleportation/enchant_special_dedicated_compat.json) - Enchantment tag
</blockquote></details>
</blockquote></details>










<details>
<summary><b>🌸 Plants that Pollen Puff can spawn when hitting certain modded mobs:</b></summary><blockquote>

<details>
<summary><b>Forge mods:</b></summary><blockquote>

- **Pokecube** - [https://www.curseforge.com/minecraft/mc-mods/pokecube-aoi](https://www.curseforge.com/minecraft/mc-mods/pokecube-aoi)

  - Throwing Pollen Puff at many of Pokecube's flower/plant Pokemon now spawn flowers or plants nearby at times! Experiment to see what Pokemon spawns what! Full list of mobs and plants can be found here: [https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/bz_pollen_puff_entity_flowers/pokecube.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/bz_pollen_puff_entity_flowers/pokecube.json)

- **Bovines and Buttercups** - [https://www.curseforge.com/minecraft/mc-mods/bovines-and-buttercups](https://www.curseforge.com/minecraft/mc-mods/bovines-and-buttercups)

  - Moobloom mob → Spawn a flower nearby based on the Moobloom type!

- **Buzzier Bees** - [https://www.curseforge.com/minecraft/mc-mods/buzzier-bees](https://www.curseforge.com/minecraft/mc-mods/buzzier-bees)

  - Moobloom mob → Buttercup flower

- **Moobloom's (FlowerCow)** - [https://www.curseforge.com/minecraft/mc-mods/mooblooms-flowercow](https://www.curseforge.com/minecraft/mc-mods/mooblooms-flowercow)

  - Moobloom mob → Spawn a vanilla flower nearby based on the Moobloom type! (Adult Moobloom only)

- **Tropicraft** - [**https://www.curseforge.com/minecraft/mc-mods/tropicraft**](https://www.curseforge.com/minecraft/mc-mods/tropicraft)

  - Cowktail mob → Spawn Iris flower nearby

- **Friends and Foes** - [**https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-forge**](https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-forge)

  - Moobloom mob → Spawn a flower nearby based on the Moobloom type! (Adult Moobloom only)

  - Glare mob → Moss Carpet

- **Earth Mobs** - [https://www.curseforge.com/minecraft/mc-mods/earth-mobs](https://www.curseforge.com/minecraft/mc-mods/earth-mobs)

  - Moolip mob → Pink Tulip flower

  - Moobloom mob → Buttercup flower

  - Cluck Shroom mob → Red Mushroom

  - Muddy Pig mob → Pink, Red, Orange, or White Tulips flowers

  - Melon Golem mob → Spawns Melon Stem plant on nearby Farmland/valid blocks if Melon Golem has Melon still on its head

- **Honey Bucket** - [https://www.curseforge.com/minecraft/mc-mods/honey-bucket](https://www.curseforge.com/minecraft/mc-mods/honey-bucket)

  - Moobloom mob → Spawn a Golden Bloom flower nearby

  - Coarse mob → Spawn a Glow Shroom nearby

  - Unsheared Glow Snail mob → Spawn a Glow Shroom nearby

  - Unsheared Pixie Snail mob → Spawn a Red Mushroom nearby

  - Unsheared Sturdy Snail mob → Spawn a Brown Mushroom nearby

  - Unsheared Warped Snail mob → Spawn a Warped Fungus nearby

  - Unsheared Crimson Snail mob → Spawn a Crimson Fungus nearby

  - Unsheared Sculk Snail mob → Spawn a Echoshroom nearby

- **More Babies** - [https://www.curseforge.com/minecraft/mc-mods/more-babies](https://www.curseforge.com/minecraft/mc-mods/more-babies)

  - Snow Golem mob → Spawns Pumpkin Stem plant on nearby Farmland/valid blocks if Snow Golem has Pumpkin still on its head

- **Melon Golem** - [https://www.curseforge.com/minecraft/mc-mods/melon-golem](https://www.curseforge.com/minecraft/mc-mods/melon-golem)

  - Melon Golem mob → Spawns Melon Stem plant on nearby Farmland/valid blocks

- **Extra Golems** - [https://www.curseforge.com/minecraft/mc-mods/extra-golems](https://www.curseforge.com/minecraft/mc-mods/extra-golems)

  - Mushroom Golems mob → Spawn Red or Brown Mushrooms based on golem's texture

  - Log Golems mob → Spawn vanilla Saplings based on golem's texture

  - Leaves Golems mob → Oak Saplings plant

  - (Crimson/Warped) Stem Golems mob → Spawns Crimson or Warped Fungus based on golem's texture

  - Nether Wart Golems mob → Crimson Roots or Nether Wart

  - Warped Wart Golems mob → Warped Roots or Nether Sprouts

  - Moss Golems mob → Spawn Red or Brown Mushrooms based on golem's texture

  - Hay Golems mob → Wheat plant on nearby Farmland/valid blocks

  - Melon Golems mob → Melon Stem plant on nearby Farmland/valid blocks

- **Just Enough Golems** - [https://www.curseforge.com/minecraft/mc-mods/just-enough-golems](https://www.curseforge.com/minecraft/mc-mods/just-enough-golems)

  - Plant Golem mob → Moss Carpet or Oak Saplings plant

- **It Takes a Pillage** - [https://www.curseforge.com/minecraft/mc-mods/it-takes-a-pillage](https://www.curseforge.com/minecraft/mc-mods/it-takes-a-pillage)

  - Clay Golem mob → Vine plant on nearby walls

- **Creeper Overhaul** - [https://www.curseforge.com/minecraft/mc-mods/creeper-overhaul](https://www.curseforge.com/minecraft/mc-mods/creeper-overhaul)

  - Jungle Creeper mob → Poppy, Dandelion, or Grass plant

  - Bamboo Creeper mob → Bamboo Sapling plant

  - Spruce Creeper mob → Brown Mushroom

  - Dark Oak Creeper mob → Brown Mushroom, Red Mushroom, or Vine plant (Vine on nearby walls)

  - Swamp Creeper mob → Lily Pad plant on nearby water

  - Mushroom Creeper mob → Red Mushroom

  - Hills Creeper mob → Grass plant

  - Badlands Creeper mob → Tiny Cactus plant

  - Desert Creeper mob → Tiny Cactus plant

- **Infernal Expansion** - [https://www.curseforge.com/minecraft/mc-mods/infernal-expansion](https://www.curseforge.com/minecraft/mc-mods/infernal-expansion)

  - Shroomloin mob → Spawn certain mushrooms nearby based on the Shroomloin's type! Pizza Shroomloin spawns nothing though lol.

- **Shroom Dealers** - [https://www.curseforge.com/minecraft/mc-mods/shroom-dealers](https://www.curseforge.com/minecraft/mc-mods/shroom-dealers)

  - Toodstool Dealer mob → Red Mushroom

  - Champignon Dealer mob → Brown Mushroom

  - Bay Bolete Dealer mob → Brown Mushroom

- **Stalwart Dungeons** - [https://www.curseforge.com/minecraft/mc-mods/stalwart-dungeons](https://www.curseforge.com/minecraft/mc-mods/stalwart-dungeons)

  - Nether Keeper mob → Nether Wart plant

  - Nether Wart Cocoon mob → Nether Wart plant

- **Ars Nouveau** - [https://www.curseforge.com/minecraft/mc-mods/ars-nouveau](https://www.curseforge.com/minecraft/mc-mods/ars-nouveau)

  - Blazing Weald Walker mob → Blazing Archwood Sapling

  - Florishing Weald Walker mob → Florishing Archwood Sapling

  - Cascading Weald Walker mob → Cascading Archwood Sapling

  - Vexing Weald Walker mob → Vexing Archwood Sapling

- **Ars Elemental** - [https://www.curseforge.com/minecraft/mc-mods/ars-elemental](https://www.curseforge.com/minecraft/mc-mods/ars-elemental)

  - Flashing Weald Walker mob → Flashing Archwood Sapling

- **From Spores** - [https://www.curseforge.com/minecraft/mc-mods/from-spores](https://www.curseforge.com/minecraft/mc-mods/from-spores)

  - Craver → Warped Fungus

- **Blue Skies** - [https://www.curseforge.com/minecraft/mc-mods/blue-skies](https://www.curseforge.com/minecraft/mc-mods/blue-skies)

  - Shrumpty mob → Snowcap Pinhead mushroom

- **Creatures and Beasts** - [https://www.curseforge.com/minecraft/mc-mods/creatures-and-beasts](https://www.curseforge.com/minecraft/mc-mods/creatures-and-beasts)

  - Lilytad mob → Lily Pad plant on nearby water

  - Minipad mob → Lily Pad plant on nearby water

  - Cactem mob → Cactus plant

  - Sporelings mob → Spawns a Red Mushroom or Brown Mushroom nearby based on the Sporelings's type

- **The Twilight Forest** - [https://www.curseforge.com/minecraft/mc-mods/the-twilight-forest](https://www.curseforge.com/minecraft/mc-mods/the-twilight-forest)

  - Minoshroom mob → Red Mushroom

  - Skeleton Druid mob → Moss Carpet

- **Alchemist's Garden [Forge]** - [https://www.curseforge.com/minecraft/mc-mods/alchemists-garden](https://www.curseforge.com/minecraft/mc-mods/alchemists-garden)

  - Red Shroom mob → Red Mushroom

  - Brown Shroom mob → Brown Mushroom

  - Alpha Shroom mob → Red and Brown Mushroom

  - Ent mob → Oak Sapling

- **Biome Makeover** - [https://www.curseforge.com/minecraft/mc-mods/biome-makeover-forge](https://www.curseforge.com/minecraft/mc-mods/biome-makeover-forge)

  - Mushroom Trader mob → Green Glowshroom mushroom

  - Blightbat mob → Purple Glowshroom mushroom

  - Decayed mob → Vine plant on nearby walls

- **Alex's Mobs** - [https://www.curseforge.com/minecraft/mc-mods/alexs-mobs](https://www.curseforge.com/minecraft/mc-mods/alexs-mobs)

  - Flutter mob → Azalea, Flowering Azalea, or Spore Blossom plant nearby (Spore Blossom on nearby low ceilings)

  - Bunfungus mob → Red Mushroom

- **Dungeon's Content** - [https://www.curseforge.com/minecraft/mc-mods/minecraft-dungeons-content](https://www.curseforge.com/minecraft/mc-mods/minecraft-dungeons-content)

  - Jungle Abomination mob → Blossom, Vine, Large Jungle Plant, and Pink Jungle Plant

  - Mini Jungle Abomination mob → Oak Sapling and Allium flower

  - Leaper mob → Blossom, Vine, Moss Carpet, Large Jungle Plant, and Pink Jungle Plant

  - Quick Growing Vine mob → Vine plant on nearby walls

  - Poison Quill Vine mob → Blossom, Vine, Moss Carpet, Large Jungle Plant, and Pink Jungle Plant

  - Whisperer mob → Vine and Allium flower

  - Jungle Zombie mob → Vine plant on nearby walls

- **Rotten Creatures** - [https://www.curseforge.com/minecraft/mc-mods/rotten-creatures](https://www.curseforge.com/minecraft/mc-mods/rotten-creatures)

  - Swampy mob → Vine plant on nearby walls

- **Cave Enhancements** - [https://www.curseforge.com/minecraft/mc-mods/cave-enhancements](https://www.curseforge.com/minecraft/mc-mods/cave-enhancements)

  - Cruncher mob → Moss Carpet

- **Extended Mushrooms** - [https://www.curseforge.com/minecraft/mc-mods/extended-mushrooms](https://www.curseforge.com/minecraft/mc-mods/extended-mushrooms)

  - Mushroom Sheep mob → Spawn a Red or Brown Mushrooms based on the Mushroom Sheep's type

</blockquote></details>
<details>
<summary><b>Fabric/Quilt mods:</b></summary><blockquote>

- **Bovines and Buttercups** - [https://www.curseforge.com/minecraft/mc-mods/bovines-and-buttercups](https://www.curseforge.com/minecraft/mc-mods/bovines-and-buttercups)

  - Moobloom mob → Spawn a flower nearby based on the Moobloom type!

- **Friends and Foes** - [https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-quilt](https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-quilt)

  - Moobloom mob → Spawn a flower nearby based on the Moobloom type! (Adult Moobloom only)

  - Glare mob → Moss Carpet 

- **Earth2Java** - [https://www.curseforge.com/minecraft/mc-mods/earth2java-fabric](https://www.curseforge.com/minecraft/mc-mods/earth2java-fabric)

  - Moolip mob → Pink Tulip flower

  - Moobloom mob → Buttercup flower

  - Cluck Shroom mob → Red Mushroom

  - Muddy Pig mob → Poppy flowers

- **Charm** - [https://www.curseforge.com/minecraft/mc-mods/charm](https://www.curseforge.com/minecraft/mc-mods/charm)

  - Moobloom mob → Spawn a vanilla flower nearby based on the Moobloom type! (Adult Moobloom only)

- **Moobloom's (FlowerCow)** - [https://www.curseforge.com/minecraft/mc-mods/mooblooms-flowercow](https://www.curseforge.com/minecraft/mc-mods/mooblooms-flowercow)

  - Moobloom mob → Spawn a vanilla flower nearby based on the Moobloom type! (Adult Moobloom only)

- **Flowers and Mooblooms** - [https://www.curseforge.com/minecraft/mc-mods/flowers-and-mooblooms](https://www.curseforge.com/minecraft/mc-mods/flowers-and-mooblooms)

  - Moobloom mob → Spawn a vanilla flower nearby based on the Moobloom type! (Adult Moobloom with fully grown flower on its back only)

- **Llamarama** - [https://www.curseforge.com/minecraft/mc-mods/llamarama](https://www.curseforge.com/minecraft/mc-mods/llamarama)

  - Bumble Llama mob → Poppy, Dandelion, Cornflower, or Pink Tulip flower

  - Mossy Llama mob → Moss Carpet, Azalea, Flowering Azalea, or Blossom

- **More Babies** - [https://www.curseforge.com/minecraft/mc-mods/more-babies](https://www.curseforge.com/minecraft/mc-mods/more-babies)

  - Snow Golem mob → Spawns Pumpkin Stem plant on nearby Farmland/valid blocks if Snow Golem has Pumpkin still on its head

- **Straw Golem Rebaled** - [https://www.curseforge.com/minecraft/mc-mods/straw-golem-reborn](https://www.curseforge.com/minecraft/mc-mods/straw-golem-reborn)

  - Straw Golems mob → Wheat plant on nearby Farmland/valid blocks

  - Strawng Golems mob → Wheat plant on nearby Farmland/valid blocks

- **Mob Scarecrows** - [https://www.curseforge.com/minecraft/mc-mods/mob-scarecrows](https://www.curseforge.com/minecraft/mc-mods/mob-scarecrows)

  - Default Scarecrow mob → Spawns Pumpkin Stem plant on nearby Farmland/valid blocks

- **Mob Vote 2022 [Fabric] - Sniffer, Rascal, Tuff Golem** - [https://www.curseforge.com/minecraft/mc-mods/mob-vote-2022](https://www.curseforge.com/minecraft/mc-mods/mob-vote-2022)

  - Sniffer mob → Moss Carpet 

- **Probably Chests** - [https://www.curseforge.com/minecraft/mc-mods/probably-chests](https://www.curseforge.com/minecraft/mc-mods/probably-chests)

  - Lush Mimic Chests mob → Azalea or Flowering Azalea

- **Promenade** - [https://www.curseforge.com/minecraft/mc-mods/promenade](https://www.curseforge.com/minecraft/mc-mods/promenade)

  - Lush Creeper mob → Azalea, Flowering Azalea, or Moss Carpet 

- **Rotten Creatures** - [https://www.curseforge.com/minecraft/mc-mods/rotten-creatures](https://www.curseforge.com/minecraft/mc-mods/rotten-creatures)

  - Swampy mob → Vine plant on nearby walls

- **Adventurez** - [https://www.curseforge.com/minecraft/mc-mods/Adventurez](https://www.curseforge.com/minecraft/mc-mods/Adventurez)

  - Red Fungus mob → Red Mushroom

  - Brown Fungus mob → Brown Mushroom

- **The Twilight Forest** - [https://www.curseforge.com/minecraft/mc-mods/the-twilight-forest](https://www.curseforge.com/minecraft/mc-mods/the-twilight-forest)

  - Minoshroom mob → Red Mushroom

  - Skeleton Druid mob → Moss Carpet

- **Biome Makeover** - [https://www.curseforge.com/minecraft/mc-mods/biome-makeover](https://www.curseforge.com/minecraft/mc-mods/biome-makeover)

  - Mushroom Trader mob → Green Glowshroom mushroom

  - Blightbat mob → Purple Glowshroom mushroom

  - Decayed mob → Vine plant on nearby walls

- **Bosses of Mass Destruction** - [https://www.curseforge.com/minecraft/mc-mods/bosses-of-mass-destruction](https://www.curseforge.com/minecraft/mc-mods/bosses-of-mass-destruction)

  - Void Blossom mob → Spore Blossom plant (Spore Blossom on nearby low ceilings)

- **Better End** - [https://www.curseforge.com/minecraft/mc-mods/betterend](https://www.curseforge.com/minecraft/mc-mods/betterend)

  - End Slime mob → Chorus Grass plant

- **Better Nether** - [https://www.curseforge.com/minecraft/mc-mods/betternether](https://www.curseforge.com/minecraft/mc-mods/betternether)

  - Jungle Skeleton mob → Jungle Plant from Better Nether

</blockquote></details>
</blockquote></details>











<details>
<summary><b>🐞 Modded mobs that can spawn in the Hanging Garden structure in the dimension:</b></summary><blockquote>

- Hanging Garden will also spawn some extra bug mobs from other mods! Such as butterflies, snails, fireflies, or other small cute bug.

- This is controlled by a entity tag called 
[the_bumblezone:hanging_gardens/initial_spawn_entities](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/hanging_garden/initial_spawn_entities.json) where you can see the currently supported mobs that can spawn in the structure along with bees. You can use datapack to add more mobs to this tag.
</blockquote></details>











<details>
<summary><b>⛓️ Modded mobs spawners that can appear rarely in some structures in the dimension:</b></summary><blockquote>

- Some of Bumblezone's structures has mob spawners that typically are Spider or Cave Spider spawners. However, with certain mods on, a small number of these spawners may become spawners for the other mod's mobs! To see what mods and mobs these few randomly chosen spawners can become, see the entity tags below! The name of the files is used for what structure can have those modded mob spawners.

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/battle_cubes_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/battle_cubes_rare_spawner_type.json)

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/pollinated_stream_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/pollinated_stream_rare_spawner_type.json)

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/cell_maze_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/cell_maze_rare_spawner_type.json)

  - [https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/battle_cubes_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/battle_cubes_rare_spawner_type.json)

</blockquote></details>











<details>
<summary><b>🧥 Modded armor, Curios, and Trinkets that boosts Bee Armor's effects:</b></summary><blockquote>

- There are 4 pieces of bee armor in Bumblezone. These are:
  - Stingless Bee Helmet
  - Bumblebee Chestplate
  - Honeybee Leggings
  - Carpenter Bee Boots

- These armor each have their own abilities such as flight, mining below blocks, decreasing duration of certain negative effects, and highlighting bees. Putting on more of these armor at once will strengthen the abilities to make them faster, longer, or more powerful. But some modded bee-themed armors, curios, and trinkets also will count towards improving the abilities of Bumblezone's armor! These ability-enchaning items are defined in this item tag: [the_bumblezone:bee_armors/bz_armor_ability_enhancing_wearables](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/items/bee_armors/bz_armor_ability_enhancing_wearables.json)

-  Search `$the_bumblezone:bee_armors/bz_armor_ability_enhancing_wearables` in <a href="https://www.curseforge.com/minecraft/mc-mods/jei">JEI</a> and <a href="https://www.curseforge.com/minecraft/mc-mods/roughly-enough-items">REI</a> to see all bee wearables that can boost Bumblezone's bee armor's abilities in-game! <a href="https://www.curseforge.com/minecraft/mc-mods/emi">EMI</a> search requires `#the_bumblezone:bee_armors/bz_armor_ability_enhancing_wearables`

<details>
<summary><b>Forge mods:</b></summary><blockquote>

  - [Traveler's Backpack](https://www.curseforge.com/minecraft/mc-mods/travelers-backpack)'s Bee Backpack (Requires backpack to be in Curios/Trinkets slot. Enable Curios/Trinkets compat in Traveler's Backpack's config)

  - [Backpacked](https://www.curseforge.com/minecraft/mc-mods/backpacked)'s Honey themed Backpack (Requires backpack to be in Curios/Trinkets slot) Other backpack themes do not give the ability boost.

  - [Productive Bees](https://www.curseforge.com/minecraft/mc-mods/productivebees)'s Bee Nest Diamond Helmet.

  - [Queen Bee](https://www.curseforge.com/minecraft/mc-mods/queen-bee)'s Bee Antenna Helmet.

  - [Simple Hats](https://www.curseforge.com/minecraft/mc-mods/simplehats)'s Bee Hat.

  - [Dungeon Gear](https://www.curseforge.com/minecraft/mc-mods/dungeons-gear)'s Bee Nest and Beehive armor set along with their Buzzy Nest artifact.

  - [Dungeons Content](https://www.curseforge.com/minecraft/mc-mods/minecraft-dungeons-content)'s Bee Nest and Beehive armor set.

  - [Jonn's Trophies](https://www.curseforge.com/minecraft/mc-mods/jonns-trophies)'s Bee, Beehemoth, Bee Queen, or other Bee-based mob trophies on your head.

</blockquote></details>
<details>
<summary><b>Fabric/Quilt mods:</b></summary><blockquote>

  - [Traveler's Backpack](https://www.curseforge.com/minecraft/mc-mods/travelers-backpack-fabric)'s Bee Backpack (Requires backpack to be in Curios/Trinkets slot. Enable Curios/Trinkets compat in Traveler's Backpack's config)

  - [Backpacked](https://www.curseforge.com/minecraft/mc-mods/backpacked-fabric)'s Honey themed Backpack (Requires backpack to be in Curios/Trinkets slot) Other backpack themes do not give the ability boost.

  - [Simple Hats](https://www.curseforge.com/minecraft/mc-mods/simplehats)'s Bee Hat.

  - [MC Dungeons Armors](https://www.curseforge.com/minecraft/mc-mods/mcda)'s Bee Nest and Beehive armor set.

</blockquote></details>
</blockquote></details>










<details>
<summary><b>General Forge mod compats:</b></summary><blockquote>

<details>
<summary><b><a href="https://www.curseforge.com/minecraft/mc-mods/jei">JEI</a> and <a href="https://www.curseforge.com/minecraft/mc-mods/roughly-enough-items">REI</a></b></summary><blockquote>

- All of Bumblezone’s blocks, items, and fluids have an info page about them in both recipe viewer mods. Can see details of Bumblezone’s stuff while in-game!

- Bee Queen trades are visible in both recipe viewers mods! Left click on an item to see what trades gives that item. Right click on an item to see what rewards a trade will give you in exchange for the item. If you right click on the Bee Queen Spawn Egg, you can see all the Bee Queen trades!
</blockquote></details>

<details>
<summary><b>Friends and Foes - <a href="https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-forge">https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-forge</a></b></summary><blockquote>

- Bumblezone items will now appear in Friends and Foes's Beekeeper Villager's trades! This can be turned off in Bumblezone's mod compat config.
</blockquote></details>

<details>
<summary><b>Tropicraft - <a href="https://www.curseforge.com/minecraft/mc-mods/tropicraft">https://www.curseforge.com/minecraft/mc-mods/tropicraft</a></b></summary><blockquote>

- Tropibee will spawn randomly throughout Bumblezone and from Honeycomb Brood Blocks! Has config option for controlling rates or disabling this.

- Tropi Spider spawners can be found in some placing in the dimension.

- Cowktail will spawn Iris nearby if hit with Pollen Puff.
</blockquote></details>

<details>
<summary><b>Buzzier Bees - <a href="https://www.curseforge.com/minecraft/mc-mods/buzzier-bees">https://www.curseforge.com/minecraft/mc-mods/buzzier-bees</a></b></summary><blockquote>

- When right-clicking on Empty Honeycomb Brood Block with Bee Bottle in hand, the empty brood block will turn into a regular Honeycomb Brood Block with a larva! Also works with Dispensers. (Dispenser compat can be turned off in config for modpack automation balancing if needed)

- Buzzier Bees's Crystallized Honey and Honeycomb Tiles blocks will spawn throughout Bumblezone.

- Bee Queen will trade for lots of Buzzier Bees's items.

- See the mod compatibility config file in the config folder above the mod folder. There are lots of options about what compat to turn on or off for this mod and allows for turning off spawning Crystallized Honey and Honeycomb Tiles blocks throughout the dimension. The config has comments to explain what each config option is for.

</blockquote></details>

<details>
<summary><b>Beekeeper - <a href="https://www.curseforge.com/minecraft/mc-mods/beekeeper">https://www.curseforge.com/minecraft/mc-mods/beekeeper</a></b></summary><blockquote>

- Bumblezone items will now appear in Beekeeper's Beekeeper Villager's trades! This can be turned off in Bumblezone's mod compat config.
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

- See config for changing what Productive Bee's bees and combs that can spawn in The Bumblezone and their rates!

- See Bumblezone's mod compat config file to configure what Productive Bees mob and combs can spawn naturally in Bumblezone.

- Bee Queen will trade for lots of Productive Bees's items.

- Using a Bee Cage with a bee inside on an Empty Honeycomb Brood Block will empty the item and turn the block into a filled Honeycomb Brood Block with a bee larva inside! Can be done by hand or dispenser. (Dispenser compat can be turned off in config for modpack automation balancing if needed)

- Adult Productive Bees with their stinger still attached will drop the stinger upon death. Can be turned off in config if desired. The item drop is controlled by this loot table: [the_bumblezone:entities/bee_stinger_drops](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/loot_tables/entities/bee_stinger_drops.json)

<details>
<summary><b>Configuration options with Productive Bees compat</b></summary><blockquote>

- In 1.19.2, see the mod compatibility config file in the config folder above the mod folder. There are lots of options about what compat to turn on or off for this mod and what combs are allowed to spawn. The config has comments to explain what each config option is for.

- In 1.19.4, the mod compatibility config file has many options still but more fine-tuning options are now available by datapacking for spawning comb veins in Bumblezone. Here's the rundown:

  - Worldgen combs veins can be disabled by overriding this [the_bumblezone:productive_bees_combs](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/forge/src/main/resources/data/the_bumblezone/tags/worldgen/placed_feature/productive_bees_combs.json) PlacedFeature tag file, set replace to true, and remove the entry. 

  - You can change a comb's rarity and range in height that they spawn at by datapacking the files under [data/the_bumblezone/worldgen/placed_feature/productivebees/](https://github.com/TelepathicGrunt/Bumblezone/tree/1.19.4-Arch/forge/src/main/resources/data/the_bumblezone/worldgen/placed_feature/productivebees) folder. `minecraft:rarity_filter` state how rare it is to do a spawn attempt in the chunk which is calculated by 1/chance. Change of 3 is 1/3 which is one third chance of a chunk attempting to spawn comb vein. The height range is specified by `above_bottom` and `below_top`.  They work off of the bottom of the world and top of the world. So above bottom 50 and below top 100 means the comb can spawn between Y = 50 and Y = 155. `min_inclusive` final Y value must always be below `max_inclusive`'s final Y value.

  - The type of comb to spawn and how large the vein is can be controlled by datapacking the files under [data/the_bumblezone/worldgen/configured_feature/productivebees](https://github.com/TelepathicGrunt/Bumblezone/tree/1.19.4-Arch/forge/src/main/resources/data/the_bumblezone/worldgen/configured_feature/productivebees) folder. The state_nbt's type is the actual Productive Bee comb type to spawn.

 - All together, you can add more combs of your own by making a new ConfiguredFeature file with the type, a PlacedFeature file with the spawn rates and spawn height range, and then add the PlacedFeature to the [the_bumblezone:productive_bees_combs](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/forge/src/main/resources/data/the_bumblezone/tags/worldgen/placed_feature/productive_bees_combs.json) placedfeature tag file. Now the new combs will spawn in the dimension automatically!

</blockquote></details>

<br/>

</blockquote></details>

<details>
<summary><b>Resourceful Bees - <a href="https://www.curseforge.com/minecraft/mc-mods/resourceful-bees">https://www.curseforge.com/minecraft/mc-mods/resourceful-bees</a></b></summary><blockquote>

- Enderpearls thrown at their hive blocks or their Tier 1-4 Apairy will teleport you to The Bumblezone!

- Resourceful Bees's bees will also rarely spawn in The Bumblezone dimension from regular spawning or from Honeycomb Brood Blocks in the dimension. The spawnrates or complete disabling of this feature can be done in Bumblezone's config file. The types of bees that can spawn is controlled by these two entity tags:<br />[the_bumblezone:resourcefulbees/spawnable_from_chunk_creation](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/resourcefulbees/spawnable_from_chunk_creation.json)<br /> [the_bumblezone:resourcefulbees/spawnable_from_brood_block](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/resourcefulbees/spawnable_from_brood_block.json)

- Resourceful Bees's many Honeycomb variants will spawn in The Bumblezone dimension! Some combs spawn at different height ranges and rarity so explore around! The kinds of comb veins that can spawn are controlled by this worldgen placedfeature tag:<br /> [the_bumblezone:resourceful_bees_combs](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/worldgen/placed_feature/resourceful_bees_combs.json)

- Bee Dungeons can spawn many bright colored combs and some honeycomb variants can only spawn in Spider Infested Bee Dungeons! These combs are controlled by these block tags:<br /> [the_bumblezone:resourcefulbees/spawns_in_bee_dungeons](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/blocks/resourcefulbees/spawns_in_bee_dungeons.json)<br /> [the_bumblezone:resourcefulbees/spawns_in_spider_infested_bee_dungeons](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/blocks/resourcefulbees/spawns_in_spider_infested_bee_dungeons.json)

- See config for changing rates and broad disabling of these comb and bee spawning features.

- Bee Queen will trade for lots of Resourceful Bees's items.

- Using a Bee Jar with a bee inside on an Empty Honeycomb Brood Block will empty the item and turn the block into a filled Honeycomb Brood Block with a bee larva inside! Can be done by hand or dispenser. (Dispenser compat can be turned off in config for modpack automation balancing if needed)

- Adult Resourceful Bees with their stinger still attached will drop the stinger upon death. Can be turned off in config if desired. The item drop is controlled by this loot table: [the_bumblezone:entities/bee_stinger_drops](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/loot_tables/entities/bee_stinger_drops.json)

<details>
<summary><b>Configuration options with Resourceful Bees compat</b></summary><blockquote>

- See the mod compatibility config file in the config folder above the mod folder. There are lots of options about what compat to turn on or off for this mod. The config has comments to explain what each config option is for. There is also more fine-tuning options available with datapacking for how to spawn the comb veins in Bumblezone or disabling comb veins. Here's the rundown:

  - Worldgen combs veins can be disabled by overriding this [the_bumblezone:resourceful_bees_combs](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/worldgen/placed_feature/resourceful_bees_combs.json) PlacedFeature tag file, set replace to true, and remove the entry. 

  - You can change a comb's rarity and range in height that they spawn at by datapacking the files under [data/the_bumblezone/worldgen/placed_feature/resourcefulbees/](https://github.com/TelepathicGrunt/Bumblezone/tree/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/worldgen/placed_feature/resourcefulbees) folder. `minecraft:rarity_filter` state how rare it is to do a spawn attempt in the chunk which is calculated by 1/chance. Change of 3 is 1/3 which is one third chance of a chunk attempting to spawn comb vein. The height range is specified by `above_bottom` and `below_top`. They work off of the bottom of the world and top of the world. So above bottom 50 and below top 100 means the comb can spawn between Y = 50 and Y = 155. `min_inclusive` final Y value must always be below `max_inclusive`'s final Y value.

  - The type of comb to spawn and how large the vein is can be controlled by datapacking the files under [data/the_bumblezone/worldgen/configured_feature/resourcefulbees](https://github.com/TelepathicGrunt/Bumblezone/tree/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/worldgen/configured_feature/resourcefulbees) folder. The state's Name entry is the actual Resourceful Bee comb block to spawn.

 - All together, you can add more combs of your own by making a new ConfiguredFeature file with the type, a PlacedFeature file with the spawn rates and spawn height range, and then add the PlacedFeature to the [the_bumblezone:resourceful_bees_combs](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/worldgen/placed_feature/resourceful_bees_combs.json) PlacedFeature tag file. Now the new combs will spawn in the dimension automatically!

</blockquote></details>

<br/>

</blockquote></details>

<details>
<summary><b>Potion of Bees - <a href="https://www.curseforge.com/minecraft/mc-mods/potion-of-bees">https://www.curseforge.com/minecraft/mc-mods/potion-of-bees</a></b></summary><blockquote>

- Bee potions can be used to revive Empty Honeycomb Brood Blocks into the living larva form! Can be done by hand or with dispensers.

- Splash will revive brood blocks in a 3x3x3 area. Lingering will revive brood blocks in a 7x7x7 area.
</blockquote></details>

<details>
<summary><b>Queen Bee - <a href="https://www.curseforge.com/minecraft/mc-mods/queen-bee">https://www.curseforge.com/minecraft/mc-mods/queen-bee</a></b></summary><blockquote>

- This Queen Bee mod's Stinger item can be used to make or repair Stinger Spear.

- Their Bee Antenna Helmet item negates the effects of Wrath of the Hive by making Bees not be angry at player wearing the helmet even if they have the wrath effect. This item's effect can be disabled for Bumblezone's dimension in Queen Bee's config file.
</blockquote></details>

<details>
<summary><b>OpenBlocks Trophies - <a href="https://www.curseforge.com/minecraft/mc-mods/openblocks-trophies">https://www.curseforge.com/minecraft/mc-mods/openblocks-trophies</a></b></summary><blockquote>

<br/>

- When you befriend a Beehemoth so much that it becomes a Queen Beehemoth, OpenBlocks Trophies will reward you with the Queen Beehemoth trophy! You can only get this once as the advancement is not repeatable.

- Upon completing the Queen's Desire advancement line, OpenBlocks Trophies will reward you with the Bee Queen trophy right away! You can get more by repeating the Queen's Desire advancement line by resetting it at the Bee Queen.

<img src="https://user-images.githubusercontent.com/40846040/229974938-25da1451-3872-49bb-924a-9a2d21414f85.png" width="660" />
</blockquote></details>

<details>
<summary><b>Jonn's Trophies - <a href="https://www.curseforge.com/minecraft/mc-mods/jonns-trophies">https://www.curseforge.com/minecraft/mc-mods/jonns-trophies</a></b></summary><blockquote>

<br/>

- When you befriend a Beehemoth so much that it becomes a Queen Beehemoth, Jonn's Trophies will reward you with the Beehemoth trophy!

- Upon completing the Queen's Desire advancement line, Jonn's Trophies will reward you with the Bee Queen trophy right away! You can get more by repeating the Queen's Desire advancement line by resetting it at the Bee Queen.

- Wearing a Bee, Beehemoth, Bee Queen, or other Bee-based mob trophies on your head will contribute to boosting the abilities of Bumblezone's bee armors!

<img src="https://user-images.githubusercontent.com/40846040/233880819-dbc3c72a-f52d-420b-a514-73d827677c79.png" width="660" />
</blockquote></details>


<details>
<summary><b>Guns Without Roses Additions - <a href="https://www.curseforge.com/minecraft/mc-mods/guns-without-roses-additions">https://www.curseforge.com/minecraft/mc-mods/guns-without-roses-additions</a></b></summary><blockquote>

- Crafting 4 Honey Crystal Shards with 1 Gunpowder will create 32 Honey Crystal Bullets you can use for this gun mod! The bullets will inflict Wrath of the Hive effect to the shot victim. Watch them be swarmed with angry bees in Bumblezone dimension!
</blockquote></details>

<details>
<summary><b>Quark - <a href="https://www.curseforge.com/minecraft/mc-mods/quark">https://www.curseforge.com/minecraft/mc-mods/quark</a></b></summary><blockquote>

- Bumblezone's Honey Crystal Shield, Crystal Cannon, Stinger Spear, and Bee Armors will show up in Quark's Enchantment Tooltip when hovering over an Enchanted Book that can be applied to one of Bumblezone's tool!
</blockquote></details>

<details>
<summary><b>SlimyBoyos - <a href="https://www.curseforge.com/minecraft/mc-mods/slimyboyos">https://www.curseforge.com/minecraft/mc-mods/slimyboyos</a></b></summary><blockquote>

- Honey Slime will now pickup and hold an item until death!
</blockquote></details>

<details>
<summary><b>Supplementaries - <a href="https://www.curseforge.com/minecraft/mc-mods/supplementaries">https://www.curseforge.com/minecraft/mc-mods/supplementaries</a></b></summary><blockquote>

- Supplementaries's Sugar Block will transform any source water fluid that it touches into Bumblezone's Sugar Water fluid!

- Honey Slime can be lured and bred with Sugar Block.

- Bee Queen will randomize trade with many of Supplementaries's dyable items!
</blockquote></details>

<details>
<summary><b>Dreamland Biomes - <a href="https://www.curseforge.com/minecraft/mc-mods/dreamland-biomes">https://www.curseforge.com/minecraft/mc-mods/dreamland-biomes</a></b></summary><blockquote>

- Throwing an Enderpearl at the top portion of the Bumble Beast mob will teleport players to Bumblezone dimension!
&nbsp;Controlled by this entity tag: [the_bumblezone:enderpearl_teleporting/target_entity_hit_high](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/enderpearl_teleporting/target_entity_hit_high.json)

- Bee Queen will trade for the Bumble Block from Dreamland Biomes.
</blockquote></details>

<details>
<summary><b>Token Enchanter - <a href="https://www.curseforge.com/minecraft/mc-mods/token-enchanter">https://www.curseforge.com/minecraft/mc-mods/token-enchanter</a></b></summary><blockquote>

- Bumblezone's Enchantments can be crafted from tokens! See this file for what the recipe ingredients json are: [https://github.com/TelepathicGrunt/Bumblezone/tree/1.19.4-Arch/forge/src/main/resources/data/the_bumblezone/recipes/enchanted_token](https://github.com/TelepathicGrunt/Bumblezone/tree/1.19.4-Arch/forge/src/main/resources/data/the_bumblezone/recipes/enchanted_token)

- Comb Cutter is crafted from Gold Token + 5 honeycomb tagged items (not the block) + 1 Blaze Powder

- Potent Poison is crafted from Gold Token + 8 Poisonous Potatoes + 16 Spider Eyes

- Neurotoxins is crafted from Gold Token + 16 Fermented Spider Eye + 6 Pufferfish + 4 Lightning Rod + 1 Suspicious Stew

</blockquote></details>

<details>
<summary><b>Goodall - <a href="https://www.curseforge.com/minecraft/mc-mods/goodall">https://www.curseforge.com/minecraft/mc-mods/goodall</a></b></summary><blockquote>

<br/>

- Using a Bottled Bee item on an Empty Honeycomb Brood Block will empty the item and turn the block into a filled Honeycomb Brood Block with a bee larva inside! Can be done by hand or dispenser. (Dispenser compat can be turned off in config for modpack automation balancing if needed)
</blockquote></details>

<details>
<summary><b>Projectile Damage Attribute- <a href="https://www.curseforge.com/minecraft/mc-mods/projectile-damage-attribute">https://www.curseforge.com/minecraft/mc-mods/projectile-damage-attribute</a></b></summary><blockquote>

<br/>

- Added compat with this attribute mod with Bumblezone's Crystal Cannon. This means that if mods or datapacks add `projectile_damage:generic` attribute to any armor item or the Crystal Cannon, it'll now change the damage power of the weapon! Good for modpack customizing.
</blockquote></details>
</blockquote></details>











<details>
<summary><b>General Fabric/Quilt mod compats:</b></summary><blockquote>

<details>
<summary><b> <a href="https://www.curseforge.com/minecraft/mc-mods/jei">JEI</a>, <a href="https://www.curseforge.com/minecraft/mc-mods/roughly-enough-items">REI</a>, and <a href="https://www.curseforge.com/minecraft/mc-mods/emi">EMI</a></b></summary><blockquote>

- All of Bumblezone’s blocks, items, and fluids have an info page about them in all 3 recipe viewer mods. Can see details of Bumblezone’s stuff while in-game!

- Bee Queen trades are visible in all 3 recipe viewer mods! Left click on an item to see what trades gives that item. Right click on an item to see what rewards a trade will give you in exchange for the item. If you right click on the Bee Queen Spawn Egg, you can see all the Bee Queen trades!
</blockquote></details>

<details>
<summary><b>Friends and Foes - <a href="https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-quilt">https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-quilt</a></b></summary><blockquote>

- Bumblezone items will now appear in Friends and Foes's Beekeeper Villager's trades! This can be turned off in Bumblezone's mod compat config.
</blockquote></details>

<details>
<summary><b>Llamarama - <a href="https://www.curseforge.com/minecraft/mc-mods/llamarama">https://www.curseforge.com/minecraft/mc-mods/llamarama</a></b></summary><blockquote>

- Throwing an Enderpearl that hits the top portion of Llamarama's Bumble Llama's hitbox will teleport players to Bumblezone dimension!

- Controlled by this entity tag: [the_bumblezone:enderpearl_teleporting/target_entity_hit_high](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/enderpearl_teleporting/target_entity_hit_high.json)
</blockquote></details>

<details>
<summary><b>Charm - <a href="https://www.curseforge.com/minecraft/mc-mods/charm">https://www.curseforge.com/minecraft/mc-mods/charm</a></b></summary><blockquote>

- Honey Slime can be lured and bred with Sugar Block.
</blockquote></details>

<details>
<summary><b>SlimyBoyos - <a href="https://www.curseforge.com/minecraft/mc-mods/slimyboyos">https://www.curseforge.com/minecraft/mc-mods/slimyboyos</a></b></summary><blockquote>

- Honey Slime will now pickup and hold an item until death!
</blockquote></details>

<details>
<summary><b>Supplementaries - <a href="https://www.curseforge.com/minecraft/mc-mods/supplementaries">https://www.curseforge.com/minecraft/mc-mods/supplementaries</a></b></summary><blockquote>

- Supplementaries's Sugar Block will transform any source water fluid that it touches into Bumblezone's Sugar Water fluid!

- Honey Slime can be lured and bred with Sugar Block.

- Bee Queen will randomize trade with many of Supplementaries's dyable items!
</blockquote></details>

<details>
<summary><b>MC Dungeons Weapons - <a href="https://www.curseforge.com/minecraft/mc-mods/mcdw">https://www.curseforge.com/minecraft/mc-mods/mcdw</a></b></summary><blockquote>

- Bee Stinger from MC Dungeons Weapons mod can be used to craft and repair Bumblezone's Bee Stinger!
</blockquote></details>

<details>
<summary><b>MC Dungeons Armors - <a href="https://www.curseforge.com/minecraft/mc-mods/mcda">https://www.curseforge.com/minecraft/mc-mods/mcda</a></b></summary><blockquote>

- Throwing Enderpearl at a mob or armor stand wearing MC Dungeons Armors's Bee Nest/Beehive will teleport the thrower into Bumblezone dimension! Just be sure to hit where the armor actually is!

- Controlled by this item tag: [the_bumblezone:enderpearl_teleporting/target_armor](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/items/enderpearl_teleporting/target_armor.json)

</blockquote></details>

<details>
<summary><b>Goodall - <a href="https://www.curseforge.com/minecraft/mc-mods/goodall">https://www.curseforge.com/minecraft/mc-mods/goodall</a></b></summary><blockquote>

<br/>

- Using a Bottled Bee item on an Empty Honeycomb Brood Block will empty the item and turn the block into a filled Honeycomb Brood Block with a bee larva inside! Can be done by hand or dispenser. (Dispenser compat can be turned off in config for modpack automation balancing if needed)
</blockquote></details>

<details>
<summary><b>Projectile Damage Attribute- <a href="https://www.curseforge.com/minecraft/mc-mods/projectile-damage-attribute">https://www.curseforge.com/minecraft/mc-mods/projectile-damage-attribute</a></b></summary><blockquote>

<br/>

- Added compat with this attribute mod with Bumblezone's Crystal Cannon. This means that if mods or datapacks add `projectile_damage:generic` attribute to any armor item or the Crystal Cannon, it'll now change the damage power of the weapon! Good for modpack customizing.
</blockquote></details>
</blockquote></details>
</blockquote></details>






<details>
<summary><b>1.18.2 MC (Forge)</b></summary><blockquote>

<details>
<summary><b>Token Enchanter - <a href="https://www.curseforge.com/minecraft/mc-mods/token-enchanter">https://www.curseforge.com/minecraft/mc-mods/token-enchanter</a></b></summary><blockquote>

- Comb Cutter is crafted from Gold Token + 5 honeycomb tagged items (not the block) + 1 Blaze Powder

- Potent Poison is crafted from Gold Token + 8 Poisonous Potatoes + 16 Spider Eyes

- Neurotoxins is bugged as it asks for too many ingredients. Oops... You can fix this by datapack replacing this file to ask for 1 Suspicious Stew instead of 4: [https://github.com/TelepathicGrunt/Bumblezone/blob/1.18-Forge/src/main/resources/data/the_bumblezone/recipes/enchanted_token/neurotoxins.json](https://github.com/TelepathicGrunt/Bumblezone/blob/1.18-Forge/src/main/resources/data/the_bumblezone/recipes/enchanted_token/neurotoxins.json)
</blockquote></details>

<details>
<summary><b>Friends and Foes - <a href="https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-forge">https://www.curseforge.com/minecraft/mc-mods/friends-and-foes-forge</a></b></summary><blockquote>

- Bumblezone items will now appear in Friends and Foes's Beekeeper Villager's trades! This can be turned off in Bumblezone's mod compat config.
</blockquote></details>

<details>
<summary><b>Productive Bees - <a href="https://www.curseforge.com/minecraft/mc-mods/productivebees">https://www.curseforge.com/minecraft/mc-mods/productivebees</a></b></summary><blockquote>

- Enderpearls thrown at their hive blocks or their Expansion Boxes attached to a hive will now teleport you to The Bumblezone!

- Productive Bees's bees will also rarely spawn in The Bumblezone dimension from regular spawning or from Honeycomb Brood Blocks in the dimension. All of their types of bees have equal chances of spawning.

- Productive Bees's Honey Treat item has a 40% chance of removing the Wrath of the Hive effect from you when you feed the treats to bees unlike the Honey Bottle's 30% chance. The treat will also heal bees a lot more too!

- The Honey Treat can also be fed to Honeycomb Brood Blocks to grow the larva! In fact, there's a 20% chance the larva may grow two stages at a time instead of 1 when fed this item. 

- Productive Bees's many Honeycomb variants will spawn in The Bumblezone dimension! Some variants spawn at different Y levels. More rare combs may be high up in the dimension. Some only appear below sea level.

- Some honeycomb variants can only spawn in Spider Infested Bee Dungeons.

- See config for changing what Productive Bee's bees and combs that can spawn in The Bumblezone and their rates!

- See Bumblezone's mod compat config file to configure what Productive Bees mob and combs can spawn naturally in Bumbleone
</blockquote></details>

<details>
<summary><b>Pokecube AIO - <a href="https://www.curseforge.com/minecraft/mc-mods/pokecube-aoi">https://www.curseforge.com/minecraft/mc-mods/pokecube-aoi</a></b></summary><blockquote>

- Pokecube's Weedle, Combee, and Cutiefly evolution lines now spawn in Bumblezone! 

- Feeding Honey Brood Blocks will now have a chance of spawning a lvl 1 Weedle, Combee, or Cutiefly.

- See config for changing how commonly Pokecube's mobs spawn in The Bumblezone!
</blockquote></details>
</blockquote></details>






<details>
<summary><b>1.16.5 MC (Forge)</b></summary><blockquote>

<details>
<summary><b>Buzzier Bees - <a href="https://www.curseforge.com/minecraft/mc-mods/buzzier-bees">https://www.curseforge.com/minecraft/mc-mods/buzzier-bees</a></b></summary><blockquote>

- Crystallized Honey Block will be incorporated into the terrain generation above sea level! 

- Bee Dungeons and Spider Infested Bee Dungeons will now generate several random candles from Buzzier Bees including scented versions!

- With the Honey Wand, you can take/add honey from Filled Porous Honeycomb Blocks and Porous Honeycomb Blocks without angering bees. 

- The Honey Wand can also take honey from Honeycomb Brood Blocks but since you killed the larva, you get Wrath of the Hive effect and angry bees coming at you!

- You can feed bees with Sticky Honey Wand, Honey Apple, or Honey Bread and can calm angered bees.

- Using a Bottle of Bee item on a Empty Honeycomb Brood Block will revive the block into a stage 1 Honeycomb Brood Block. This can be done by hand or by a Dispenser facing the block.

- Buzzier Bees' custom Bee Nest and Bee Hive blocks can be used to teleport to Bumblezone dimension.

- Many Bumblezone items are added to Buzzier Bees's Apiarist villager now too!
</blockquote></details>

<details>
<summary><b>Caves and Cliffs Backport - <a href="https://www.curseforge.com/minecraft/mc-mods/caves-and-cliffs-backport">https://www.curseforge.com/minecraft/mc-mods/caves-and-cliffs-backport</a></b></summary><blockquote>

- Bee Dungeons and Spider Infested Bee Dungeons will now generate several random Caves and Cliffs Backport candles!
</blockquote></details>

<details>
<summary><b>Resourceful Bees - <a href="https://www.curseforge.com/minecraft/mc-mods/resourceful-bees">https://www.curseforge.com/minecraft/mc-mods/resourceful-bees</a></b></summary><blockquote>

- Enderpearls thrown at their hive blocks or their validated Apiary blocks will now teleport you to The Bumblezone!

- Resourceful Bees' will also rarely spawn in The Bumblezone dimension from regular spawning or from Honeycomb Brood Blocks in the dimension. All of their types of bees have equal chances of spawning.

- Resourceful Bees's Wax Block will spawn at the floor of the dimension sometimes and can be found in the caves and holes!

- Resourceful Bees's many Honeycomb variants will spawn in The Bumblezone dimension! Some honeycomb variants can only spawn in Spider Infested Bee Dungeons as well. Both dungeons can spawn Resourceful Bees Honey Block variants too.

- Bumblezone's Comb Cutter enchantment can be applied to Reosurceful Bee's Scraper tool! Newer versions of Resourceful Bees will allow Comb Cutter tools to be used to double their Beehive/Beenest outputs too.

- Many Bumblezone items are added to Buzzier Bees's BeeKeeper villager too!
</blockquote></details>

<details>
<summary><b>Productive Bees - <a href="https://www.curseforge.com/minecraft/mc-mods/productivebees">https://www.curseforge.com/minecraft/mc-mods/productivebees</a></b></summary><blockquote>

- Enderpearls thrown at their hive blocks or their Expansion Boxes attached to a hive will now teleport you to The Bumblezone!

- Productive Bees's bees will also rarely spawn in The Bumblezone dimension from regular spawning or from Honeycomb Brood Blocks in the dimension. All of their types of bees have equal chances of spawning.

- Productive Bees's Honey Treat item has a 40% chance of removing the Wrath of the Hive effect from you when you feed the treats to bees unlike the Honey Bottle's 30% chance. The treat will also heal bees a lot more too!

- The Honey Treat can also be fed to Honeycomb Brood Blocks to grow the larva! In fact, there's a 20% chance the larva may grow two stages at a time instead of 1 when fed this item. 

- Productive Bees's many Honeycomb variants will spawn in The Bumblezone dimension! Some variants spawn at different Y levels. More rare combs may be high up in the dimension. Some only appear below sea level.

- Some honeycomb variants can only spawn in Spider Infested Bee Dungeons.

- See config for changing what Productive Bee's bees and combs that can spawn in The Bumblezone and their rates!

- See Bumblezone's mod compat config file to configure what Productive Bees mob and combs can spawn naturally in Bumbleone
</blockquote></details>

<details>
<summary><b>Charm - <a href="https://www.curseforge.com/minecraft/mc-mods/charm">https://www.curseforge.com/minecraft/mc-mods/charm</a></b></summary><blockquote>

- Bee Dungeons and Spider Infested Bee Dungeons will have Charm candles!

- Many Bumblezone items are added to Charm's BeeKeeper villager too!
</blockquote></details>

<details>
<summary><b>Pokecube AIO - <a href="https://www.curseforge.com/minecraft/mc-mods/pokecube-aoi">https://www.curseforge.com/minecraft/mc-mods/pokecube-aoi</a></b></summary><blockquote>

- Pokecube's Weedle, Combee, and Cutiefly evolution lines now spawn in Bumblezone! 

- Feeding Honey Brood Blocks will now have a chance of spawning a lvl 1 Weedle, Combee, or Cutiefly.

- See config for changing how commonly Pokecube's mobs spawn in The Bumblezone!
</blockquote></details>

<details>
<summary><b>Potion of Bees - <a href="https://www.curseforge.com/minecraft/mc-mods/potion-of-bees">https://www.curseforge.com/minecraft/mc-mods/potion-of-bees</a></b></summary><blockquote>

- Their Potion of Bees item can be used to revive a Empty Honeycomb Brood Block into a stage 1, 2, or 3 Honeycomb Brood Block by right clicking or using a Dispenser!

- Their Splash Potion of Bees item can be thrown onto a Empty Honeycomb Brood Block to revive the block into a stage 1, 2, or 3 Honeycomb Brood Block! If you have the splash potion in a Dispenser facing the block, it'll revive the block without bees going everywhere.
</blockquote></details>

<details>
<summary><b>Carrier Bees - <a href="https://www.curseforge.com/minecraft/mc-mods/carrier-bees">https://www.curseforge.com/minecraft/mc-mods/carrier-bees</a></b></summary><blockquote>

- When Wrath of the Hive effect is on, Carrier Bees, Fumble Bees, and Bomble Bees will spawn between 10 and 30 blocks away from you and are angry!!

- If you are using a shield to block, the spawnrate of Bomble Bees increases! No cheesing with shields now!

- Carrier Bees will spawn holding an item! The items they can hold are the following (stuff higher on the list is more common):


  - Dandelion
  - Cornflower
  - Sunflower
  - Lily Of The Valley
  - Lilac
  - Rose Bush
  - Blue Orchid
  - Peony
  - Poppy
  - Allium
  - Azure Bluet
  - Oxeye Daisy
  - Orange Tulip
  - Pink Tulip
  - Red Tulip
  - White Tulip
  - Yellow Terracotta
  - Yellow Glazed Terracotta
  - Yellow Concrete
  - Yellow Concrete Powder
  - Yellow Banner
  - Yellow Bed
  - Yellow Carpet
  - Yellow Wool
  - Yellow Dye
  - Blaze Rod
  - Orange Terracotta
  - Orange Glazed Terracotta
  - Orange Concrete
  - Orange Concrete Powder
  - Orange Banner
  - Orange Bed
  - Orange Carpet
  - Orange Wool
  - Orange Dye
  - Honeycomb
  - Glowstone Dust
  - Magma Cream
  - Lantern
  - Jack O Lantern
  - Apple
  - Wheat
  - Hay Block
  - Horn Coral
  - Horn Coral Fan
  - Horn Coral Block
  - Pufferfish
  - Blaze Powder
  - Blaze Rod
  - Chorus Flower
  - Flower Pot
  - Brick
  - Clay Ball
  - Sponge
  - Lead
  - Bell
  - Spectral Arrow
  - Map
  - Music Disc 11
  - Music Disc 13
  - Music Disc Blocks
  - Golden Apple
  - Golden Carrot
  - Glistering Melon Slice
  - Gold Nugget
  - Golden Horse Armor
  - Golden Hoe
  - Golden Shovel
  - Golden Leggings
  - Diamond Horse Armor
  - Diamond Hoe
  - Diamond Shovel
  - Netherite Scrap
  - Netherite Hoe
  - Netherite Shovel
  - Turtle Egg
</blockquote></details>

<details>
<summary><b>Better Beekeeping - <a href="https://www.curseforge.com/minecraft/mc-mods/better-beekeeping">https://www.curseforge.com/minecraft/mc-mods/better-beekeeping</a></b></summary><blockquote>

- Their new Beehive block variants can be used to teleport to Bumblezone dimension!

- Feeding their honey bottle variants to bees can heal bees and could grant Protection of the Hive.
</blockquote></details>

<details>
<summary><b>Aurum's More Blocks (AMB) - <a href="https://www.curseforge.com/minecraft/mc-mods/amb-aurums-more-blocks">https://www.curseforge.com/minecraft/mc-mods/amb-aurums-more-blocks</a></b></summary><blockquote>

<br/>

- Sugar Infused Cobblestone and Sugar Infused Stone will get a slab, stairs, walls, pressure plate, and button form!

<img src="https://user-images.githubusercontent.com/40846040/229659256-2a9726a8-09ef-495d-85c1-7a4f198c3525.png" width="520" />

</blockquote></details>
</blockquote></details>


<br/>
<br/>
<br/>