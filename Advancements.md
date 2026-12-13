# 🏆 Advancements

Easy Mob Farm adds its own advancement tab called **Mob Farm Mastery**. It guides you from your
first crafting table to a fully upgraded farm setup and shows what is possible with the mod. Open
it with the advancements key (`L` by default).

## 🌳 Advancement Tree

```text
Mob Farm Mastery (root)
├── Mob Farm Basics: Tier 0
│   ├── Mob Farm Setup: Tier 1
│   │   └── Advanced Setup: Tier 2
│   │       └── Mob Farm Master: Tier 3
│   └── Open for Business
│       ├── Tuned Up
│       ├── Fully Upgraded
│       └── Farming Empire
└── Catch of the Day
    └── Gotcha!
        └── Card Collector
```

## 📜 Overview

| Advancement                 | Type      | How to get it                                        |
|-----------------------------|-----------|------------------------------------------------------|
| **Mob Farm Mastery**        | Task      | Have a crafting table in your inventory              |
| **Mob Farm Basics: Tier 0** | Task      | Obtain a Tier 0 Mob Farm Template                    |
| **Mob Farm Setup: Tier 1**  | Task      | Obtain a Tier 1 Mob Farm Template                    |
| **Advanced Setup: Tier 2**  | Task      | Obtain a Tier 2 Mob Farm Template                    |
| **Mob Farm Master: Tier 3** | Task      | Obtain a Tier 3 Mob Farm Template                    |
| **Open for Business**       | Task      | Place your first Mob Farm                            |
| **Tuned Up**                | Task      | Obtain any enhancement                               |
| **Fully Upgraded**          | Goal      | Obtain a Mob Farm that is already upgraded to Tier 3 |
| **Farming Empire**          | Challenge | Place every Mob Farm type at least once              |
| **Catch of the Day**        | Task      | Obtain your first Mob Catcher                        |
| **Gotcha!**                 | Task      | Obtain a Mob Capture Card with a captured mob        |
| **Card Collector**          | Task      | Obtain any of the three [Card Binders](Card-Binder)  |

> 💡 **Farming Empire** is the challenge advancement of the mod: it requires each of the twelve farm
> types, including the [End Farm and Nether Wastes Farm](Mob-Farm#-mob-farm-types).

## 🧩 Notes for Mod Packs

- The advancements are shipped as normal data pack files under
  `data/easy_mob_farm/advancements/` and can be overwritten or disabled by a data pack.
- The tier advancements check for the **templates**, so they are also granted when the templates are
  obtained from loot or a quest reward instead of the crafting table.
- **Fully Upgraded** checks for a farm item with `TierLevel:3`, so an upgraded farm has to be broken
  and picked up once for it to trigger.
- The recipe advancements (`advancements/recipes/…`) only unlock the recipe book entries and are not
  shown in the advancement tab.
