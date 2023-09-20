# Behaviors of Bees within Bumblezone dimension! 🐝

_Note: Short summaries of **Protection of the Hive** and **Wrath of the Hive effect** info is also in the **Status Effect** section as well for quick reference._

<br />

- 🛡️ Bees can be fed Sugar Water Bottles and various honey based foods (like Honey bottles) to heal them and have a chance of giving you **Protection of the Hive** effect. (You can feed Honeycomb Brood Blocks as well for a chance of getting Protection effect!) **This Protection effect will remove Wrath of the Hive effect if you have it.**

  Search `$the_bumblezone:bee_feedable_items` in <a href="https://www.curseforge.com/minecraft/mc-mods/jei">JEI</a> and <a href="https://www.curseforge.com/minecraft/mc-mods/roughly-enough-items">REI</a> to see all feedable items in-game! <a href="https://www.curseforge.com/minecraft/mc-mods/emi">EMI</a> search requires `#the_bumblezone:bee_feedable_items`. You can add or remove items that can be fed to bees by overriding the [the_bumblezone:bee_feedable_items](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/items/bee_feedable_items.json) tags.

  - Feeding bees a Sugar Water Bottle has a 7% of granting you Protection of the Hive effect. 

  - Feeding the bee a Honey Bottle instead has a 30% chance of granting you Protection of the Hive effect.
  
  - Feeding a bee a Honey Bucket will fully heal the bee and put it and nearby bees into love mode (along with 80% chance of granting you Protection of the Hive effect) Feeding the Honey Bucket to a child bee will fully heal it and have a chance of growing it into an adult bee. 

  - Royal Jelly Bottle and Bucket also fully heals bees, grows baby bees into adults, and will always grant you Protection of the Hive effect.

  - Other tagged bee feedable items will have a 10% chance unless they have "honey" in the name, then they have 20% chance of giving the Protection of the Hive effect.

<br />

- 🛡️ When you have **Protection of the Hive** effect, nearby Bees will attack anyone who attacked you!

<br />

- 💢 Any mob or player damaging a Bee or Bee Queen in The Bumblezone dimension will get **Wrath of the Hive** effect and a bunch of angry bees coming after them. Same for destroying a Honeycomb Brood Block without Silk touch. (Hurting Beehemoth does not give Wrath unless changed by config)

  - 🛡️ If player has **Protection of the Hive**, the protection effect is lost and will prevent player from getting Wrath of the Hive for their action. A one time buffer against accidentally hurting bees

<br />

- 💢 Mining translucent Honey Blocks or taking honey from a Filled Porous Honeycomb Block (by using a Glass Bottle on it) will give you **Wrath of the Hive** effect. Entering a Cell Maze structure will give you the effect as well. 

  - 🛡️ If you have **Protection of the Hive** effect (limited time effect) or consumed an **Essence of the Bees** item (permanent effect), you will no longer get the wrath effect from the 3 triggers mentioned above! **Protection of the Hive** effect will stay on. (**Essence of the Bees** item info can be found in **Item** section)

  - 🛡️ (1.20+) Wearing Flower Headwear will prevent Cell maze from giving you Wrath of the Hive effect! This item will also make Wrath of the Hive effect from other sources wear off faster!

<br />

- 💢 Having **Wrath of the Hive** will turn the dimension's fog red, play Flight of the Bumblebee by Rimsky Korsakov, make nearby Honeycomb Brood Blocks grow and spawn bees much faster, and the dimension will spawn even more Bees nearby to hunt you down! Grab your Bane of Arthropod sword!

<br />

- 💢 Any arthropod mob without "bee" in the name, any pandas, and any bears will get a weak version of **Wrath of the Hive** and nearby Bees will attack them in The Bumblezone dimension. Many modded beetles, spiders, dragonflies, and bears will be affected. This can be changed by editing or overriding these entity tag files by datapack:

  - [the_bumblezone:bee_aggression_in_dimension/always_angry_at](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/bee_aggression_in_dimension/always_angry_at.json)

  - [the_bumblezone:bee_aggression_in_dimension/forced_calm_at](https://github.com/TelepathicGrunt/Bumblezone/blob/1.19.4-Arch/common/src/main/resources/data/the_bumblezone/tags/entity_types/bee_aggression_in_dimension/forced_calm_at.json)

<br />

- ✋ Right clicking a pollinated bee while holding Water Bottle, Sugar Water Bottle, Water Bucket, or Wet Sponge will unpollinated the bee and drops a Pollen Puff item. (Should work with modded bees too)

<br />

- ✋ While holding a Bee Stinger item, right clicking a bee without a stinger will put a stinger onto the bee! (Should work with modded bees too)

<br />

- 🐝 If you are lucky, you may find vanilla bees wearing special pajamas! Special thanks to Shy for making some pajamas! https://www.curseforge.com/minecraft/texture-packs/shy-trans-bee