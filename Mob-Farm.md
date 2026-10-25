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

<details>
  <summary>Tier Progression Configuration</summary>

By default, players can craft any tier directly. To enforce a logical upgrade path (Tier 0 → Tier
1 → Tier 2 → Tier 3), enable the following setting in
`config/easy_mob_farm/mob_farm.cfg`:

```properties
enforceLogicalTierProgression=true
```

Additionally, existing Mob Farm blocks can be **upgraded in-place** to a higher tier using upgrade
recipes, without needing to break and rebuild the farm. This feature can be toggled with:

```properties
enableMobFarmUpgradeRecipes=true
```

The upgrade recipe surrounds the farm with the material of the next tier and keeps the farm type:

![Mob Farm Tier Upgrade Recipe](images/recipes/mob_farm/tier_upgrade.png)

</details>

## 🛠️ Crafting Mob Farms

To craft a Mob Farm, you first need to create a **Mob Farm Template** at the desired tier level.
Once you have the template, you can craft different types of Mob Farms tailored to specific biomes,
mobs, and functions.

**Tier 0 Mob Farm Template**<br>
![Tier 0 Mob Farm Template Recipe](images/recipes/mob_farm_template/mob_farm_template_tier0.png)

**Tier 1 Mob Farm Template**<br>
![Tier 1 Mob Farm Template Recipe](images/recipes/mob_farm_template/mob_farm_template_tier1.png)

**Tier 2 Mob Farm Template**<br>
![Tier 2 Mob Farm Template Recipe](images/recipes/mob_farm_template/mob_farm_template_tier2.png)

**Tier 3 Mob Farm Template**<br>
![Tier 3 Mob Farm Template Recipe](images/recipes/mob_farm_template/mob_farm_template_tier3.png)

## 🌾 Mob Farm Types

Below is a list of all available Mob Farms, each designed for specific environments and mob types:

- **🐄 Animal Plains Farm**  
  *Farm designed for plains animals, perfect for livestock mobs.*
- **🍯 Bee Hive Farm**  
  *Specialized farm for bee mobs and honey collection.*
- **🏜️ Desert Farm**
  *Farm optimized for desert creatures, suited for arid mobs.*
- **🌌 End Farm**  
  *Farm tailored for End mobs, ideal for endermen and shulkers.*
- **⛏️ Iron Golem Farm**  
  *Farm tailored for iron golems, ideal for golem creatures.*
- **🌴 Jungle Farm**  
  *Ideal for jungle creatures, supporting exotic and tropical mobs.*
- **🍀 Lucky Drop Farm**  
  *Farm designed for lucky drops, perfect for rare item mobs.*
- **👹 Monster Plains Cave Farm**  
  *Focused on plains monsters, including common hostile mobs.*
- **🔥 Nether Fortress Farm**  
  *Farm tailored for Nether mobs, ideal for fortress creatures.*
- **🌋 Nether Wastes Farm**  
  *Farm for the open Nether, suited for piglins, hoglins and ghasts.*
- **🌊 Ocean Farm**  
  *Designed for oceanic creatures, suited for water-based mobs.*
- **🌾 Swamp Farm**  
  *Perfect for swamp creatures, supporting marsh-dwelling mobs.*
- **✨ Creative Mob Farm**  
  *A maximum-tier farm available in creative mode, perfect for testing and administrative use.*

<details>
  <summary>Show Crafting Recipes</summary>

**🐄 Animal Plains Farm**<br>
![Animal Plains Farm Recipe](images/recipes/mob_farm/animal_plains_farm.png)

**🍯 Bee Hive Farm**<br>
![Bee Hive Farm Recipe](images/recipes/mob_farm/bee_hive_farm.png)

**🏜️ Desert Farm**<br>
![Desert Farm Recipe](images/recipes/mob_farm/desert_farm.png)

**🌌 End Farm**<br>
![End Farm Recipe](images/recipes/mob_farm/end_farm.png)

**⛏️ Iron Golem Farm**<br>
![Iron Golem Farm Recipe](images/recipes/mob_farm/iron_golem_farm.png)

**🌴 Jungle Farm**<br>
![Jungle Farm Recipe](images/recipes/mob_farm/jungle_farm.png)

