# 🧩 Mob Support and Mod Pack Support

**Easy Mob Farm** is designed with compatibility and extensibility in mind. Whether you're adding
support for a few custom mobs or building a full modpack, you can integrate new creatures, visuals,
and loot using standard **data packs** and **resource packs** – often without changing the mod
itself.

This page explains how to add support for modded mobs, custom drops, and advanced integrations.

## 🃏 Custom Mob Capture Cards

You can define custom **Mob Capture Cards** for any mob, including those added by other mods. Cards
can have different rarities, custom models, sizes, and even special conditions such as player kills
or animation states.

📄 Learn more here:
➡️ [Custom Mob Cards](Custom-Mob-Capture-Cards)

## 🎁 Custom Loot Tables

Easy Mob Farm supports standard Minecraft loot tables for captured mobs. This makes it easy to
change what mobs drop — whether it's vanilla or modded mobs — by adding simple JSON files to your
data pack.

📄 Learn more here:
➡️ [Custom Loot Tables](Custom-Loot-Tables)

## 🔍 JEI Integration

With **JEI** installed, Easy Mob Farm adds a **Mob Farm** category that shows the same loot drop
overview as the farm screen:

* Look up any **Mob Capture Card** to see the drops of that mob
* Every **Mob Farm** block is a catalyst for the category
* The entries list the **bonus drops** of the matching farm and the enhancement hints
* Crafting recipes for farms, templates, enhancements and upgrades are shown as usual

> 💡 The loot previews are calculated in the background and cached for a day. Right after the first
> start, some entries can still show *"Loot drops are still being calculated"*.

## 🧪 Special Mod Support

While most integrations can be done without modifying Easy Mob Farm itself, the mod also includes *
*advanced support for special cases**.

These allow you to:

* Add new types of catalyst items
* Enable special interactions between mobs and farm behavior
* Extend loot logic and visuals based on external mod content

### 🐸 Frog Lights and *Swampier Swamps*

One of the best examples of advanced mod integration is the **Frog Light system**.

When used alongside the mod [**Swampier Swamps
**](https://www.curseforge.com/minecraft/mc-mods/swampier-swamps), Easy Mob Farm supports:

* Custom **Mob Capture Cards** for new frog types
* New **Frog Catalyst** items, specific to each frog variant
* Automatically supported **Frog Light** colors based on the frog used

> ⚠️ **Note:** This feature **requires special mod support**, but it shows what’s possible by
> combining mob data, loot tables, and visual customization.

#### ▶️ Feature Video (embedded):

[![Frog Light Showcase](https://img.youtube.com/vi/69DWXMEBIWA/0.jpg)](https://youtu.be/69DWXMEBIWA?start=173)

### 🐔 Chicken Variants, Armadillos and *Vanilla Backport*

[**Vanilla Backport**](https://modrinth.com/mod/vanillabackport) brings newer vanilla content back
to older Minecraft versions, and registers it under the vanilla `minecraft` namespace. When it is
installed, Easy Mob Farm supports:

* Separate **Mob Capture Cards** for cold, temperate and warm chickens
* **Blue** and **brown eggs** as bonus drops and from the Egg Collector Enhancement, matching the
  captured chicken * A **Mob Capture Card** for the Armadillo, with **Armadillo Scutes** as a Desert
  Farm bonus drop

> ⚠️ **Note:** Without Vanilla Backport these mobs and items do not exist, so the additional cards
> stay hidden and the Armadillo bonus drop is not added.
