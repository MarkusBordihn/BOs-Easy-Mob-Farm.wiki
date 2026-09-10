# 📋 Mob Capture Card

## 🧩 Overview

Mob Capture Cards are unique items dropped by mobs that allow players to **capture** and **store
mobs** in a card format. These cards can be used in the Mob Farm or for other mob-related mechanics.

![Mob Capture Cards](images/mob_capture_cards.png)

📝 Mob Capture Cards can be obtained by killing mobs and fishing.

## 🎴 Card Properties

Each Mob Capture Card has unique properties that define its capabilities and usage.

![Mob Capture Card](images/mob_capture_card.png)

Main properties include:

- **Name**: Unique identifier for each Mob Capture Card.
- **Type**: The type of mob captured (e.g., Zombie, Skeleton, etc.).
- **Rarity**: Defines how rare the card is (e.g., Common, Rare, Epic).
- **Card ID**: A unique identifier for the card; cards with identical properties share the same Card
  ID.

Optional properties may include:

- **Color**: Color variant of the captured mob.
- **Variant**: Special variant of the mob (e.g., Husk, Stray, etc.).

### 🧱 Stacking

Mob Capture Cards **stack** as long as they describe the same mob. Individual mob data such as
health, attributes, owner or a custom name is removed when the card is created, while properties
that change the mob itself are kept: color, variant, baby state and a non-empty mob inventory.

Cards created with older versions are cleaned up once when they are held in an inventory, so they
stack with newly created cards. Both behaviors can be adjusted in `mob_capture_card.cfg`:

```properties
# Clean up cards from older versions on load
upgradeExistingMobCaptureCards=true

# Extra mob data tags to remove, for mobs from other mods
additionalCardTagsToRemove=SomeModTimer,SomeModRandomSeed
```

> 💡 If cards of a modded mob still refuse to stack, the mod stores extra data on the entity. Add
> the corresponding tag names to `additionalCardTagsToRemove`.

## 📦 Loot and Drops

Mob Capture Cards can be obtained through various methods, including:

- **Drops from Mobs**: Cards have a chance to drop when mobs are defeated.
- **Fishing**: Certain cards may be found as rare fishing rewards.

## 🛠️ Usage

Mob Capture Cards can be utilized in each Mob Farm setup:

1. **Right-click** with a Mob Capture Card on an empty Mob Farm to place it.
2. **Open the Mob Farm GUI** and insert the card in the designated Mob Capture slot.

## 🌟 Creative Mob Capture Card

![Creative Mob Capture Card](images/creative_mob_capture_card.png)

The Creative Mob Capture Card allows players to capture any mob in the game. If no custom card
design is provided, a default card design will be used.

## 🔧 Configuration Files

With configuration files, you can customize various aspects of the Mob Capture Cards to fit your
gameplay.

### 🗂️ Mob Capture Cards Configuration

The `config/easy_mob_farm/mob_capture_card.cfg` file allows you to adjust how and when Mob Capture
Cards are dropped by mobs.

```toml
dropMobCaptureCardOnFishing = true
dropMobCaptureCardOnKill = true
mobCaptureCardFoilDropChance = 0.01
mobCaptureCardFishingDropAllowList =
mobCaptureCardFishingDropDenyList =
mobCaptureCardFishingDropChance = 0.15
mobCaptureCardKillDropAllowList =
mobCaptureCardKillDropDenyList =
mobCaptureCardKillDropChance = 0.1
requirePlayerKill = true
```

- `dropMobCaptureCardOnFishing`: Enables/disables card drops from fishing.
- `dropMobCaptureCardOnKill`: Enables/disables card drops from mob kills.
- `mobCaptureCardFoilDropChance`: Chance for a Foil Mob Capture Card to drop (e.g., `0.01` = 1%).
- `mobCaptureCardFishingDropAllowList`: List of mobs that can drop cards when fishing.
- `mobCaptureCardFishingDropDenyList`: List of mobs that cannot drop cards when fishing.
- `mobCaptureCardFishingDropChance`: Chance for a Mob Capture Card to drop from fishing (`0.15` =
  15%).
- `mobCaptureCardKillDropAllowList`: List of mobs that can drop cards when killed.
- `mobCaptureCardKillDropDenyList`: List of mobs that cannot drop cards when killed.
- `mobCaptureCardKillDropChance`: Chance for a Mob Capture Card to drop from mob kills (`0.1` =
  10%).
- `requirePlayerKill`: If true, only mobs killed by players will drop Mob Capture Cards.

### 📝 Allow and Deny Lists

If you want to control which mobs drop capture cards, you can use **Allow** and **Deny** lists 📝.
These lists let you specifically include or exclude certain mobs. Here's how they work:

- 🟢 **Allow List**: Only the mobs in this list can drop capture cards.  
  *Note*: If you use an allow list, all mobs not listed are denied by default.
- 🚫 **Deny List**: Mobs in this list are explicitly denied from dropping capture cards, while all
  others are allowed.

You can configure separate lists for **kill drops** and **fishing drops**. 🎣⚔️

#### Example: Allow Only Specific Mobs 🟢

Use this setup if you only want certain mobs to drop capture cards:

```toml
# Allow zombies and skeletons for kill drops
mobCaptureCardKillDropAllowList = minecraft:zombie, minecraft:skeleton
mobCaptureCardKillDropDenyList =

# Allow cod and salmon for fishing drops
mobCaptureCardFishingDropAllowList = minecraft:cod, minecraft:salmon
mobCaptureCardFishingDropDenyList =
```

#### Example: Deny Specific Mobs 🚫

Use this setup if you want most mobs to drop cards but block certain ones:

```toml
# Deny Ender Dragon and Wither from kill drops
mobCaptureCardKillDropAllowList =
mobCaptureCardKillDropDenyList = minecraft:ender_dragon, minecraft:wither

# Deny squid and turtle from fishing drops
mobCaptureCardFishingDropAllowList =
mobCaptureCardFishingDropDenyList = minecraft:squid, minecraft:turtle
```

## 🎨 Custom Mob Capture Cards

Please refer to the [Custom Mob Capture Cards](Custom-Mob-Capture-Cards.md) page for detailed
instructions on how to create custom Mob Capture Cards, including defining properties, creating
custom models, and integrating them into your modpack or world save.

## 📦 Card Binder

If you have a large collection of Mob Capture Cards, the **Card Binder** is the perfect tool to keep
them organized. It provides **250 dedicated slots** for storing and managing your cards in a single
portable item.

*For full details, visit the [Card Binder Page](Card-Binder).*

## 💡 Additional Tips

- **Automatic Ejection**: Mob Farms will automatically eject invalid Mob Capture Cards. If a card
  does not match the expected format or has become corrupted, it will be returned to the player
  instead of blocking the farm.
- **Foil Cards**: There is a configurable chance for mobs to drop special **Foil Mob Capture Cards**
  with a shimmering effect, indicating a rare variant.