**🍀 Lucky Drop Farm**<br>
![Lucky Drop Farm Recipe](images/recipes/mob_farm/lucky_drop_farm.png)

**👹 Monster Plains Cave Farm**<br>
![Monster Plains Cave Farm Recipe](images/recipes/mob_farm/monster_plains_cave_farm.png)

**🔥 Nether Fortress Farm**<br>
![Nether Fortress Farm Recipe](images/recipes/mob_farm/nether_fortress_farm.png)

**🌋 Nether Wastes Farm**<br>
![Nether Wastes Farm Recipe](images/recipes/mob_farm/nether_wastes_farm.png)

**🌊 Ocean Farm**<br>
![Ocean Farm Recipe](images/recipes/mob_farm/ocean_farm.png)

**🌾 Swamp Farm**<br>
![Swamp Farm Recipe](images/recipes/mob_farm/swamp_farm.png)
</details>

Crafting the right farm for the right environment will maximize your mob farming efficiency and help
you gather resources faster!

## 🛠️ Setting Up the Mob Farm

![Mob Farm Screen](images/mob_farm_screen.png)

1. **Place the Mob Farm** anywhere in your world.
2. **Insert a Mob Capture Card or Mob Capture Item** by right-clicking the Mob Farm or opening the
   GUI.
3. **Add Upgrades** to boost the farm’s performance.
4. **Add Filters** to control which items are collected.
5. **Collect Drops** from the output slots as mobs are processed!

