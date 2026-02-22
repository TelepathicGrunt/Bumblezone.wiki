# Enchantment you may utilize on tools! 📕

<details>
<summary><b>Comb Cutter</b></summary><blockquote>

- Can be applied to Swords and Shears. (Can show up in Enchanting table for Swords)

  - Other items can be added to [`the_bumblezone:enchantable/comb_cutter`](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/item/enchantable/comb_cutter.json) item tag.

- Will make the tool mine all comb based blocks super fast! It will also mine wax, hive, and nest blocks slightly faster.

- Level 2 Comb Cutter will not show in Enchanting Table so either use Max Tier Crystalline Flower or combine 2 Level 1 Comb Cutters. Level 2 mines combs at an absurd speed.

- Can be used to double the Honeycomb output from Beehives and Bee Nests.

</blockquote></details>

<details>
<summary><b>Potent Poison</b></summary><blockquote>

- Can be applied to all trident-like items including Stinger Spear. (Can show up in Enchanting table)

  - Other items can be added to [`the_bumblezone:enchantable/potent_poison`](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/item/enchantable/potent_poison.json) item tag.

- Maximum level is 3 for this enchantment.

- When the weapon hits a non-undead mob, it inflicts a nasty poison effect on them. 

- The enchantment level increases duration and when at level 3, it increases the poison effect level. The poison effect levels and duration is stronger when on Stinger Spear than any other item.
</blockquote></details>

<details>
<summary><b>Neurotoxins</b></summary><blockquote>

- Only applies to Stinger Spear item. (Can show up in Enchanting table)

  - Other items can be added to [`the_bumblezone:enchantable/neurotoxins`](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/item/enchantable/neurotoxins.json) item tag

- Max enchantment level is **2**!

  - The max level for the enchantment can be raised or lowered by editing the `neurotoxinMaxLevel` config option. Note, existing items with higher Neurotoxin levels will not be retroactively fixed to be a lower level.

- Will cause the weapon to have a chance of causing Paralyzed Effect on non-undead mobs for **5** seconds per enchantment level. Also will not apply Paralyzed Effect on Iron Golem and Snow Golem.

  - Additional mobs can be made immune to this effect by adding them to the [the_bumblezone:paralyzed/immune](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/entity_type/paralyzed/immune.json) entity type tag. Can add `minecraft:player` to the tag to make players immune to Paralyzed effect.

  - Has a lower chance of paralyzing if the mob has more health remaining with 10% chance at its lowest.

  - Every hit that does not cause paralysis will increase the chance of the next hit causing paralysis.

  - Maximum possible duration for Paralyzed effect can be set with the `paralyzedMaxTickDuration` config option. Note, actions that re-apply Paralyzed effect will refresh the timer for it. 

- If on Stinger Spear, it'll cost 4 durability every time the spear hits a mob that is not immune to Paralyzed effect.
</blockquote></details>


<details>
<summary><b>Hive Lifeline (1.20+)</b></summary><blockquote>

- A treasure enchantment that can be applied to Bumblezone armor or to certain modded bee-themed armor. Only has 1 level.

  - Other eligible items can be added to [`the_bumblezone:enchantable/hive_lifeline`](https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/item/enchantable/hive_lifeline.json) item tag.

- Can be obtained from max tier Crystalline Flower, rarely in any Suspicious Pile of Pollen in Bumblezone dimension, or rarely in libraries in Buzzing Beepartment structure.

- Will not show in Enchanting Tables for balance reason.

- The enchantment will make it so that if the player takes damage from another entity, the damage will be moved to a nearby bee instead. The armor piece will then go into a brief cooldown where it cannot transfer damage.

  - Entities whose damage can bypass this enchantment can be added to this tag: <https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/entity_type/hive_lifeline/cannot_trigger_lifeline.json>

  - More bees or other entities to receive the transferred damage can be added to this tag: <https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/tags/entity_type/hive_lifeline/takes_player_damage.json>

  - Damage will not be transferred to entities that are invulnerable, have AI disabled, or are already dead/dying.

- Radius and cooldown timer can be changed in this file: <https://github.com/TelepathicGrunt/Bumblezone/blob/-/common/src/main/resources/data/the_bumblezone/enchantment/hive_lifeline.json>

</blockquote></details>
