# 🏭 Mob Farm

The Mob Farm is a powerful tool designed to efficiently extract loot from animals and mobs in
Minecraft. This mod provides a variety of unique capture items and also supports capture items from
other mods, making it versatile for all types of mob farming!

![Mob Farm](images/mob_farm.png)

## 📝 Key Features

- **⚡ Server-Friendly Performance**: Optimized for smooth gameplay on both client and server.
- **🤖 Automated Loot Collection**: Gathers mob drops automatically—no extra effort needed!
- **🔄 Support for Multiple Mob Catchers**: Use different Mob Catcher items with ease, including
  items from other mods.
- **⚙️ Fully Upgradable**: Enhance farm efficiency, increase output slots, and boost processing
  speed with various upgrades.
- **🔢 Tier-Based System**: Each tier unlocks new functionality and boosts output rates.

## 📊 Tier Levels

Mob Farms come in several tiers, each increasing in power and efficiency. The higher the tier, the
faster and more productive your farm becomes!

![Mob Farm Tiers](images/mob_farm_tiers.png)

- **Tier 0**: Basic farm with standard processing speed.
- **Tier 1**: Improved processing and better drop rates.
- **Tier 2**: Faster processing and even more output.
- **Tier 3**: Maximum processing speed and loot output, making it the ultimate choice for efficient
  farming!

## 🛠️ Setting Up the Mob Farm

![Mob Farm Screen](images/mob_farm_screen.png)

1. **Place the Mob Farm** anywhere in your world.
2. **Insert a Mob Capture Card or Mob Capture Item** by right-clicking the Mob Farm or opening the
   GUI.
3. **Add Upgrades** to boost the farm’s performance.
4. **Add Filters** to control which items are collected.
5. **Collect Drops** from the output slots as mobs are processed!

> **Optional**: Upgrade the output slots to expand your storage capacity!

## 🚀 Upgrades

Enhance your Mob Farm with various upgrades to customize your loot collection experience.

### 🛠️ General Enhancements

Upgrade your Mob Farm to maximize loot quality, speed, and efficiency.

![Enhancements](images/enhancements.png)

- **💰 Loot Enhancement**: Increases the quantity of drops from mobs.
- **🍀 Luck Enhancement**: Improves the quality and rarity of drops.
- **⏩ Speed Enhancement**: Boosts the processing speed by 6 ticks/sec, allowing the farm to work
  faster.

*Note:* General enhancements stack, so combining them amplifies their effects!

### ⚔️ Specialized Enhancements

These specialized upgrades bring unique benefits for specific use cases. They don’t stack, but
they’re perfect for targeted loot collection.

- **🧪 Experience Enhancement**: Adds experience bottle drops (only for mobs with >= 3 XP).
- **🐔 Egg Collector Enchantment**: Collects eggs from chickens.
- **🐑 Sheep Enchantment**: Shears sheep for wool drops.
- **🗡️ Sword Enchantment**: Enables mob drops as if killed by a player, giving player-based loot!

### Bee Enhancements

These upgrades are specifically designed for bee farming, enhancing the farm’s capabilities for
bee-related drops.

- **🐝 Honey Extractor Enhancement**:  Extracts honey bottles from processed bees.
- **🍯 Honey Harvester Frame Enhancement**: Collects honeycombs from processed bees.
- **🌼 Pollen Trap Enhancement**: Collects pollen to generate flowers or dyes.

### 📦 Output Slot Upgrades

The Mob Farm comes with multiple output slots for loot storage, which can be expanded as needed.

![Output Slots Upgrades](images/output_slot_upgrades.png)

- **Small Slot Upgrade**: Adds 3 extra output slots for more loot.
- **Big Slot Upgrade**: Adds 7 extra output slots for even greater capacity.

### 🔍 Filter Upgrades

Control which items the Mob Farm collects using the built-in filter system. Select general filters
to block out specific categories or add specific items for fine-tuned filtering.

![Filter Upgrades](images/filter_upgrades.png)

- **🚫 No Flower Filter**: Blocks all flower drops.
- **🚫 No Meat Filter**: Blocks all meat drops.

*Tip:* Add any specific item you want in the filter slots to customize exactly what gets filtered
out!

## 🌟 Special Mob Farms

### 🍀 Lucky Drop Farm

![Lucky Drop Farm](images/lucky_drop_farm.png)

The Lucky Drop Farm is a one-of-a-kind Mob Farm that specializes in generating rare and valuable
drops.
However, it comes with a twist: the farm damages the mob during processing, and there’s
always a chance the mob might break free!

The rarity of the drops is influenced by both the mob’s rarity and the farm’s tier, making it an
excellent choice for adventurous players looking to maximize their rewards.

⚠️ Warning: The Lucky Drop Farm is a high-risk, high-reward setup.
Careful planning and management are essential to make the most of its powerful potential
while avoiding surprises! 🎲

## 🔄 Automation

The Mob Farm can be seamlessly automated with hoppers and other redstone components. Connect output
slots to a hopper system to automatically transfer loot to your storage—hands-free collection for
the ultimate farming setup!

## 🏗️ How to Use Give Commands

To obtain a Mob Farm with a specific tier level directly in-game, you can use the `/give` command.
This command allows you to summon a customized Mob Farm item with the exact tier level and model you
want.

### Command Syntax

Use the following command format to get a Mob Farm with a particular tier and design:

```
1.18.1 - 1.20.1:
/give @p easy_mob_farm:<Mob_Farm_Name>{TierLevel:<Tier_Level>,CustomModelData:<Model_Data>}

1.21.1 - 1.21.3:
/give @p easy_mob_farm:<Mob_Farm_Name>[minecraft:custom_data={TierLevel:<Tier_Level>}, minecraft:custom_model_data=<Tier_Level>]

1.21.4 and above:
/give @p easy_mob_farm:<Mob_Farm_Name>[minecraft:custom_data={TierLevel:<Tier_Level>}]
```

- **`<Mob_Farm_Name>`**: The type of Mob Farm you want, such as `jungle_farm`, `desert_farm`, etc.
- **`<Tier_Level>`**: The tier level of the Mob Farm, ranging from basic to advanced tiers.
- **`<Model_Data>`**: Custom model data for visual differentiation between tiers.

### Example Command

To summon a Jungle-themed Mob Farm at Tier 1, use:

```
1.18.1 - 1.20.1:
/give @p easy_mob_farm:jungle_farm{TierLevel:1,CustomModelData:1}

1.21.1 - 1.21.3:
/give @p easy_mob_farm:jungle_farm[minecraft:custom_data={TierLevel:1}, minecraft:custom_model_data=1]

1.21.4 and above:
/give @p easy_mob_farm:jungle_farm[minecraft:custom_data={TierLevel:1}]
```

This command grants the player a Jungle Mob Farm with a basic Tier 1 design.
Adjust the `TierLevel` and `CustomModelData` values to get higher-tier versions or different model
appearances.
