# Enchantment you may utilize on tools! 📕

<details>
<summary><b>Comb Cutter</b></summary><blockquote>

- Can be applied to Swords and Shears

- Only 1 level but will make the tool mine all comb based blocks super fast! It will also mine wax, hive, and nest blocks slightly faster.

- Can be used to double the Honeycomb output from Beehives and Bee Nests.
</blockquote></details>

<details>
<summary><b>Potent Poison</b></summary><blockquote>

- Can be applied to all trident-like items including Stinger Spear. (Max enchantment level is 3)

- When the weapon hits a non-undead mob, it inflicts a nasty poison effect on them. 

- The enchantment level increases duration and when at level 3, it increases the poison effect level. The poison effect levels and duration is stronger when on Stinger Spear than any other item.
</blockquote></details>

<details>
<summary><b>Neurotoxins</b></summary><blockquote>

- Only applies to Stinger Spear item. 

- Max enchantment level is **2**! The max level for the enchantment can be raised or lowered by editing the `neurotoxinMaxLevel` config option. Note, existing items with higher Neurotoxin levels will not be retroactively fixed to be a lower level.

- Will cause the weapon to have a chance of causing Paralyzed Effect on non-undead mobs for **5** seconds per enchantment level. Also will not apply Paralyzed Effect on Iron Golem and Snow Golem. Additional mobs can be made immune to this effect by adding them to the [the_bumblezone:paralyzed/immune](https://github.com/TelepathicGrunt/Bumblezone/blob/1.20.x-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/paralyzed/immune.json) entity type tag. Can add `minecraft:player` to the tag to make players immune to Paralyzed effect.

- Has a lower chance of paralyzing if the mob has more health remaining with 10% chance at its lowest.

- Every hit that does not cause paralysis will increase the chance of the next hit causing paralysis.

- Maximum possible duration for Paralyzed effect can be set with the `paralyzedMaxTickDuration` config option. Note, actions that re-apply Paralyzed effect will refresh the timer for it. 

- If on Stinger Spear, it'll cost 4 durability every time the spear hits a mob that is not immune to Paralyzed effect.
</blockquote></details>