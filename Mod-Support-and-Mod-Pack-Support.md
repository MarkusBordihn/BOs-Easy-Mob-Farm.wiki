# 🧩 Mod Support and Mod Pack Support

Easy Mob Farm works with mobs from other mods, and it works together with many popular mods. Mod
pack makers can add cards and change drops with normal data packs and resource packs,
without changing the mod itself.

This page lists the mods Easy Mob Farm works with, and how to add modded mobs and custom drops.

## 🤖 Automation Mods

Hoppers, pipes and storage mods can empty a Mob Farm. The [Automation](Automation) page shows
working setups with Create, Applied Energistics 2, Refined Storage, Pipez, Sophisticated Storage
and Storage Drawers.

## 🔎 Jade

With Jade installed, look at a Mob Farm to see:

- the name of the farm
- the mob inside
- the status, for example *"Working ..."* or *"Full, free up space!"*
- the time until the next drop
- the redstone mode

![Jade info for a Mob Farm](images/jade_mob_farm.png)

## 🃏 Custom Mob Capture Cards

Mod packs can add Mob Capture Cards for any mob, also for mobs from other mods. A card can have its
own rarity, picture and size. See [Custom Mob Capture Cards](Custom-Mob-Capture-Cards).

## 🎁 Custom Loot Tables

A Mob Farm uses the normal Minecraft loot tables. To change what a vanilla or modded mob drops in
the farm, add a JSON file to a data pack. See [Custom Loot Tables](Custom-Loot-Tables).

## 🔍 JEI Integration

With JEI installed, Easy Mob Farm adds a **Mob Farm** category that shows the same loot drop
overview as the farm screen:

- Look up any Mob Capture Card to see the drops of that mob.
- Every Mob Farm block is a catalyst for the category.
- The entries list the bonus drops of the matching farm and the enhancement hints.
- Crafting recipes for farms, templates, enhancements and upgrades are shown as usual.

> 💡 The loot previews are calculated in the background and cached for a day. Right after the first
> start, some entries can still show *"Loot drops are still being calculated"*.

## 🧪 Special Mod Support

Most mods work without any changes to Easy Mob Farm. A few mods get their own support in the mod
itself, for example new catalyst items or special farm behavior for their mobs.

### 🐸 Frog Lights and *Swampier Swamps*

With [Swampier Swamps](https://www.curseforge.com/minecraft/mc-mods/swampier-swamps) installed,
Easy Mob Farm adds:

- Mob Capture Cards for the new frog types
- a Frog Catalyst for each new frog type
- Frog Lights in the matching colors

This comes from built-in support in Easy Mob Farm. See also
[Frog Catalysts](Mob-Farm#-frog-catalysts-enhancement).

#### ▶️ Feature Video

[![Frog Light Showcase](https://img.youtube.com/vi/69DWXMEBIWA/0.jpg)](https://youtu.be/69DWXMEBIWA?start=173)

### 🐔 Chicken Variants, Armadillos and *Vanilla Backport*

[Vanilla Backport](https://modrinth.com/mod/vanillabackport) brings newer vanilla content back
to older Minecraft versions, and registers it under the vanilla `minecraft` namespace. When it is
installed, Easy Mob Farm supports:

- Separate Mob Capture Cards for cold, temperate and warm chickens
- Blue and brown eggs as bonus drops and from the Egg Collector Enhancement, matching the
  captured chicken
- A Mob Capture Card for the Armadillo, with Armadillo Scutes as a Desert Farm bonus drop

> ⚠️ **Note:** Without Vanilla Backport these mobs and items do not exist, so the additional cards
> stay hidden and the Armadillo bonus drop is not added.
