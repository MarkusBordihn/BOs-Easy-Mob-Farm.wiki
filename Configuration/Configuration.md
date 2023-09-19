# Configuration 🛠️

There are different ways to adjust the behavior of the mod to your needs, use-case and preferences.
After you have changed the configuration in most cases you need to restart the game to apply the changes.

## Configuration File 📄

The configuration file is located in the `config` folder of your Minecraft installation and is named `easy_mob_farm-common.toml`.

Please make sure to use the same configuration file for the client and server, otherwise you will get an error message or the configuration will not work as expected.

### General Config 📄

In the general section you can adjust the general behavior of the mod.

- `informOwnerAboutFullStorage`: A boolean value that determines whether the owner of a mob farm should be informed when the farm's storage is full.
- `logFullStorage`: A boolean value that determines whether a message should be logged in the logfile when a mob farm's storage is full.
- `lootPreviewRolls`: An integer value that determines how many times the loot preview should be rolled when a mob is killed. A higher value will result in a more accurate loot preview but will also take longer to calculate and requires more server resources.
- `playDropSound`: A boolean value that determines whether a sound should be played when a mob drops an item.
- `damageWeaponItem`: A boolean value that determines whether the weapon item should be damaged for player killed drops.
- `generalAllowedMobs`: A list of strings that specifies which mobs are allowed to be caught by all mob farms and mob catching items.
- `generalDeniedMobs`: A list of strings that specifies which mobs are not allowed to be caught by all mob farms and mob catching items.

### Creative Mob Farm 🪄📄

The creative mob farm is a special mob farm that can be used to catch any mob in the game.
It is not craftable and can only be obtained in creative mode or by using the `/give` command.

- `creativeMobFarmProcessTime`: An integer value that determines how long it takes for a mob to be caught by a creative mob farm.
- `creativeMobFarmDropSound`: A string value that specifies the sound that should be played when a mob drops an item.

### Mob Farm Settings 📄

In this section you can adjust the behavior of the different mob farms like copper, iron, gold and netherite.
Each mob farm has the same configuration options like `...FarmProcessTime`, `...FarmDropSound`, `...FarmAllowedMobs` and `...DeniedMobs`.

- `...FarmProcessTime`: An integer value that determines how long it takes for a mob to be caught by the farm.
- `...FarmDropSound`: A string value that specifies the sound that should be played when a mob drops an item in a farm, e.g. `minecraft:entity.chicken.egg`. use an empty string to disable the sound.
- `...FarmAllowedMobs`: A list of strings that specifies which mobs are allowed to be caught by the farm.
- `...DeniedMobs`: A list of strings that specifies which mobs are not allowed to be caught by the farm.
- `...ProcessTime`: An integer value that determines how long in seconds it takes for a mob to be caught by the farm.

### Mob Catching Items 📄

In this section you can adjust the behavior of the different mob catching items.
Each mob catching item has the same configuration options like `...MobCatchingLuck`, `...AllowedMobs` and `...DeniedMobs`.

- `...MobCatchingLuck`: An integer value that determines the luck of the mob catching item. A higher value will result in a lower chance to catch a mob. For example, a value of 100 will result in a 1% chance to catch a mob,
  a value of 50 will result in a 2% chance to catch a mob, a value of 20 will result in a 5% chance to catch a mob
  a value of 10 will result in a 10% chance to catch a mob.
- `...AllowedMobs`: A list of strings that specifies which mobs are allowed to be caught by the mob catching item.
- `...DeniedMobs`: A list of strings that specifies which mobs are not allowed to be caught by the mob catching item.

### Additional Drop Settings 📄

In this section you can adjust the behavior of specific drops from mobs like egg drops from chicken.
This will allow you to drop specific items from mobs that would not normally drop them or only drop them in specific situations.

- `beeDropHoneycomb`: A boolean value that determines whether bees should drop honeycombs.
- `blazeDropBlazeRod`: A boolean value that determines whether blazes should drop blaze rods.
- `cowDropRawBeef`: A boolean value that determines whether cows should drop raw beef.
- `chickenDropEggs`: A boolean value that determines whether chickens should drop eggs.
- `sheepDropRawMutton`: A boolean value that determines whether sheep should drop raw mutton.
- `witherDropNetherStar`: A boolean value that determines whether the wither should drop a nether star.

## Loot Tables 📦

The mod is using the provided loot tables from the mods to determine which items should be dropped by a mob.
This means if you adjust the loot tables over data files these changes are automatically considered by this mod as well.
