# Structures in Bumblezone! 🏰

<details>
<summary><b>Cell Maze</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222780938-b0623682-13e0-4796-a499-bc6f164157c1.png" width="525"/>

- Cell Maze structure can be found throughout the dimension just above sealevel and is easily located by right clicking the air with a Honey Compass that does not have the enchanted glint look. This structure is filled with many of Bumblezone's blocks and items along with tons of loot-filled Honey Cocoon blocks! Hidden in this structure are new bee armor with special effect!

- If you enter the structure without Protection of the Hive effect on or you have not yet consumed an Essence of the Bees in the past, then the structure will inflict Wrath of the Hive effect on you. Gotta keep feeding bees and brood blocks to keep the protection effect on!

- Hidden in the Honey Cocoon block in Cell Maze structure is a special Honey Compass that can locate the closest Throne Pillar structure! This special compass will have the name "Honey Compass - Throne Pillar!" The Honey Cocoons usually have a very low chance of having this special compass except for the armor stand rooms which makes the cocoons have a fairly decent chance of having the compass. (In 1.20+, the center room of Cell maze always has a Throne Compass 100% of the time)

- Some mob spawners in this structure might be set to spawn certain other mobs from other mods if they are on! You can see what non-vanilla mob the spawners have a low chance of spawning here: [https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/cell_maze_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/cell_maze_rare_spawner_type.json)