> Note: There are no restrictions for which mob could be used in which mob farm.
> However, there are bonus drops for using the correct mob in the correct mob farm.
> See the [Bonus Drops](#-bonus-drops) section for more information.
>
> 💡 **Dimension and biome**: A Mob Farm works in every dimension and biome, and the dimension the
> mob was caught in does not change its drops. Only the farm type, the tier level and the
> enhancements do. If a data pack uses biome-dependent loot conditions, the biome at the position of
> the farm is used.

**Optional**: Upgrade the output slots to expand your storage capacity!

> 💡 **Slot hints**: Empty mob, enhancement, filter and upgrade slots show faded example items that
> rotate every few seconds, so you can see at a glance what belongs into each slot. Hovering a slot
> also explains what it is used for.

![Mob Farm Slot Hints](images/mob_farm_slot_hints.png)

### 📊 Loot Drop Overview & Enhancement Recommendations

The Mob Farm screen displays a **loot drop overview** based on the captured mob, showing all
possible drops and their approximate chances. It also provides **enhancement recommendations**
tailored to the specific mob, helping you choose the best upgrades for maximum efficiency. Hover the
bag icon on the left side of the screen to open it:

![Loot Drop Info](images/mob_farm_loot_drop_info.png)

With **JEI** installed, the same overview is available as a **Mob Farm** category: look up a Mob
Capture Card or a Mob Farm block to see the drops, the bonus drops and the hints for that mob.

> 💡 The loot drop overview is a sample of the loot table, not a full listing. For exact drop
> chances, loot conditions and looting levels, install
> [Advanced Loot Info](https://www.curseforge.com/minecraft/mc-mods/advanced-loot-info).

### 🎨 Screen Themes

The Mob Farm screen comes with seven themes. Click the block icon in the bottom right corner of the
screen to cycle through them:

![Mob Farm Theme Button](images/mob_farm_theme_button.png)

![Mob Farm Screen Themes](images/mob_farm_screen_themes.png)

| Theme          | ID           | Look                                               |
|----------------|--------------|----------------------------------------------------|
| **Technology** | `technology` | Default theme with a dark metal panel and displays |
| **Original**   | `technical`  | The machine look of the previous versions          |
| **Classic**    | `classic`    | Plain vanilla-style screen with labeled slots      |
| **Rustic**     | `rustic`     | Wood and vines, fits medieval builds               |
| **Dark**       | `dark`       | Dark deepslate look with a vertical progress bar   |
| **Steampunk**  | `steampunk`  | Brass and copper with a mechanical gauge           |
| **Create**     | `create`     | Andesite-style screen for Create builds            |

<details>
  <summary>Show Themes in Full Size</summary>

**Technology**<br>
![Technology Theme](images/themes/technology.png)

**Original**<br>
![Original Theme](images/themes/technical.png)

**Classic**<br>
![Classic Theme](images/themes/classic.png)

**Rustic**<br>
![Rustic Theme](images/themes/rustic.png)

**Dark**<br>
![Dark Theme](images/themes/dark.png)

**Steampunk**<br>
![Steampunk Theme](images/themes/steampunk.png)

**Create**<br>
![Create Theme](images/themes/create.png)
</details>

The theme is a client-side setting and applies to every Mob Farm you open. It is stored in the
`client.cfg` configuration file and can also be changed there:

```properties
mobFarmScreenTheme=technology
```

## 🚀 Upgrades

Enhance your Mob Farm with various upgrades to customize your loot collection experience.

### 🛠️ General Enhancements

Upgrade your Mob Farm to maximize loot quality, speed, and efficiency.

![Enhancements](images/enhancements.png)

- **💰 Loot Enhancement**: Increases the quantity of drops from mobs (additional loot roll).
- **🍀 Luck Enhancement**: Improves the quality and rarity of drops (increase loot luck).
- **⏩ Speed Enhancement**: Boosts the processing speed by 6 ticks/sec, allowing the farm to work
  faster.

<details>
  <summary>Show Crafting Recipes</summary>

**💰 Loot Enhancement**<br>
![Loot Enhancement Recipe](images/recipes/upgrade/loot_enhancement.png)

**🍀 Luck Enhancement**<br>
![Luck Enhancement Recipe](images/recipes/upgrade/luck_enhancement.png)

**⏩ Speed Enhancement**<br>
![Speed Enhancement Recipe](images/recipes/upgrade/speed_enhancement.png)
</details>

*Note:* General enhancements stack, so combining them amplifies their effects!

### ⚔️ Specialized Enhancements

These specialized upgrades bring unique benefits for specific use cases. They don’t stack, but
they’re perfect for targeted loot collection.

- **🧪 Experience Enhancement**: Adds experience bottle drops (only for mobs with >= 3 XP).
- **🐔 Egg Collector Enhancement**: Collects eggs from chickens.
- **🐑 Sheep Enhancement**: Shears sheep for wool drops.
- **🗡️ Sword Enhancement**: Enables mob drops as if killed by a player, giving player-based loot!
- **🔪 Knife Enhancement**: Provides additional butchering drops from animals and fish (raw meat,
  fish, etc.), compatible with Farmer's Delight mod!
- **🥛 Milk Extractor Enhancement**: Collects milk from cows into milk bottles.
- **⚡ Creative Speed Enhancement**: Maximizes processing speed instantly (creative mode only).

<details>
  <summary>Show Crafting Recipes</summary>

**🧪 Experience Enhancement**<br>
![Experience Enhancement Recipe](images/recipes/upgrade/experience_enhancement.png)

**🐔 Egg Collector Enhancement**<br>
![Egg Collector Enchantment Recipe](images/recipes/upgrade/egg_collector.png)

**🐑 Sheep Enhancement**<br>
![Sheep Enchantment Recipe](images/recipes/upgrade/sheep_enhancement.png)

**🗡️ Sword Enhancement**<br>
![Sword Enchantment Recipe](images/recipes/upgrade/sword_enhancement.png)

**🗡️ Knife Enhancement**<br>
![Knife Enchantment Recipe](images/recipes/upgrade/knife_enhancement.png)

**🥛 Milk Extractor Enhancement**<br>
![Milk Extractor Enchantment Recipe](images/recipes/upgrade/milk_extractor.png)
</details>

### 🐝 Bee Enhancements

These upgrades are specifically designed for bee farming, enhancing the farm’s capabilities for
bee-related drops.

- **🐝 Honey Extractor Enhancement**:  Extracts honey bottles from processed bees.
- **🍯 Honey Harvester Frame Enhancement**: Collects honeycombs from processed bees.
- **🌼 Pollen Trap Enhancement**: Collects pollen to generate flowers or dyes.

<details>
  <summary>Show Crafting Recipes</summary>

**🐝 Honey Extractor Enhancement**<br>
![Honey Extractor Enhancement Recipe](images/recipes/upgrade/honey_extractor.png)

**🍯 Honey Harvester Frame Enhancement**<br>
![Honey Harvester Frame Enhancement Recipe](images/recipes/upgrade/honey_harvester_frame.png)

**🌼 Pollen Trap Enhancement**<br>
![Pollen Trap Enhancement Recipe](images/recipes/upgrade/pollen_trap.png)
</details>

### 🐸 Frog Catalysts Enhancement

**Frog Catalysts** are special drops that can be used in the Mob Farm to produce **Frog Lights**.

When a **frog is processed inside a Mob Farm**, it has a **2.5% chance** to drop a **Frog Catalyst
**, depending on its type:

* **Temperate Frog** → Temperate Frog Catalyst
* **Warm Frog** → Warm Frog Catalyst
* **Cold Frog** → Cold Frog Catalyst

Once you’ve obtained a Frog Catalyst, you can combine it with a **Magma Cube** in any Mob Farm. This
triggers a special processing interaction that results in one or more **Frog Lights**, depending on
the frog type and catalyst used.

> ✅ This feature works in all vanilla-compatible Mob Farms and does **not** require additional setup
> or configuration.

> 🧩 Mods like [Swampier Swamps](https://www.curseforge.com/minecraft/mc-mods/swampier-swamps) may
> add **new frog types** that drop their own **custom Frog Catalysts** and unlock **new Frog Light
colors**, fully supported through Easy Mob Farm's mod integration system.

#### ▶️ Watch It in Action

[![Frog Light Showcase](https://img.youtube.com/vi/69DWXMEBIWA/0.jpg)](https://youtu.be/69DWXMEBIWA)

This video demonstrates the entire Frog Catalyst system, including:

* How to catch and farm frogs
* How Frog Catalysts are dropped
* How to process them with Magma Cubes
* What kinds of Frog Lights are created
* How modded frogs expand this system

### ⚙️ Enhancement Configuration

Each enhancement can be individually **enabled or disabled** and its power can be fine-tuned through
the `config/easy_mob_farm/mob_farm.cfg` configuration file. Disabling an enhancement hides its
crafting recipe and prevents it from being used.

**Enable/Disable Settings:**

| Setting                                | Default | Description                              |
|----------------------------------------|---------|------------------------------------------|
| `enableSpeedEnhancement`               | `true`  | Enable speed enhancement                 |
| `enableLootEnhancement`                | `true`  | Enable loot enhancement                  |
| `enableLuckEnhancement`                | `true`  | Enable luck enhancement                  |
| `enableSwordEnhancement`               | `true`  | Enable sword enhancement                 |
| `enableKnifeEnhancement`               | `true`  | Enable knife enhancement                 |
| `enableExperienceEnhancement`          | `true`  | Enable experience enhancement            |
| `enableEggCollectorEnhancement`        | `true`  | Enable egg collector enhancement         |
| `enableHoneyExtractorEnhancement`      | `true`  | Enable honey extractor enhancement       |
| `enableHoneyHarvesterFrameEnhancement` | `true`  | Enable honey harvester frame enhancement |
| `enableMilkExtractorEnhancement`       | `true`  | Enable milk extractor enhancement        |
| `enablePollenTrapEnhancement`          | `true`  | Enable pollen trap enhancement           |
| `enableSheepEnhancement`               | `true`  | Enable sheep enhancement                 |
| `enableFrogCatalystEnhancement`        | `true`  | Enable frog catalyst enhancement         |

**Enhancement Power Settings:**

| Setting                          | Default | Description                              |
|----------------------------------|---------|------------------------------------------|
| `lootEnhancementAdditionalRolls` | `1`     | Additional loot rolls (set 0 to disable) |
| `luckEnhancementAdditionalLuck`  | `1.0`   | Additional luck from luck enhancement    |
| `swordEnhancementAdditionalLuck` | `0.5`   | Additional luck from sword enhancement   |
| `knifeEnhancementAdditionalLuck` | `0.25`  | Additional luck from knife enhancement   |

### 📦 Output Slot Upgrades

The Mob Farm comes with multiple output slots for loot storage, which can be expanded as needed.

![Output Slots Upgrades](images/output_slot_upgrades.png)

- **Small Slot Upgrade**: Adds 3 extra output slots for more loot.
- **Big Slot Upgrade**: Adds 7 extra output slots for even greater capacity.

<details>
  <summary>Show Crafting Recipes</summary>

**Small Slot Upgrade**<br>
![Small Slot Upgrade Recipe](images/recipes/upgrade/small_slot_upgrade.png)

**Big Slot Upgrade**<br>
![Big Slot Upgrade Recipe](images/recipes/upgrade/big_slot_upgrade.png)
</details>

### 🔍 Filter Upgrades

Control which items the Mob Farm collects using the built-in filter system. Select general filters
to block out specific categories or add specific items for fine-tuned filtering.

![Filter Upgrades](images/filter_upgrades.png)

- **🚫 No Flower Filter**: Blocks all flower drops.
- **🚫 No Meat Filter**: Blocks all meat drops.

<details>
  <summary>Show Crafting Recipes</summary>

**No Flower Filter**<br>
![No Flower Filter Recipe](images/recipes/upgrade/no_flower_filter.png)

**No Meat Filter**<br>
![No Meat Filter Recipe](images/recipes/upgrade/no_meat_filter.png)
</details>

*Tip:* Add any specific item you want in the filter slots to customize exactly what gets filtered
out!

## 🎁 Bonus Drops

The Mob Farm offers a chance to receive bonus drops when processing mobs in the correct mob farm.
These drops are in addition to the standard loot, providing extra rewards for your farming efforts!

By default, the following bonus drops are available:
<details>
    <summary>Show full list</summary>

| Mob Farm                 | Tier | Mob                        | Bonus Drop              | Amount | Chance (every x) |
|--------------------------|------|----------------------------|-------------------------|--------|------------------|
| animal_plains_farm       | 0    | minecraft:chicken          | minecraft:egg           | 1      | 20               |
| animal_plains_farm       | 0    | minecraft:cow              | minecraft:leather       | 1      | 20               |
| animal_plains_farm       | 0    | minecraft:sheep            | minecraft:white_wool    | 1      | 20               |
| animal_plains_farm       | 1    | minecraft:chicken          | minecraft:egg           | 1      | 15               |
| animal_plains_farm       | 1    | minecraft:cow              | minecraft:leather       | 1      | 15               |
| animal_plains_farm       | 1    | minecraft:sheep            | minecraft:white_wool    | 1      | 15               |
| animal_plains_farm       | 2    | minecraft:chicken          | minecraft:egg           | 1      | 10               |
| animal_plains_farm       | 2    | minecraft:cow              | minecraft:leather       | 1      | 10               |
| animal_plains_farm       | 2    | minecraft:sheep            | minecraft:white_wool    | 1      | 10               |
| animal_plains_farm       | 3    | minecraft:chicken          | minecraft:egg           | 1      | 5                |
| animal_plains_farm       | 3    | minecraft:cow              | minecraft:leather       | 1      | 5                |
| animal_plains_farm       | 3    | minecraft:sheep            | minecraft:white_wool    | 1      | 5                |
| bee_hive_farm            | 0    | minecraft:bee              | minecraft:honeycomb     | 1      | 20               |
| bee_hive_farm            | 1    | minecraft:bee              | minecraft:honeycomb     | 1      | 15               |
| bee_hive_farm            | 2    | minecraft:bee              | minecraft:honeycomb     | 1      | 10               |
| bee_hive_farm            | 3    | minecraft:bee              | minecraft:honeycomb     | 1      | 5                |
| desert_farm              | 0    | minecraft:husk             | minecraft:sand          | 1      | 20               |
| desert_farm              | 0    | minecraft:rabbit           | minecraft:rabbit_hide   | 1      | 20               |
| desert_farm              | 1    | minecraft:husk             | minecraft:sand          | 1      | 15               |
| desert_farm              | 1    | minecraft:rabbit           | minecraft:rabbit_hide   | 1      | 15               |
| desert_farm              | 2    | minecraft:husk             | minecraft:sand          | 1      | 10               |
| desert_farm              | 2    | minecraft:rabbit           | minecraft:rabbit_hide   | 1      | 10               |
| desert_farm              | 3    | minecraft:husk             | minecraft:sand          | 1      | 5                |
| desert_farm              | 3    | minecraft:rabbit           | minecraft:rabbit_hide   | 1      | 5                |
| end_farm                 | 0    | minecraft:enderman         | minecraft:ender_pearl   | 1      | 20               |
| end_farm                 | 0    | minecraft:endermite        | minecraft:chorus_fruit  | 1      | 20               |
| end_farm                 | 0    | minecraft:shulker          | minecraft:shulker_shell | 1      | 20               |
| end_farm                 | 1    | minecraft:enderman         | minecraft:ender_pearl   | 1      | 15               |
| end_farm                 | 1    | minecraft:endermite        | minecraft:chorus_fruit  | 1      | 15               |
| end_farm                 | 1    | minecraft:shulker          | minecraft:shulker_shell | 1      | 15               |
| end_farm                 | 2    | minecraft:enderman         | minecraft:ender_pearl   | 1      | 10               |
| end_farm                 | 2    | minecraft:endermite        | minecraft:chorus_fruit  | 1      | 10               |
| end_farm                 | 2    | minecraft:shulker          | minecraft:shulker_shell | 1      | 10               |
| end_farm                 | 3    | minecraft:enderman         | minecraft:ender_pearl   | 1      | 5                |
| end_farm                 | 3    | minecraft:endermite        | minecraft:chorus_fruit  | 1      | 5                |
| end_farm                 | 3    | minecraft:shulker          | minecraft:shulker_shell | 1      | 5                |
| iron_golem_farm          | 0    | minecraft:iron_golem       | minecraft:iron_ingot    | 1      | 20               |
| iron_golem_farm          | 1    | minecraft:iron_golem       | minecraft:iron_ingot    | 1      | 15               |
| iron_golem_farm          | 2    | minecraft:iron_golem       | minecraft:iron_ingot    | 1      | 10               |
| iron_golem_farm          | 3    | minecraft:iron_golem       | minecraft:iron_ingot    | 1      | 5                |
| jungle_farm              | 0    | minecraft:panda            | minecraft:bamboo        | 1      | 20               |
| jungle_farm              | 0    | minecraft:parrot           | minecraft:feather       | 1      | 20               |
| jungle_farm              | 1    | minecraft:panda            | minecraft:bamboo        | 1      | 15               |
| jungle_farm              | 1    | minecraft:parrot           | minecraft:feather       | 1      | 15               |
| jungle_farm              | 2    | minecraft:panda            | minecraft:bamboo        | 1      | 10               |
| jungle_farm              | 2    | minecraft:parrot           | minecraft:feather       | 1      | 10               |
| jungle_farm              | 3    | minecraft:panda            | minecraft:bamboo        | 1      | 5                |
| jungle_farm              | 3    | minecraft:parrot           | minecraft:feather       | 1      | 5                |
| monster_plains_cave_farm | 0    | minecraft:zombie           | minecraft:rotten_flesh  | 1      | 20               |
| monster_plains_cave_farm | 1    | minecraft:zombie           | minecraft:rotten_flesh  | 1      | 15               |
| monster_plains_cave_farm | 2    | minecraft:zombie           | minecraft:rotten_flesh  | 1      | 10               |
| monster_plains_cave_farm | 3    | minecraft:zombie           | minecraft:rotten_flesh  | 1      | 5                |
| nether_fortress_farm     | 0    | minecraft:blaze            | minecraft:blaze_rod     | 1      | 20               |
| nether_fortress_farm     | 0    | minecraft:magma_cube       | minecraft:magma_cream   | 1      | 20               |
| nether_fortress_farm     | 1    | minecraft:blaze            | minecraft:blaze_rod     | 1      | 15               |
| nether_fortress_farm     | 1    | minecraft:magma_cube       | minecraft:magma_cream   | 1      | 15               |
| nether_fortress_farm     | 2    | minecraft:blaze            | minecraft:blaze_rod     | 1      | 10               |
| nether_fortress_farm     | 2    | minecraft:magma_cube       | minecraft:magma_cream   | 1      | 10               |
| nether_fortress_farm     | 3    | minecraft:blaze            | minecraft:blaze_rod     | 1      | 5                |
| nether_fortress_farm     | 3    | minecraft:magma_cube       | minecraft:magma_cream   | 1      | 5                |
| nether_wastes_farm       | 0    | minecraft:ghast            | minecraft:gunpowder     | 1      | 20               |
| nether_wastes_farm       | 0    | minecraft:hoglin           | minecraft:leather       | 1      | 20               |
| nether_wastes_farm       | 0    | minecraft:piglin           | minecraft:gold_nugget   | 1      | 20               |
| nether_wastes_farm       | 0    | minecraft:strider          | minecraft:string        | 1      | 20               |
| nether_wastes_farm       | 0    | minecraft:zombified_piglin | minecraft:gold_nugget   | 1      | 20               |
| nether_wastes_farm       | 1    | minecraft:ghast            | minecraft:gunpowder     | 1      | 15               |
| nether_wastes_farm       | 1    | minecraft:hoglin           | minecraft:leather       | 1      | 15               |
| nether_wastes_farm       | 1    | minecraft:piglin           | minecraft:gold_nugget   | 1      | 15               |
| nether_wastes_farm       | 1    | minecraft:strider          | minecraft:string        | 1      | 15               |
| nether_wastes_farm       | 1    | minecraft:zombified_piglin | minecraft:gold_nugget   | 1      | 15               |
| nether_wastes_farm       | 2    | minecraft:ghast            | minecraft:gunpowder     | 1      | 10               |
| nether_wastes_farm       | 2    | minecraft:hoglin           | minecraft:leather       | 1      | 10               |
| nether_wastes_farm       | 2    | minecraft:piglin           | minecraft:gold_nugget   | 1      | 10               |
| nether_wastes_farm       | 2    | minecraft:strider          | minecraft:string        | 1      | 10               |
| nether_wastes_farm       | 2    | minecraft:zombified_piglin | minecraft:gold_nugget   | 1      | 10               |
| nether_wastes_farm       | 3    | minecraft:ghast            | minecraft:gunpowder     | 1      | 5                |
| nether_wastes_farm       | 3    | minecraft:hoglin           | minecraft:leather       | 1      | 5                |
| nether_wastes_farm       | 3    | minecraft:piglin           | minecraft:gold_nugget   | 1      | 5                |
| nether_wastes_farm       | 3    | minecraft:strider          | minecraft:string        | 1      | 5                |
| nether_wastes_farm       | 3    | minecraft:zombified_piglin | minecraft:gold_nugget   | 1      | 5                |
| ocean_farm               | 0    | minecraft:cod              | minecraft:cod           | 1      | 20               |
| ocean_farm               | 0    | minecraft:squid            | minecraft:ink_sac       | 1      | 20               |
| ocean_farm               | 1    | minecraft:cod              | minecraft:cod           | 1      | 15               |
| ocean_farm               | 1    | minecraft:squid            | minecraft:ink_sac       | 1      | 15               |
| ocean_farm               | 2    | minecraft:cod              | minecraft:cod           | 1      | 10               |
| ocean_farm               | 2    | minecraft:squid            | minecraft:ink_sac       | 1      | 10               |
| ocean_farm               | 3    | minecraft:cod              | minecraft:cod           | 1      | 5                |
| ocean_farm               | 3    | minecraft:squid            | minecraft:ink_sac       | 1      | 5                |
| swamp_farm               | 0    | minecraft:frog             | minecraft:slime_ball    | 1      | 20               |
| swamp_farm               | 0    | minecraft:slime            | minecraft:slime_ball    | 1      | 20               |
| swamp_farm               | 0    | minecraft:witch            | minecraft:redstone      | 1      | 20               |
| swamp_farm               | 1    | minecraft:frog             | minecraft:slime_ball    | 1      | 15               |
| swamp_farm               | 1    | minecraft:slime            | minecraft:slime_ball    | 1      | 15               |
| swamp_farm               | 1    | minecraft:witch            | minecraft:redstone      | 1      | 15               |
| swamp_farm               | 2    | minecraft:frog             | minecraft:slime_ball    | 1      | 10               |
| swamp_farm               | 2    | minecraft:slime            | minecraft:slime_ball    | 1      | 10               |
| swamp_farm               | 2    | minecraft:witch            | minecraft:redstone      | 1      | 10               |
| swamp_farm               | 3    | minecraft:frog             | minecraft:slime_ball    | 1      | 5                |
| swamp_farm               | 3    | minecraft:slime            | minecraft:slime_ball    | 1      | 5                |
| swamp_farm               | 3    | minecraft:witch            | minecraft:redstone      | 1      | 5                |

</details>

The bonus drops could be adjusted over the `mob_farm_bonus.cfg` configuration file to fit your
specific needs.

> 💡 **Wool color**: The wool bonus drop of the Animal Plains Farm is configured as
> `minecraft:white_wool`, but the farm drops the wool in the color of the captured sheep.

## 🌟 Special Mob Farms

### 🍀 Lucky Drop Farm

![Lucky Drop Farm](images/lucky_drop_farm.png)

The Lucky Drop Farm is a one-of-a-kind Mob Farm that specializes in generating rare and valuable
drops. However, it comes with a twist: There’s a 5% chance the mob might break free!

The rarity of the drops is influenced by both the mob’s rarity and the farm’s tier, making it an
excellent choice for adventurous players looking to maximize their rewards.

⚠️ Warning: The Lucky Drop Farm is a high-risk, high-reward setup. Careful planning and management
are essential to make the most of its powerful potential while avoiding surprises! 🎲

<details>
    <summary>Configuration</summary>

The Lucky Drop Farm can be customized to suit your playstyle and preferences. Adjust the settings in
the `mob_farm.cfg` configuration file under `luckyDropFarmLuckPercentage` to fine-tune the farm’s
behavior.

A value of `100` means the farm will always succeed, while lower values like `95` introduce a 5%
chance of failure.
</details>

## 🔄 Automation

The Mob Farm can be seamlessly automated with hoppers and other redstone components. Connect output
slots to a hopper system to automatically transfer loot to your storage—hands-free collection for
the ultimate farming setup!

### 🔴 Redstone Control

The Mob Farm supports **redstone signal control** with three modes. Click the redstone icon on the
left side of the farm screen to switch between them:

![Redstone Mode](images/mob_farm_redstone_mode.png)

- **🔦 Disabled by signal** (redstone torch icon, default): the farm stops processing while it
  receives a redstone high signal from any side.
- **🕹️ Enabled by signal** (lever icon): the farm only processes while it receives a redstone high
  signal.
- **🚫 Signal ignored** (barrier icon): the farm always processes, regardless of any redstone signal.

The selected mode is stored per farm and stays after a world reload.

This allows you to build smart automation systems that pause farms when storage is full or toggle
farms on demand using levers, buttons, or redstone circuits.

### 📤 Item Extraction

Items can be extracted from the Mob Farm using **hoppers** or compatible **pipe systems** from other
mods. Extraction works from the **bottom and sides** of the farm block.

> 💡 **Tip**: For high-throughput setups, use fast transport systems like LaserIO, XNet, or
> Integrated Dynamics to keep up with higher-tier farm output rates.

### 👤 Owner-Based Processing

Optionally, farms can be configured to **only process when the owner is online**. This can be useful
for servers that want to prevent offline resource accumulation.

```properties
progressingRequiresOwnerToBeOnline=false
```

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
/give @p easy_mob_farm:<Mob_Farm_Name>[easy_mob_farm:mob_farm_data={tierLevel:<Tier_Level>}, minecraft:custom_model_data=<Tier_Level>]

1.21.4 and above:
/give @p easy_mob_farm:<Mob_Farm_Name>[easy_mob_farm:mob_farm_data={tierLevel:<Tier_Level>}]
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
/give @p easy_mob_farm:jungle_farm[easy_mob_farm:mob_farm_data={tierLevel:"tier_1"}, minecraft:custom_model_data=1]

1.21.4 and above:
/give @p easy_mob_farm:jungle_farm[easy_mob_farm:mob_farm_data={tierLevel:"tier_1"}]
```

This command grants the player a Jungle Mob Farm with a basic Tier 1 design. Adjust the `TierLevel`
and `CustomModelData` values to get higher-tier versions or different model appearances.
