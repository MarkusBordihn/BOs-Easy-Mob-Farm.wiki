# 🏭 Mob Farm

A Mob Farm is a small block with a mob inside. Every few minutes it makes the drops of that mob and
keeps them for you. No mob walks around, nothing needs to be killed by hand.

![Mob Farm](images/mob_farm.png)

## 📊 Tier Levels

There are four tiers, 0 to 3. Higher tiers work faster and roll bonus drops more often.

![Mob Farm Tiers](images/mob_farm_tiers.png)

<details>
  <summary>Tier Progression Configuration</summary>

By default you can craft any tier directly. To make players go through every tier in order (Tier 0,
then 1, 2 and 3), set this in `config/easy_mob_farm/mob_farm.cfg`:

```properties
enforceLogicalTierProgression=true
```

You can also upgrade a placed Mob Farm to the next tier with an upgrade recipe, so you don't have to
build a new one. This setting turns the upgrade recipes on or off:

```properties
enableMobFarmUpgradeRecipes=true
```

The upgrade recipe surrounds the farm with the material of the next tier and keeps the farm type:

![Mob Farm Tier Upgrade Recipe](images/recipes/mob_farm/tier_upgrade.png)

</details>

## 🛠️ Crafting Mob Farms

Crafting takes two steps:

1. Craft a **Mob Farm Template** of the tier you want.
2. Craft the template into the Mob Farm type you want (see [Mob Farm Types](#-mob-farm-types)).

**Tier 0 Mob Farm Template**<br>
![Tier 0 Mob Farm Template Recipe](images/recipes/mob_farm_template/mob_farm_template_tier0.png)

**Tier 1 Mob Farm Template**<br>
![Tier 1 Mob Farm Template Recipe](images/recipes/mob_farm_template/mob_farm_template_tier1.png)

**Tier 2 Mob Farm Template**<br>
![Tier 2 Mob Farm Template Recipe](images/recipes/mob_farm_template/mob_farm_template_tier2.png)

**Tier 3 Mob Farm Template**<br>
![Tier 3 Mob Farm Template Recipe](images/recipes/mob_farm_template/mob_farm_template_tier3.png)

## 🌾 Mob Farm Types

Every Mob Farm works with every captured mob. The farm type only decides which mobs get
[Bonus Drops](#-bonus-drops) on top of their normal loot. The tooltip of a Mob Farm item lists the
mobs with bonus drops for its tier.

- **Animal Plains Farm**: cows, sheep, chickens, pigs.
- **Bee Hive Farm**: bees, with bonus honeycomb.
- **Desert Farm**: husks, rabbits, camels, armadillos.
- **End Farm**: endermen, shulkers, endermites.
- **Iron Golem Farm**: iron golems, with bonus iron.
- **Jungle Farm**: parrots, pandas, ocelots.
- **Lucky Drop Farm**: adds chest treasure, see [Lucky Drop Farm](#-lucky-drop-farm).
- **Monster Plains Cave Farm**: zombies, skeletons, spiders, creepers.
- **Nether Fortress Farm**: blazes, magma cubes, wither skeletons.
- **Nether Wastes Farm**: piglins, zombified piglins, hoglins, striders, ghasts.
- **Ocean Farm**: cod, salmon, squid, guardians.
- **Swamp Farm**: frogs, slimes, witches.
- **Creative Mob Farm**: maximum tier, only in creative mode. Meant for testing.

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

## 🛠️ Setting Up the Mob Farm

1. Place the Mob Farm anywhere.
2. Right-click the farm while holding a full [Mob Catcher](Mob-Catcher) or a
   [Mob Capture Card](Mob-Capture-Card). The mob moves into the farm, and you can see it inside the
   block.

![A Mob Farm with a cow inside](images/mob_farm_with_cow.png)

3. Right-click the farm with an empty hand to open it. The catcher or card sits in the mob slot
   next to the moving preview of the mob. The drops land in the output slots below.

![The farm screen with the caught cow](images/mob_farm_screen_with_net.png)

4. Optional: put upgrades and filters into the farm. You can also right-click the farm with an
   upgrade in your hand.

To take the mob out again, sneak and right-click the farm with an empty hand.

> 💡 **Dimension and biome**: A Mob Farm works in every dimension and biome. Where you caught the
> mob doesn't change its drops; only the farm type, the tier and the upgrades do. If a data pack uses
> biome-based loot, the biome where the farm stands counts.

### 🏷️ Slot Hints

Empty slots show faded example items, so you can see what goes where. Hover over a slot to read
what it is for.

![Empty farm slots with faded example items](images/mob_farm_empty_slot_hints.png)

![Tooltip of an enhancement slot](images/mob_farm_slot_hint_tooltip.png)

### 🔎 Jade

With [Jade](Mod-Support-and-Mod-Pack-Support#-jade) installed, just look at a farm to see its mob,
its status, the time until the next drop and its redstone mode.

![Jade info for a Mob Farm](images/jade_mob_farm.png)

### 📊 Loot Drop Overview

Hover over the bag icon on the left side of the farm screen. It shows what the mob can drop,
roughly how often, and which upgrades would help this mob.

![Loot Drop Info](images/mob_farm_loot_drop_info.png)

With JEI installed, the same overview is available as a **Mob Farm** category: look up a Mob
Capture Card or a Mob Farm block to see the drops, the bonus drops and the hints for that mob.

> 💡 The loot drop overview is a sample of the loot table, not a full listing. For exact drop
> chances, loot conditions and looting levels, install
> [Advanced Loot Info](https://www.curseforge.com/minecraft/mc-mods/advanced-loot-info).

### 🎨 Screen Themes

You can change how the farm screen looks. There are seven themes:

![All seven Mob Farm screen themes](images/mob_farm_themes_overview.png)

To switch, click the block icon in the bottom right corner of the farm screen. Each click shows the
next theme, and the icon changes with the theme.

![The theme button and its tooltip](images/mob_farm_theme_button_tooltip.png)

| Theme      | ID           | Look                                               |
|------------|--------------|----------------------------------------------------|
| Technology | `technology` | Default theme with a dark metal panel and displays |
| Original   | `technical`  | The machine look of the previous versions          |
| Classic    | `classic`    | Plain vanilla-style screen with labeled slots      |
| Rustic     | `rustic`     | Wood and vines, fits medieval builds               |
| Dark       | `dark`       | Dark deepslate look with a vertical progress bar   |
| Steampunk  | `steampunk`  | Brass and copper with a mechanical gauge           |
| Create     | `create`     | Andesite-style screen for Create builds            |

<details>
  <summary>Show Themes in Full Size</summary>

**Technology**<br>
![Technology Theme](images/themes/mob_farm_theme_technology.png)

**Original**<br>
![Original Theme](images/themes/mob_farm_theme_original.png)

**Classic**<br>
![Classic Theme](images/themes/mob_farm_theme_classic.png)

**Rustic**<br>
![Rustic Theme](images/themes/mob_farm_theme_rustic.png)

**Dark**<br>
![Dark Theme](images/themes/mob_farm_theme_dark.png)

**Steampunk**<br>
![Steampunk Theme](images/themes/mob_farm_theme_steampunk.png)

**Create**<br>
![Create Theme](images/themes/mob_farm_theme_create.png)
</details>

The theme is your own setting: it only changes your screen, and it applies to every farm you open.
It is saved in `client.cfg`, where you can also set it by hand:

```properties
mobFarmScreenTheme=technology
```

## 🚀 Upgrades

Upgrades go into the slots of the farm screen, or you right-click the farm with them. There are
three kinds: enhancements change what and how fast the farm makes, slot upgrades give more output
slots, and filters throw away drops you don't want.

### 🛠️ General Enhancements

These make the farm faster or give more and better loot. You can use several of them together.

![Enhancements](images/enhancements.png)

- **Loot Enhancement**: one extra loot roll, so you get more drops.
- **Luck Enhancement**: adds loot luck, so rarer drops come more often.
- **Speed Enhancement**: adds 6 ticks per second to the farm's progress, so it works faster.

<details>
  <summary>Show Crafting Recipes</summary>

**💰 Loot Enhancement**<br>
![Loot Enhancement Recipe](images/recipes/upgrade/loot_enhancement.png)

**🍀 Luck Enhancement**<br>
![Luck Enhancement Recipe](images/recipes/upgrade/luck_enhancement.png)

**⏩ Speed Enhancement**<br>
![Speed Enhancement Recipe](images/recipes/upgrade/speed_enhancement.png)
</details>

### ⚔️ Specialized Enhancements

These give extra drops for certain mobs. Each one only counts once per farm.

- **Experience Enhancement**: adds experience bottles, only for mobs that give at least 3 XP.
- **Egg Collector Enhancement**: collects eggs from chickens.
- **Sheep Enhancement**: shears sheep for wool.
- **Sword Enhancement**: the farm counts as a player kill, so drops that need one can drop.
- **Knife Enhancement**: extra butchering drops from animals and fish, like raw meat. Works with
  Farmer's Delight.
- **Milk Extractor Enhancement**: collects milk from cows into milk bottles.
- **Creative Speed Enhancement**: maximum speed, only in creative mode.

<details>
  <summary>Show Crafting Recipes</summary>

**🧪 Experience Enhancement**<br>
![Experience Enhancement Recipe](images/recipes/upgrade/experience_enhancement.png)

**🐔 Egg Collector Enhancement**<br>
![Egg Collector Enhancement Recipe](images/recipes/upgrade/egg_collector.png)

**🐑 Sheep Enhancement**<br>
![Sheep Enhancement Recipe](images/recipes/upgrade/sheep_enhancement.png)

**🗡️ Sword Enhancement**<br>
![Sword Enhancement Recipe](images/recipes/upgrade/sword_enhancement.png)

**🔪 Knife Enhancement**<br>
![Knife Enhancement Recipe](images/recipes/upgrade/knife_enhancement.png)

**🥛 Milk Extractor Enhancement**<br>
![Milk Extractor Enhancement Recipe](images/recipes/upgrade/milk_extractor.png)
</details>

### 🐝 Bee Enhancements

These only work with bees.

- **Honey Extractor Enhancement**: gives honey bottles.
- **Honey Harvester Frame Enhancement**: gives honeycombs.
- **Pollen Trap Enhancement**: gives flowers or dyes from the pollen.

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

A frog in a Mob Farm has a 2.5% chance to drop a **Frog Catalyst** of its type:

- Temperate Frog → Temperate Frog Catalyst
- Warm Frog → Warm Frog Catalyst
- Cold Frog → Cold Frog Catalyst

Put the catalyst into a Mob Farm with a Magma Cube inside, and the farm makes one or more
**Frog Lights**. Which ones depends on the frog type of the catalyst. No extra setup is needed.

> 💡 Mods like [Swampier Swamps](https://www.curseforge.com/minecraft/mc-mods/swampier-swamps) add
> new frog types. They drop their own Frog Catalysts and give new Frog Light colors.

#### ▶️ Watch It in Action

[![Frog Light Showcase](https://img.youtube.com/vi/69DWXMEBIWA/0.jpg)](https://youtu.be/69DWXMEBIWA)

The video shows the whole thing, from catching frogs to the finished Frog Lights, including modded
frogs.

### ⚙️ Enhancement Configuration

You can turn each enhancement on or off in `config/easy_mob_farm/mob_farm.cfg`, and change how
strong some of them are. A disabled enhancement has no crafting recipe and can't be used.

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

A farm starts with 6 output slots. Slot upgrades add more, up to 27.

![Output Slots Upgrades](images/output_slot_upgrades.png)

- **Small Slot Upgrade**: adds 3 output slots.
- **Big Slot Upgrade**: adds 7 output slots.

<details>
  <summary>Show Crafting Recipes</summary>

**Small Slot Upgrade**<br>
![Small Slot Upgrade Recipe](images/recipes/upgrade/small_slot_upgrade.png)

**Big Slot Upgrade**<br>
![Big Slot Upgrade Recipe](images/recipes/upgrade/big_slot_upgrade.png)
</details>

### 🔍 Filter Upgrades

Filters stop the farm from keeping drops you don't want. A filter item blocks a whole group of
drops. You can also put any other item into a filter slot to block just that item.

![Filter Upgrades](images/filter_upgrades.png)

- **No Flower Filter**: blocks all flower drops.
- **No Meat Filter**: blocks all meat drops.

<details>
  <summary>Show Crafting Recipes</summary>

**No Flower Filter**<br>
![No Flower Filter Recipe](images/recipes/upgrade/no_flower_filter.png)

**No Meat Filter**<br>
![No Meat Filter Recipe](images/recipes/upgrade/no_meat_filter.png)
</details>

## 🎁 Bonus Drops

A bonus drop is one extra item on top of the normal loot. These are the default bonus drops:

| Mob Farm                 | Mob                        | Bonus Drop                 |
|--------------------------|----------------------------|----------------------------|
| animal_plains_farm       | minecraft:chicken          | minecraft:egg              |
| animal_plains_farm       | minecraft:cow              | minecraft:leather          |
| animal_plains_farm       | minecraft:pig              | minecraft:porkchop         |
| animal_plains_farm       | minecraft:sheep            | minecraft:white_wool       |
| bee_hive_farm            | minecraft:bee              | minecraft:honeycomb        |
| desert_farm              | minecraft:armadillo ¹      | minecraft:armadillo_scute  |
| desert_farm              | minecraft:camel            | minecraft:cactus           |
| desert_farm              | minecraft:husk             | minecraft:sand             |
| desert_farm              | minecraft:rabbit           | minecraft:rabbit_hide      |
| end_farm                 | minecraft:enderman         | minecraft:ender_pearl      |
| end_farm                 | minecraft:endermite        | minecraft:chorus_fruit     |
| end_farm                 | minecraft:shulker          | minecraft:shulker_shell    |
| iron_golem_farm          | minecraft:iron_golem       | minecraft:iron_ingot       |
| jungle_farm              | minecraft:ocelot           | minecraft:cocoa_beans      |
| jungle_farm              | minecraft:panda            | minecraft:bamboo           |
| jungle_farm              | minecraft:parrot           | minecraft:feather          |
| monster_plains_cave_farm | minecraft:creeper          | minecraft:gunpowder        |
| monster_plains_cave_farm | minecraft:skeleton         | minecraft:bone             |
| monster_plains_cave_farm | minecraft:spider           | minecraft:string           |
| monster_plains_cave_farm | minecraft:zombie           | minecraft:rotten_flesh     |
| monster_plains_cave_farm | minecraft:zombie           | minecraft:iron_nugget ²    |
| nether_fortress_farm     | minecraft:blaze            | minecraft:blaze_rod        |
| nether_fortress_farm     | minecraft:magma_cube       | minecraft:magma_cream      |
| nether_fortress_farm     | minecraft:wither_skeleton  | minecraft:coal             |
| nether_wastes_farm       | minecraft:ghast            | minecraft:gunpowder        |
| nether_wastes_farm       | minecraft:hoglin           | minecraft:leather          |
| nether_wastes_farm       | minecraft:piglin           | minecraft:gold_nugget      |
| nether_wastes_farm       | minecraft:strider          | minecraft:string           |
| nether_wastes_farm       | minecraft:zombified_piglin | minecraft:gold_nugget      |
| ocean_farm               | minecraft:cod              | minecraft:cod              |
| ocean_farm               | minecraft:guardian         | minecraft:prismarine_shard |
| ocean_farm               | minecraft:salmon           | minecraft:salmon           |
| ocean_farm               | minecraft:squid            | minecraft:ink_sac          |
| swamp_farm               | minecraft:frog             | minecraft:slime_ball       |
| swamp_farm               | minecraft:slime            | minecraft:slime_ball       |
| swamp_farm               | minecraft:witch            | minecraft:redstone         |

The chance depends on the tier level of the farm and means "one bonus drop every x processed mobs":

| Tier | Chance (every x) | Zombie iron nugget ² |
|------|------------------|----------------------|
| 0    | 20               | 40                   |
| 1    | 15               | 25                   |
| 2    | 10               | 15                   |
| 3    | 5                | 10                   |

¹ On Minecraft 1.20.1 the Armadillo only exists with the "Vanilla Backport" mod installed.<br>
² The iron nugget of the zombie is rolled separately from its rotten flesh, with its own chance.

You can change the bonus drops in `mob_farm_bonus.cfg`.

> 💡 **Wool color**: The wool bonus drop of the Animal Plains Farm is configured as
> `minecraft:white_wool`, but the farm drops the wool in the color of the captured sheep.

## 🌟 Special Mob Farms

### 🍀 Lucky Drop Farm

![Lucky Drop Farm](images/lucky_drop_farm.png)

The Lucky Drop Farm often adds chest treasure, like from a dungeon chest, to the normal drops. A
rarer [card](Mob-Capture-Card#-rarity) gives better treasure. But be careful: each time there is a
small chance (5%) that the mob breaks free. It then appears on top of the farm, and the
catcher or card is gone.

⚠️ Don't put a dangerous mob in here unless you are ready to fight it.

<details>
    <summary>Configuration</summary>

Set `luckyDropFarmLuckPercentage` in `mob_farm.cfg`. With `100` the mob never breaks free. The
default `95` gives the 5% chance above.
</details>

## 🔄 Automation

A hopper, a pipe or a storage mod can empty the farm for you. The [Automation](Automation) page
shows working setups with Create, Applied Energistics 2, Refined Storage, Pipez, Sophisticated
Storage and Storage Drawers.

![A farm emptied by Storage Drawers](images/automation/storage_drawers.png)

### 🔴 Redstone Control

You can turn a farm on and off with redstone. There are three modes. Click the redstone icon on the
left side of the farm screen to switch:

![Redstone Mode](images/mob_farm_redstone_mode.png)

- **Disabled by signal** (redstone torch icon, default): the farm stops while it gets a redstone
  signal from any side.
- **Enabled by signal** (lever icon): the farm only works while it gets a redstone signal.
- **Signal ignored** (barrier icon): the farm always works, with or without a signal.

Each farm keeps its own mode, also after a world reload. You can use this to pause farms when your
storage is full, or to switch them with a lever or button.

### 📤 Item Extraction

Hoppers and pipes can take items out of the bottom and the sides of the farm. The top gives out
nothing. For big setups, see the [tips on the Automation page](Automation#-tips).

### 👤 Owner-Based Processing

A server can make farms work only while their owner is online, so nothing piles up while the owner
is away. It is off by default:

```properties
progressingRequiresOwnerToBeOnline=false
```

## 🏗️ How to Use Give Commands

You can get a Mob Farm of a certain tier with the `/give` command.

### Command Syntax

```
1.18.1 - 1.20.1:
/give @p easy_mob_farm:<Mob_Farm_Name>{TierLevel:<Tier_Level>,CustomModelData:<Model_Data>}

1.21.1 - 1.21.3:
/give @p easy_mob_farm:<Mob_Farm_Name>[easy_mob_farm:mob_farm_data={tierLevel:<Tier_Level>}, minecraft:custom_model_data=<Tier_Level>]

1.21.4 and above:
/give @p easy_mob_farm:<Mob_Farm_Name>[easy_mob_farm:mob_farm_data={tierLevel:<Tier_Level>}]
```

- `<Mob_Farm_Name>`: the farm type, such as `jungle_farm` or `desert_farm`.
- `<Tier_Level>`: the tier, 0 to 3.
- `<Model_Data>`: the model of the farm item, use the same number as the tier.

### Example Command

A Tier 1 Jungle Farm:

```
1.18.1 - 1.20.1:
/give @p easy_mob_farm:jungle_farm{TierLevel:1,CustomModelData:1}

1.21.1 - 1.21.3:
/give @p easy_mob_farm:jungle_farm[easy_mob_farm:mob_farm_data={tierLevel:"tier_1"}, minecraft:custom_model_data=1]

1.21.4 and above:
/give @p easy_mob_farm:jungle_farm[easy_mob_farm:mob_farm_data={tierLevel:"tier_1"}]
```

Change `TierLevel` and `CustomModelData` to get another tier.