- **Note:** The Honey Cocoons in this structure has chances of spawning any `minecraft:flowers` tagged item. Flowers you don't want to spawn in these Honey Cocoon such as modded flowers that doesn't really work as loot can be disallowed by adding them to this item tag (This is already set to disallow Botania's Special flowers): [`the_bumblezone:structures/disallowed_flowers_in_cocoon_loot`](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/items/structures/disallowed_flowers_in_cocoon_loot.json)
</blockquote></details>

<details>
<summary><b>Throne Pillar</b></summary><blockquote>

<img src="https://github.com/TelepathicGrunt/Bumblezone/assets/40846040/d1f2dd1c-92dc-4e66-be3e-8d5f660a6102" width="525" />
<img src="https://user-images.githubusercontent.com/40846040/222781603-f2f9c3b9-38b5-4b4e-ab6e-6f52709df49e.png" width="525" />

- Throne Pillar structure spawns rarely throughout the dimension but can be located with a special Honey Compass you find in Cell maze structure. This special compass will have the name "Honey Compass - Throne Pillar!"

- Within this Throne Pillar structure is a Bee Queen! Ready to do the pleasure of trading with you!

  - If you go to a Throne Pillar that does not have a Bee Queen, the Honey Compasses locating the structure will respawn the Bee Queen. (Note, the compasses will become marked in your inventory if you enter the structure it was locating regardless of if the Bee Queen is there or not. And once marked, that compass cannot respawn the Bee Queen. You'll need a new fresh compass) This is controlled by the `beeQueenRespawning` config option.

- Entering this structure while being near a Bee Queen will give you Mining fatigue unless you consumed an Essence of the Bees.

- **Note:** The Honey Cocoons in this structure has chances of spawning any `minecraft:flowers` tagged item. Flowers you don't want to spawn in these Honey Cocoon such as modded flowers that doesn't really work as loot can be disallowed by adding them to this item tag (This is already set to disallow Botania's Special flowers): [`the_bumblezone:structures/disallowed_flowers_in_cocoon_loot`](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/items/structures/disallowed_flowers_in_cocoon_loot.json)
</blockquote></details>

<details>
<summary><b>Sempiternal Sanctums (1.20+)</b></summary><blockquote>

<img src="https://github.com/TelepathicGrunt/Bumblezone/assets/40846040/f54f3c8d-a8ad-49ad-8ceb-097875cf7524" width="525" />

- A massive endgame structure that comes in 6 colors of red, yellow, green, blue, purple, and white! It is best to only enter this structure after you beaten the Queen's Desire advancement line from the Bee Queen and had consumed the Essence of the Bees. (Once you consume Essence of the Bees, compasses to Sempiternal Sanctums will begin to spawn in unopened Honey Cocoons in this dimension!)

- Players who enter this structure too early will get an incredibly strong Mining Fatigue and will receive greater damage from Sentry Watchers in the structure. These players will also be unabled to trigger the endgame events at heart of structure.

- For players who had consumed Essence of the Bees, they will be able to enter more safely and can trigger the endgame events.

- At the top of the structure is a garden full of Rootmins on patrol. Flowers matching the structure's color will be spawned. Upon entering the hole in the center, the player can navigate a deadly maze full of Sentry Watchers and collect great loot! 

- But if the player manages to find their way into the center heart of the structure, they will find a awesome room with a colorful Essence Block in the center of the structure's color. Touching this Essence Block will trigger an arena event! Each sanctum has a different event and a different endgame reward item for beating said event. The events can be very difficult so come prepared!

- By default, these events can be repeated after winning. Set repeatableEssenceEvents to false in config to disable being able to repeat the event after winning.

- The endgame items that can be obtained from each sanctum are (See their entry in Item section for more info on them): 

  - Essence of Raging (red)

  - Essence of Radiance (yellow)

  - Essence of Life (green) 

  - Essence of Calming (blue)

  - Essence of Knowing (purple) 

  - Essence of Continuity (white) 

- Every arena has a time limit. Some arenas require you to survive till the clock runs out. Others require completing an objective before the time runs out. The time frame for the arenas can be changed by editing these config entries: `blueArenaTimeFrameInTicks`, `greenArenaTimeFrameInTicks`, `purpleArenaTimeFrameInTicks`, `redArenaTimeFrameInTicks`, `yellowArenaTimeFrameInTicks`, `whiteArenaTimeFrameInTicks`

- For the Blue Sanctum arena, you can modify the [`the_bumblezone:essence/calming_drowned_bonus_held_item`](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/items/essence/calming_drowned_bonus_held_item.json) item tag to make the Drowned enemies spawn with more or less kinds of mini loot items in their hands!

- Enemies that spawn in the Blue Sanctum arena can be controlled by these entity tags in this folder: [https://github.com/TelepathicGrunt/Bumblezone/tree/-/common/src/main/resources/data/the_bumblezone/tags/entity_types/essence/calming_arena](https://github.com/TelepathicGrunt/Bumblezone/tree/-/common/src/main/resources/data/the_bumblezone/tags/entity_types/essence/calming_arena)

  - **Note:** The enemies gets increasingly bigger health and attack boosts if the players manages to kill enemies at a too face pace for the arena in order to make the arena more balanced against modded overpowered gear.

- Enemies that spawn in the Red Sanctum arena can be controlled by these entity tags in this folder: [https://github.com/TelepathicGrunt/Bumblezone/tree/-/common/src/main/resources/data/the_bumblezone/tags/entity_types/essence/raging_arena](https://github.com/TelepathicGrunt/Bumblezone/tree/-/common/src/main/resources/data/the_bumblezone/tags/entity_types/essence/raging_arena)

  - **Note:** The enemies gets increasingly bigger health and attack boosts if the players manages to kill enemies at a too face pace for the arena in order to make the arena more balanced against modded overpowered gear.

- Enemies that spawn in the Yellow Sanctum arena can be controlled by these entity tags in this folder: [https://github.com/TelepathicGrunt/Bumblezone/tree/-/common/src/main/resources/data/the_bumblezone/tags/entity_types/essence/radiance_arena](https://github.com/TelepathicGrunt/Bumblezone/tree/-/common/src/main/resources/data/the_bumblezone/tags/entity_types/essence/radiance_arena)

- Rootmin that spawns in Green Sanctum arena can knock armor off player unless armor has Binding curse or item is in the tags here (Note, knocked off items will not despawn): [https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/items/essence/life_arena](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/items/essence/life_arena)

- Note, if the game is lagging, making it too difficult to hit the Rootmin's Dirt Pellet in midair back to it, you can instead craft a ton of Dirt Pellet items and throw those at the Rootmin to defeat it.

- The Cosmic Crystal Entity bosses that spawn in the White Sanctum arena can have its health adjusted by editing cosmicCrystalHealth in the config. See the [entities wiki page](https://github.com/TelepathicGrunt/Bumblezone/wiki/Entities-%F0%9F%90%BE) for more info on the Cosmic Crystal Entity.

- The [`the_bumblezone:essence/arena_does_not_replace`](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/blocks/essence/arena_does_not_replace.json) block tag can be used if you have a new graves mod whose block is getting lost when the arena event ends. Add the block to the tag and the blocks when places during the event will persistent to even after the event is over and arena despawns.

- The Sanctums themselves has a ton of tags for customizing what flowers, logs and leaves show up in them per sanctum type. See this folder for all options: [https://github.com/TelepathicGrunt/Bumblezone/tree/-/common/src/main/resources/data/the_bumblezone/tags/blocks/sempiternal_sanctum](https://github.com/TelepathicGrunt/Bumblezone/tree/-/common/src/main/resources/data/the_bumblezone/tags/blocks/sempiternal_sanctum)

- The rewards given when beating a Sempiternal Sanctum's arena can be increased or changed by datapack overriding the arena loot table files here: [https://github.com/TelepathicGrunt/Bumblezone/tree/-/common/src/main/resources/data/the_bumblezone/loot_table/gameplay/rewards](https://github.com/TelepathicGrunt/Bumblezone/tree/-/common/src/main/resources/data/the_bumblezone/loot_table/gameplay/rewards) 

- All entities spawned during the arena events will have one of the following tags applied to them. (Can be detected on the entity by doing `/tag <entity> list`)

  - `the_bumblezone.red_essence_arena`
  - `the_bumblezone.yellow_essence_arena`
  - `the_bumblezone.green_essence_arena`
  - `the_bumblezone.blue_essence_arena`
  - `the_bumblezone.purple_essence_arena`
  - `the_bumblezone.white_essence_arena`
</blockquote></details>

<details>
<summary><b>Hanging Garden</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222781722-7080599a-ebd2-4ed4-9552-fdbb45a693eb.png" width="525" />

- Hanging Gardens can be found throughout Bumblezone hanging around y = 128. These are a large structure that you can't miss when looking up! Some other structures might have a compass to this structure so keep your eyes peeled!

- The garden is made of several platforms filled with flowers and some birch trees. In the center of the large platforms is Crystalline Flower block. This structure has a large number of these Crystalline Flowers so leave some for friends to find and collect too!

- You may also find modded flowers spawning in this garden too! Most of the modded flowers are from the `minecraft:small_flowers` and `minecraft:tall_flowers` block tags. Sometimes you may even find modded leaves and logs in this structure! The tags that controls what blocks to use for the structure are:<br />[the_bumblezone:hanging_garden/allowed_flowers](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/blocks/hanging_garden/allowed_flowers.json)<br />[the_bumblezone:hanging_garden/allowed_tall_flowers](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/blocks/hanging_garden/allowed_tall_flowers.json) <br />[the_bumblezone:hanging_garden/allowed_leaves](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/blocks/hanging_garden/allowed_leaves.json)<br />[the_bumblezone:hanging_garden/allowed_logs](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/blocks/hanging_garden/allowed_logs.json)<br />[the_bumblezone:hanging_garden/forced_disallowed_flowers](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/blocks/hanging_garden/forced_disallowed_flowers.json)<br />[the_bumblezone:hanging_garden/forced_disallowed_tall_flowers](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/blocks/hanging_garden/forced_disallowed_tall_flowers.json)<br />[the_bumblezone:hanging_garden/forced_disallowed_leaves](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/blocks/hanging_garden/forced_disallowed_leaves.json)<br />[the_bumblezone:hanging_garden/forced_disallowed_logs](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/blocks/hanging_garden/forced_disallowed_logs.json)

- Hanging Garden will also spawn some extra bug mobs from other mods! Such as butterflies, snails, fireflies, or other small cute bug. This controlled by a entity tag called: [the_bumblezone:hanging_gardens/initial_spawn_entities](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/entity_types/hanging_garden/initial_spawn_entities.json) which you can use a datapack to add more mobs to!
</blockquote></details>

<details>
<summary><b>Battle Cubes</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222781794-615c0504-83ad-4d4f-9b5f-7de1972a4e29.png" width="525" />
<img src="https://user-images.githubusercontent.com/40846040/222781856-b4fc95a4-7fed-45fc-8358-5362a281c6d8.png" width="525" />

- Beware, this structure has become infested by spiders heavily to the point it is now a nest! But hidden through inside is decent loot! And if you are lucky, you might find a Throne Compass to a Throne Pillar structure!

- Only found along sealevel in open spaces. Some other structures might have a compass to this structure!

- Has Spider spawners with small chance of spawning Cave Spider spawners. Some mob spawners in this structure might be set to spawn certain other mobs from other mods if they are on! You can see what non-vanilla mob the spawners have a low chance of spawning here: [https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/battle_cubes_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/battle_cubes_rare_spawner_type.json)

- (1.20+) Has hidden Endermites in it somewhere...
</blockquote></details>

<details>
<summary><b>Honitel</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222781900-d6e4b729-0322-4277-85b5-3aea21e9e238.png" width="525" />

- Need a rest? Come by this tall bee hotel! Inside you will find many bees enjoying their stay at this fancy hotel. If you ruffle through their belongings, you might get lucky and find a Throne Compass to a Throne Pillar structure!

- Only found along sealevel in open spaces. Some other structures might have a compass to this structure!

- Has only 2 Crystalline Flowers on top floor.

- Spawns mainly red flowers. You may also find modded red flowers spawning in this structure too! The tags that controls what red flowers to spawn for the structure are:<br />[the_bumblezone:honitel/allowed_flowers](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/blocks/honitel/allowed_flowers.json)<br />[the_bumblezone:honitel/forced_disallowed_flowers](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/blocks/honitel/forced_disallowed_flowers.json)

- **Note:** The Honey Cocoons in this structure has chances of spawning any `minecraft:flowers` tagged item. Flowers you don't want to spawn in these Honey Cocoon such as modded flowers that doesn't really work as loot can be disallowed by adding them to this item tag (This is already set to disallow Botania's Special flowers): `the_bumblezone:structures/disallowed_flowers_in_cocoon_loot`
</blockquote></details>

<details>
<summary><b>Overgrown Flower</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222781964-25465e49-03a8-4664-8545-ec8ea6465626.png" width="525" />

- A very pretty but giant flower made of Glistering Honey Crystals with some honey fluid in the center. On the tips of the petals is a Crystalline Flower for a total of 8! Begin your RNG-free enchanting journey here!

- Only found in large Crystal Canyon areas. Some other structures might have a compass to this structure!
</blockquote></details>

<details>
<summary><b>Subway (1.20+)</b></summary><blockquote>

<img src="https://github.com/TelepathicGrunt/Bumblezone/assets/40846040/e2652cf3-f8f2-4fa6-8f76-afd7947660fa" width="525" />

- Even bees need a speedy route to work! Explore this massive tunnel made of concrete and glass for lots of loot and to get to places faster! 

- The loot is both rubbish and treasures left behind from all the travelers that has gone through this subway. Can you fight against the windy airflow to find everything?
</blockquote></details>

<details>
<summary><b>Gazebuzz Cluster (1.20+)</b></summary><blockquote>

<img src="https://github.com/user-attachments/assets/6891f6ff-2058-4822-8d6d-2bbb43530e76" width="525" />

- A fancy place of gatherings! Wonder what bees celebrate here...

- Fly your way between the many plaforms and see what puzzles and loot you can salvage here!

- You may find Bumblezone exclusive Music Discs one some uncommon platforms! Sometime a different mod's Music Disc might spawn. Search `$the_bumblezone:structures/gazebuzz_cluster_music_discs` in <a href="https://www.curseforge.com/minecraft/mc-mods/jei">JEI</a>, <a href="https://www.curseforge.com/minecraft/mc-mods/roughly-enough-items">REI</a>, and <a href="https://www.curseforge.com/minecraft/mc-mods/emi">EMI</a> to see all Music Discs that can spawn in Gazebuzz Cluster structure in-game!
</blockquote></details>

<details>
<summary><b>Goliath Honey Fountain (1.20+)</b></summary><blockquote>

<img src="https://github.com/user-attachments/assets/df04100f-dad8-4fe4-88dd-a49faa21d78a" width="525" />

- Flowing like a raging river, this fountain of honey is a magnificant sight to behold!

- Some say there's a hidden entrance to the interior but none could find it!
</blockquote></details>

<details>
<summary><b>Mite Fortress (1.20+)</b></summary><blockquote>

<img src="https://github.com/user-attachments/assets/a5007594-9c74-4f27-b083-d2c2a4830c15" width="525" />

- The evil Endmites have created a rift to flood the bee's dimension with endless waves of mites! This fortress has held up for years against the bee's attempt to purge this incursion!

- One of the harder structures to clear out and loot. Be careful as there are many spawners!
</blockquote></details>

<details>
<summary><b>Phantasm Aviary (1.20+)</b></summary><blockquote>

<img src="https://github.com/user-attachments/assets/affa6410-9b02-4a55-964f-29a010dffb3f" width="525" />

- A massive hanging building that houses and breeds Phantoms! Makes one wonder what Bees could've been doing with Phantoms...

- Check every nook and cranny from some ores!

- Special thanks to Biban_Auriu for donating this structure for Bumblezone to use!
</blockquote></details>

<details>
<summary><b>Bumbling Beepartments (1.20+)</b></summary><blockquote>

<img src="https://github.com/user-attachments/assets/39921de5-19e1-4f84-912b-b05751283f45" width="525" />

- A rare biome/structure hybrid! Visit the various apartment buildings in this bee city! There are gyms, flower shops, grocery stores, and even clothing shops here!

- The library rooms will spawn Chiseled Bookshelves randomly that can have a random enchantment at a random level. The enchantments that are possible to show up are these in this tag: <https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/enchantment/structures/bumbling_beepartments_library.json>

- **Note:** The Honey Cocoons in this structure has chances of spawning any `minecraft:flowers` tagged item. Flowers you don't want to spawn in these Honey Cocoon such as modded flowers that doesn't really work as loot can be disallowed by adding them to this item tag (This is already set to disallow Botania's Special flowers): `the_bumblezone:structures/disallowed_flowers_in_cocoon_loot`
</blockquote></details>

<details>
<summary><b>Ancient Hoops (1.20+)</b></summary><blockquote>

<img src="https://github.com/TelepathicGrunt/Bumblezone/assets/40846040/5fa9d927-1bbb-434f-804e-25068cd2ab0e" width="525" />

- Many old decaying pillars of wax with hoops at their ends that magically pulls air through! Their purpose has been lost to time...

- Some loot can be found at the top of the pillars but not much remains after all this time.
</blockquote></details>

<details>
<summary><b>Ancient Shrine (1.20+)</b></summary><blockquote>

<img src="https://github.com/TelepathicGrunt/Bumblezone/assets/40846040/9da1210e-fd04-4c28-a969-3782ec0dfba9" width="525" />

- A large flower-shaped temple filled with pollen to the brims! 

- Take a brush to this structure and see what the past residents left behind of their faith!
</blockquote></details>

<details>
<summary><b>Slime Ranch (1.20+)</b></summary><blockquote>

<img src="https://github.com/TelepathicGrunt/Bumblezone/assets/40846040/fb2dd569-524a-4bce-91ce-85f9e80c8ec3" width="525" />

- A Shepherd Villager got trapped in the Bumblezone dimension and made a living here instead!

- Stop by for some honey from the villager's Honey Slimes and do some trading! Might even find a diary hidden somewhere...
</blockquote></details>

<details>
<summary><b>Hive Temple</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222801159-d3121332-1623-4fe2-933f-e287d1a40029.png" width="525" />

- A small common structure that spawns throughout Bumblezone! Though its small size makes it difficult to actually find. In it, you will find some Honey Slimes hopping around and a few low-loot Honey Cocoons. The cocoons may have a Honey Compass pointing to a mystery structure nearby. Or might have a map!

- **Note:** The Honey Cocoons in this structure has chances of spawning any `minecraft:flowers` tagged item. Flowers you don't want to spawn in these Honey Cocoon such as modded flowers that doesn't really work as loot can be disallowed by adding them to this item tag (This is already set to disallow Botania's Special flowers): `the_bumblezone:structures/disallowed_flowers_in_cocoon_loot`
</blockquote></details>

<details>
<summary><b>Pollinated Streams</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222785023-47280b32-e15b-4bac-ad6a-f8f11ef53f6b.png" width="525" />

- A common structure that spawns on the surface of Pollinated Fields and Pollinated Pillar biomes. It is a raised platform of small pollen-filled tunnels with flowing Sugar Water. Rarely it may have a Cave Spider spawner pieces. Otherwise, nothing too crazy and mainly just a small pretty decor structure.

- Some mob spawners in this structure might be set to spawn certain other mobs from other mods if they are on! You can see what non-vanilla mob the spawners have a low chance of spawning here: [https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/pollinated_stream_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/pollinated_stream_rare_spawner_type.json)
</blockquote></details>

<details>
<summary><b>Bee House</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222782197-0cf65178-987d-4142-999e-e4e31476f0b6.png" width="525" />

- A cute bee shaped house of wool with a bee resident inside. The bee even has a bed and crafting table for the tired travelers. Stop by and say hi!

- **Note:** The Honey Cocoons in this structure has chances of spawning any `minecraft:flowers` tagged item. Flowers you don't want to spawn in these Honey Cocoon such as modded flowers that doesn't really work as loot can be disallowed by adding them to this item tag (This is already set to disallow Botania's Special flowers): `the_bumblezone:structures/disallowed_flowers_in_cocoon_loot`
</blockquote></details>

<details>
<summary><b>Candle Parkour</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222783253-73605f06-b827-46ff-ab8a-46bc1e255852.png" width="525" />

- Uncommon but a neat structure where you can put your parkour skills to the test and a get a small bit of loot! Found along sea level of the dimension.
</blockquote></details>

<details>
<summary><b>Stinger Spear Shrine</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222783164-2b44e820-8300-4d18-9038-c60d1a2f8520.png" width="525" />

- A tiny shrine with a collectable Stinger Spear in center that has a tiny bit of lore. Also has Smite 5 enchantment!
</blockquote></details>

<details>
<summary><b>Ice Monolith</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222785172-61c9b4c7-7b31-4fa6-b798-ed205623bd6a.png" width="525" />

- A strange oddity in this hive dimension. 3 bees and 3 Beehemoths are trapped frozen in ice! Free them!

- There are also 3 Lapis Blocks stuck inside.

- (1.20+) Some Ice Monoliths might contain Endermites and Phantoms trapped inside instead!

</blockquote></details>

<details>
<summary><b>Pirate Ship</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222783107-7b9a6b7d-27d6-4629-82a2-9053dd94acdc.png" width="525" />

- ARRR!!! Hijack this ship and collect the loot! The bees here all have pirate names. Some real names. Some fictional names from a popular pirate movie. But in the captain's quarters, you'll find they have a very nice small stash of gold! And in the belly of the ship is a Honey Compass that points to another structure!

- Can only be found in the Sugar Water Floor biome
</blockquote></details>

<details>
<summary><b>Dance Floor</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222783038-dccfaea4-f6ab-4767-96a5-70dfc906c13b.png" width="525" />

- A tiny stage ready for some grooving to happen! Check out the wardrobe behind you for a good costume to wear during the party!

- You will usually find Bumblezone exclusive Music Disc next to a Jukebox on the DJ platform. Sometime a different mod's Music Disc might spawn.  Search `$the_bumblezone:structures/dance_floor_music_discs` in <a href="https://www.curseforge.com/minecraft/mc-mods/jei">JEI</a>, <a href="https://www.curseforge.com/minecraft/mc-mods/roughly-enough-items">REI</a>, and <a href="https://www.curseforge.com/minecraft/mc-mods/emi">EMI</a> to see all Music Discs that can spawn in Dance Floor structure in-game!
</blockquote></details>

<details>
<summary><b>Cannon Range</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222782951-e658b8c7-fec6-4d41-b837-42bfa168c772.png" width="525" />

- Scattered rarely around sealevel for the dimension, you may stumble across this range for testing your aim with the Crystal Cannon or Bow with Stingers ammo. If your aim is true, you might get a nice small surprise!
</blockquote></details>

<details>
<summary><b>Honey Fountain</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222785211-de4dd829-c0f6-4a85-8d5d-063939cdd0a5.png" width="525" />

- Make a wish for this small fountain that spawns around sealevel for the dimension! Peer into the fountain and you might see something shine!

- Has a hidden Crystalline Flower in it.
</blockquote></details>

<details>
<summary><b>Honey Cave Room</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222782669-0cc07c5d-e5e0-46e8-a05a-3e0ac960f15d.png" width="525" />

- A difficult to find but common tiny structure that spawns in all Bumblezone biomes. It is a medium sized cave-like room with 2 Beehemoths in it, some Honey Cocoons, and some Honey Fluid. Otherwise, nothing too crazy and mainly just a hidden small decor structure.

- **Note:** The Honey Cocoons in this structure has chances of spawning any `minecraft:flowers` tagged item. Flowers you don't want to spawn in these Honey Cocoon such as modded flowers that doesn't really work as loot can be disallowed by adding them to this item tag (This is already set to disallow Botania's Special flowers): `the_bumblezone:structures/disallowed_flowers_in_cocoon_loot`
</blockquote></details>

<details>
<summary><b>Cherry Veteran Tree (1.20+)</b></summary><blockquote>

<img src="https://github.com/TelepathicGrunt/Bumblezone/assets/40846040/ef8667fe-f983-4cc6-a224-ca46035ae37f" width="525" />

- A giant Cherry Tree that has survived centuries! Spawns only in Floral Meadow biomes.

- Once in a while, this tree may have a large bee hive at its base.
</blockquote></details>

<details>
<summary><b>Bee Dungeons</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222782613-58c7bfe3-0384-43d4-8df1-a9d8c8b9da8a.png" width="525" />

- Not technically a structure (it is a feature like vanilla dungeons) but can be found in caves throughout Bumblezone

- They are filled with Honey Crystal Blocks, Sugar Water, and lit Candles! It also has lots of Honeycomb Brood Blocks and may have a Honey Cocoon block with items inside!

- **Note:** The Honey Cocoons in this structure has chances of spawning any `minecraft:flowers` tagged item. Flowers you don't want to spawn in these Honey Cocoon such as modded flowers that doesn't really work as loot can be disallowed by adding them to this item tag (This is already set to disallow Botania's Special flowers): `the_bumblezone:structures/disallowed_flowers_in_cocoon_loot`
</blockquote></details>

<details>
<summary><b>Spider Infested Bee Dungeons</b></summary><blockquote>

<img src="https://user-images.githubusercontent.com/40846040/222782529-52b9aeed-72d5-43bd-94a6-92439b7def6d.png" width="525" />

- Not technically a structure (it is a feature like vanilla dungeons) but can rarely be found in caves throughout Bumblezone. Much harder to find that regular Bee Dungeons

- They are filled with Honey Crystal Blocks, unlit Candles, Empty Honeycomb Brood Blocks, Cobwebs, Spider Spawner, and Cave Spider Spawners. Also may have a Honey Cocoon block with items inside. These dungeons can make a great XP, Spider Eyes, and String farm!

- Some mob spawners in this feature might be set to spawn certain other mobs from other mods if they are on! You can see what non-vanilla mob the spawners have a low chance of spawning here: [https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/spider_infested_bee_dungeon_rare_spawner_type.json](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/entity_types/structure_spawner_mobs/spider_infested_bee_dungeon_rare_spawner_type.json)
</blockquote></details>

<details>
<summary><b>Tree Dungeons (1.20+)</b></summary><blockquote>

<img src="https://github.com/TelepathicGrunt/Bumblezone/assets/40846040/8cc8d9ae-8afd-4b3b-a3c7-cb36fa332ae2" width="525" />

- Not technically a structure (it is a feature like vanilla dungeons) but can be found in caves in Hive Wall, Hive Pillar, and Pollinated Pillar biomes.

- They are small decorative roots with a Cherry Tree, flowers, and some Honey Cocoon with a tiny bit of loot! There are also 3 hidden Rootmins in here too...

- The flowers that spawn in this dungeon are controlled by these two block tags:
  - [https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/blocks/tree_dungeon/allowed_flowers.json](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/blocks/tree_dungeon/allowed_flowers.json)
  - [https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/blocks/tree_dungeon/forced_disallowed_flowers.json](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/blocks/tree_dungeon/forced_disallowed_flowers.json)

- **Note:** The Honey Cocoons in this structure has chances of spawning any `minecraft:flowers` tagged item. Flowers you don't want to spawn in these Honey Cocoon such as modded flowers that doesn't really work as loot can be disallowed by adding them to this item tag (This is already set to disallow Botania's Special flowers): `the_bumblezone:structures/disallowed_flowers_in_cocoon_loot`
</blockquote></details>

<details>
<summary><b>Floaters (1.20+)</b></summary><blockquote>

<img src="https://github.com/TelepathicGrunt/Bumblezone/assets/40846040/5faf42d6-75b8-48be-bcca-c22e9a831226" width="525" />
<img src="https://github.com/TelepathicGrunt/Bumblezone/assets/40846040/08ec4fef-b54d-4648-b13a-9bbb7122462b" width="425" />

- Not technically a structure (it is a feature like vanilla dungeons) but can rarely be found floating in mid-air throughout Bumblezone or crashed in the ground. However, they spawn crazy dense in Howling Constructs biome!

- Intact floating discs comes in a varianty of colors for its Luminescent Wax blocks and might also have a Honey Cocoon in the center with a tiny bit of loot. Crashed ones never have any loot.

- However magical these Floaters might seem, their history is even more mysterious...
</blockquote></details>

<details>
<summary><b>Gear Columns (1.20+)</b></summary><blockquote>
<img src="https://github.com/TelepathicGrunt/Bumblezone/assets/40846040/d0e49882-f57a-4cd7-9560-fbec4d8298dd" width="500" />
<img src="https://github.com/TelepathicGrunt/Bumblezone/assets/40846040/b4ddfc0c-953e-42e1-8c91-238806659fb2" width="494" />

- Not technically a structure (it is a feature like vanilla dungeons) but these small pillars can sometimes be found in Floral Meadow and Crystal Canyon biomes!

- In Floral Meadow biome, the Gear Column holds 4 Flower Headwear in different colors!

- In Crystal Canyon biome, the Gear Column holds 2 Crystal Cannons and 2 Bee Cannons!
</blockquote></details>

<details>
<summary><b>Hive Voyager (1.20+)</b></summary><blockquote>

<img src="https://github.com/user-attachments/assets/7bb01076-619d-4264-897c-4964ee804ad6" width="525" />

- Not technically a structure (it is a feature like vanilla dungeons) but can be found flying in mid-air throughout Bumblezone

- Inside, you will find an adventurous bee piloting this tiny helicopter! Open up its Honey Cocoon to find several Honey Compasses pointing to structures! If you had consumed Essence of the Bees in past, this cocoon is guaranteed to have a Honey Compass pointing to a Sempiternal Sanctum.
</blockquote></details>

<details>
<summary><b>Ore Balloon (1.20+)</b></summary><blockquote>

<img src="https://github.com/user-attachments/assets/e160b035-8618-4596-ac86-8e3f7e9600cf" width="525" />

- Not technically a structure (it is a feature like vanilla dungeons) but can be found floating in mid-air throughout Bumblezone!

- A tiny balloon holding 1 ore and a long burning Smoker! It can hold Coal Ore, Iron Ore, Lapis Ore, Redstone Ore, Gold Ore, Emerald Ore, or Diamond Ore. Some ores are more rare than others. Additional ores or disabling of ores can be done by datapacking this file: [data/the_bumblezone/worldgen/processor_list/ore_balloon.json](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/worldgen/processor_list/ore_balloon.json)

- Some bees must had constructed this balloon to carry ores throughout the dimension. Surely they won't mind if you borrow the ore for yourself! 
</blockquote></details>

<details>
<summary><b>Fungus Spore (1.20+)</b></summary><blockquote>

<img src="https://github.com/user-attachments/assets/f3351654-351d-4942-b277-9ce31ad4dc3f" width="525" />

- Not technically a structure (it is a feature like vanilla dungeons) but can be found throughout Bumblezone!

- A spore from an unknown fungus that has landed in the home of bees. Can be a source of Mushroom Stem, Brown Mushroom, Hanging Roots, and Shroomlight in the Bumblezone dimension.
</blockquote></details>
