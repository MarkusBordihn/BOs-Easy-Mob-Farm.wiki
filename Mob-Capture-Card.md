# 📋 Mob Capture Card

A Mob Capture Card is a mob packed into a card. Put the card into a [Mob Farm](Mob-Farm), and the
farm starts making that mob's drops. You don't need to catch the mob yourself.

![Some Mob Capture Cards in a chest](images/capture_cards_in_chest.png)

## 🎁 How to Get Cards

There are two ways to find a card:

- Kill a mob. It has a 10% chance to drop its own card. You have to kill it yourself;
  mobs killed by something else drop no card.
- Go fishing. When you catch a fish, there is a 15% chance to also get the card of that
  fish.

![A pufferfish and a Pufferfish Capture Card from fishing](images/fishing_capture_card.png)

Server owners can change both chances, see [Configuration](#-configuration) below.

> 💡 Want to pick a mob yourself? Use a [Mob Catcher](Mob-Catcher) instead.

## 🔍 Reading a Card

Hover over a card to see what it holds: the mob, its rarity and, for some mobs, a color or a
variant.

![Tooltip of a Blaze Capture Card](images/capture_card_tooltip.png)

### 💎 Rarity

Every card has a rarity: Common, Uncommon, Rare or Epic. Strong or hard-to-find
mobs usually have a higher rarity. In normal farms a rare card works exactly like a common one. Only
the [Lucky Drop Farm](Mob-Farm#-lucky-drop-farm) gives better treasure for rarer cards.

### ✨ Foil Cards

Sometimes (1%) a card drops as a shiny foil card. It works the same, it just looks nicer.

### 🧱 Stacking

Cards of the same mob stack, just like other items. In the picture above, twelve chicken cards
share one slot. A card keeps only what changes the mob itself: color, variant and baby state.
Things like health or a name tag are not stored.

## 🛠️ Using a Card

1. Hold the card.
2. Right-click an empty Mob Farm.
3. The card goes into the farm and the farm starts working.

You can also open the farm and put the card into the mob slot next to the mob preview.

![A cow card in a Mob Farm](images/themes/mob_farm_theme_technology.png)

To get the card back, sneak and right-click the farm with an empty hand.

## 📦 Card Binder

Got lots of cards? A [Card Binder](Card-Binder) holds 250 of them in one slot.

![Card Binder tooltip](images/card_binder_tooltip.png)

## 🌟 Creative Mob Capture Card

![Creative Mob Capture Card](images/creative_mob_capture_card.png)

Only in creative mode or with commands. Right-click any mob with it, and the mob turns into a card.
Mobs without their own card design get a default card.

## 💡 Good to Know

- If a farm holds a card it cannot use, its status says *"Invalid mob capture card, please remove
  it!"*. Take the card out to fix it.
- Cards made with older versions of the mod are updated once when they are in your inventory, so
  they stack with new cards.

## 🔧 Configuration

The settings are in `config/easy_mob_farm/mob_capture_card.cfg`.

```properties
dropMobCaptureCardOnFishing=true
dropMobCaptureCardOnKill=true
mobCaptureCardFoilDropChance=0.01
mobCaptureCardFishingDropAllowList=
mobCaptureCardFishingDropDenyList=
mobCaptureCardFishingDropChance=0.15
mobCaptureCardKillDropAllowList=
mobCaptureCardKillDropDenyList=
mobCaptureCardKillDropChance=0.1
requirePlayerKill=true
```

- `dropMobCaptureCardOnFishing`: Turns card drops from fishing on or off.
- `dropMobCaptureCardOnKill`: Turns card drops from kills on or off.
- `mobCaptureCardFoilDropChance`: Chance for a foil card (`0.01` = 1%).
- `mobCaptureCardFishingDropAllowList`: Only these mobs give cards when fishing.
- `mobCaptureCardFishingDropDenyList`: These mobs never give cards when fishing.
- `mobCaptureCardFishingDropChance`: Chance for a card when fishing (`0.15` = 15%).
- `mobCaptureCardKillDropAllowList`: Only these mobs drop cards when killed.
- `mobCaptureCardKillDropDenyList`: These mobs never drop cards when killed.
- `mobCaptureCardKillDropChance`: Chance for a card when killing a mob (`0.1` = 10%).
- `requirePlayerKill`: If `true`, only mobs killed by a player drop cards.

### 🧱 Stacking Settings

```properties
# Clean up cards from older versions on load
upgradeExistingMobCaptureCards=true

# Extra mob data tags to remove, for mobs from other mods
additionalCardTagsToRemove=SomeModTimer,SomeModRandomSeed
```

> 💡 If cards of a modded mob still don't stack, that mod stores extra data on the mob. Add those
> tag names to `additionalCardTagsToRemove`.

### 📝 Allow and Deny Lists

- Allow list: Only the mobs on this list drop cards. All other mobs drop none.
- Deny list: The mobs on this list never drop cards. All other mobs can.

There are separate lists for kills and for fishing.

#### Example: Allow Only Some Mobs 🟢

```properties
# Allow zombies and skeletons for kill drops
mobCaptureCardKillDropAllowList=minecraft:zombie,minecraft:skeleton
mobCaptureCardKillDropDenyList=

# Allow cod and salmon for fishing drops
mobCaptureCardFishingDropAllowList=minecraft:cod,minecraft:salmon
mobCaptureCardFishingDropDenyList=
```

#### Example: Block Some Mobs 🚫

```properties
# Deny Ender Dragon and Wither from kill drops
mobCaptureCardKillDropAllowList=
mobCaptureCardKillDropDenyList=minecraft:ender_dragon,minecraft:wither

# Deny squid and turtle from fishing drops
mobCaptureCardFishingDropAllowList=
mobCaptureCardFishingDropDenyList=minecraft:squid,minecraft:turtle
```

## 🎨 Custom Mob Capture Cards

Mod packs can add cards for any mob. See [Custom Mob Capture Cards](Custom-Mob-Capture-Cards).

## 🔗 Related

- [Mob Catcher](Mob-Catcher) - catch a mob yourself.
- [Card Binder](Card-Binder) - store your collection.
- [Mob Farm](Mob-Farm) - where you use the cards.
