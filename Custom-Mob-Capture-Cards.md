# 🃏 Custom Mob Capture Cards

For mod pack makers and server owners. You don't need this page to play.

Easy Mob Farm already has cards for the vanilla mobs and many modded mobs. If a mob has no card
yet, you can add one with a small data pack: one JSON file names the mob, and an optional resource
pack gives the card its own picture. Without a picture, the card uses the default design of its
rarity.

Since version 10.x, custom cards come from data packs and resource packs. The old `.cfg` files in
`config/easy_mob_farm/` no longer work (see the end of this page).

## 🧰 How to Create a Custom Mob Capture Card

### 📁 Step 1: Create a Data Pack

In your world save folder or inside a modpack, create a new data pack folder.

Example structure:

```
/your_world/datapacks/custom_mob_cards/
├── pack.mcmeta
└── data/
    └── yourmod/
        └── easy_mob_farm/
            └── mob_capture_card/
                └── my_custom_mob.json
```

#### `pack.mcmeta` Example:

```json
{
  "pack": {
    "pack_format": 41,
    "description": "Custom Mob Capture Cards for Easy Mob Farm"
  }
}
```

#### `my_custom_mob.json` Example:

```json
{
  "entity": "minecraft:zombie",
  "model": "yourmod:item/easy_mob_farm/mob_capture_card/zombie_card",
  "rarity": "common",
  "scale": 1.2,
  "requires_killed_by_player": false,
  "requires_animation_tick": false
}
```

### 🧾 Field Breakdown

| Field                       | Required | Description                                                                                                                     |
|-----------------------------|----------|---------------------------------------------------------------------------------------------------------------------------------|
| `entity`                    | Yes      | The registry name of the mob (e.g. `minecraft:zombie`)                                                                          |
| `model`                     | No       | Resource location for the custom model (points to a model JSON in the resource pack). Without it, the default card of the rarity is used |
| `rarity`                    | No       | Can be `common`, `uncommon`, `rare`, or `epic` (default is `common`)                                                            |
| `scale`                     | No       | Optional scale for mob rendering on the card (default is `1.0`)                                                                 |
| `requires_killed_by_player` | No       | Adds a note that the drop requires the mob to be killed by a player                                                             |
| `requires_animation_tick`   | No       | Enables animation ticks, which requires more resources and should only be used for models that don't render correctly otherwise |
| `supports_knife_enhancement`| No       | Shows the Knife Enhancement hint for this mob in the farm screen and in JEI (default is `false`)                                |
| `variants`                  | No       | A separate `model` per variant name, e.g. `"variants": {"warm": {"model": "…"}}` (see `frog.json` in the mod)                  |
| `colors`                    | No       | A separate `model` per color name, e.g. `"colors": {"black": {"model": "…"}}` (see `sheep.json` in the mod)                    |

### 🎨 Step 2: Create a Resource Pack

To give your card its own picture, add a model and a texture in a resource pack.

Structure example:

```
/resourcepacks/custom_mob_cards/
└── assets/
    └── yourmod/
        ├── models/
        │   └── item/
        │       └── easy_mob_farm/
        │           └── mob_capture_card/
        │               └── zombie_card.json
        └── textures/
            └── item/
                └── easy_mob_farm/
                    └── mob_capture_card/
                        └── zombie_card.png
```

#### `zombie_card.json` (model)

```json
{
  "parent": "item/generated",
  "textures": {
    "layer0": "yourmod:item/easy_mob_farm/mob_capture_card/zombie_card"
  }
}
```

> 💡 The image should be a 16x16 PNG (`zombie_card.png`) and placed in the
> correct texture path.

## 🧪 Example: Fire Dragon Card (Modded Mob)

Data pack file:

```
data/iceandfire/easy_mob_farm/mob_capture_card/fire_dragon.json
```

```json
{
  "entity": "iceandfire:fire_dragon",
  "model": "iceandfire:item/easy_mob_farm/mob_capture_card/fire_dragon",
  "rarity": "epic",
  "scale": 3.5,
  "requires_killed_by_player": true,
  "requires_animation_tick": true
}
```

Resource pack files:

**Model:**

```
assets/iceandfire/models/item/easy_mob_farm/mob_capture_card/fire_dragon.json
```

```json
{
  "parent": "item/generated",
  "textures": {
    "layer0": "iceandfire:item/easy_mob_farm/mob_capture_card/fire_dragon"
  }
}
```

**Texture:**

```
assets/iceandfire/textures/item/easy_mob_farm/mob_capture_card/fire_dragon.png
```

## 💡 Tips & Best Practices

- Keep registry names and file names lowercase.
- Use clear file names like `zombie_forest.json` or `skeleton_snow_variant.json` to avoid
  confusion.
- You can override existing mob cards by using the same `entity` ID in a higher-priority data
  pack.
- Use namespaces to avoid conflicts with other packs or mods.
- Combine with mods like Swampier Swamps or Ice and Fire for biome- or type-specific cards.
- You can reload your data pack in-game with `/reload`.

## ⚠️ Legacy Config Support Removed

The old configuration-based system is no longer supported since Easy Mob Farm version 10.x.

Deprecated config files include:

- `mob_capture_card_rarity.cfg`
- `mob_capture_card_models.cfg`

Move all custom Mob Capture Cards to data packs and resource packs.
