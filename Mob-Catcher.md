# 🕸️ Mob Catcher

A Mob Catcher picks up a living mob and keeps it inside. Then you put the catcher into a
[Mob Farm](Mob-Farm). It's the way to choose exactly which mob you want to farm.

> 💡 No catcher? A [Mob Capture Card](Mob-Capture-Card) does the same job, and you find cards by
> killing mobs or fishing.

## 🎯 How to Catch a Mob

1. Hurt the mob first. Most catchers only work on weak mobs. The net needs the mob at half
   health or less.
2. Hold the catcher and right-click the mob.
3. The mob disappears into the catcher. The catcher starts to glow.

![Catching a cow with the Enduring Capture Net](images/catch_mob_with_net.png)

4. Right-click a Mob Farm with the full catcher. The mob moves into the farm.

![The cow is now inside the Mob Farm](images/mob_farm_with_cow.png)

To let the mob go again, right-click an empty spot on the ground. The catcher is empty afterwards
and can catch the next mob.

### ❌ When It Doesn't Work

The game tells you why:

- *"… is too strong to capture, try weakening it first."* – Hurt the mob more.
- *"… is too large to capture with this item."* – Use a bigger catcher.
- *"… is not on the allow list"* or *"… is on the deny list"* – The server doesn't allow this mob
  for this catcher.

Each catch uses one durability point. Failed tries cost nothing. When the last point is used up, the
catcher breaks.

## 📦 The Catchers

| Catcher                       | Uses      | Mob health needed | Biggest mob (width x height) |
|-------------------------------|-----------|-------------------|------------------------------|
| Enduring Capture Net          | 64        | 50% or less       | 0.9 x 1.4 blocks             |
| Ironbound Containment Cage    | 32        | 25% or less       | 1.5 x 2.0 blocks             |
| Mystic Binding Crystal        | 32        | 25% or less       | 3.0 x 4.0 blocks             |
| Void Binding Chain            | 16        | 20% or less       | 4.0 x 6.0 blocks             |
| Creative Mob Catcher          | Unlimited | Any               | Any                          |

### 🥅 Enduring Capture Net

![Enduring Capture Net](images/enduring_capture_net.png)

The first catcher. Good for small animals like chickens, cows, pigs and sheep. Taller mobs, such as
zombies, need the cage.

<details>
  <summary>Crafting Recipe</summary>

![Enduring Capture Net Recipe](images/recipes/mob_catcher/enduring_capture_net.png)
</details>

### 🛠️ Ironbound Containment Cage

![Ironbound Containment Cage](images/ironbound_containment_cage.png)

For bigger mobs. The mob has to be weaker: a quarter of its health or less.

<details>
  <summary>Crafting Recipe</summary>

![Ironbound Containment Cage Recipe](images/recipes/mob_catcher/ironbound_containment_cage.png)
</details>

### 🔮 Mystic Binding Crystal

![Mystic Binding Crystal](images/mystic_binding_crystal.png)

For very large mobs.

<details>
  <summary>Crafting Recipe</summary>

![Mystic Binding Crystal Recipe](images/recipes/mob_catcher/mystic_binding_crystal.png)
</details>

### 🪢 Void Binding Chain

![Void Binding Chain](images/void_binding_chain.png)

For the biggest mobs, including large modded mobs. It has only 16 uses, so use them well.

<details>
  <summary>Crafting Recipe</summary>

![Void Binding Chain Recipe](images/recipes/mob_catcher/void_binding_chain.png)
</details>

### ✨ Creative Mob Catcher

![Creative Mob Catcher](images/creative_mob_catcher.png)

Only in creative mode or with commands. It catches any mob, of any size and health, and never
breaks. Made for map makers and server admins.

## 📜 Configuration

Server owners can change every catcher in `config/easy_mob_farm/mob_catcher.cfg`. They can also
turn off the catcher recipes, so players can only use Mob Capture Cards.

### ⚙️ Settings per Catcher

- Allow and deny lists: which mobs this catcher may catch.
  - As soon as the `AllowList` has an entry, all other mobs are blocked.
  - Mobs on the `AllowList` can be caught even if they are bigger than the size limit.

  ```properties
  EnduringCaptureNet:AllowList=minecraft:cow,minecraft:sheep,minecraft:chicken
  VoidBindingChain:DenyList=minecraft:endermite,minecraft:ender_dragon,minecraft:wither
  ```

- Size and health limits:
  - `MaxEntityHeightToCapture`
  - `MaxEntityWidthToCapture`
  - `RequiredHealthPercentageToCapture` – the mob's health must be at or below this share
    (`0.5` = 50%).

- Durability: how many catches before the catcher breaks.

  ```properties
  EnduringCaptureNet:MaxDurability=64
  ```

### 🚫 Turning Off Recipes

`Enabled=false` removes the crafting recipe of a catcher. Catchers that already exist keep working,
and you can still get them with commands or in creative mode.

```properties
EnduringCaptureNet:Enabled=false
```

### 📝 Example Configuration

This example allows only cows, sheep and chickens for the net and turns off its recipe. The cage
uses the default values.

```properties
EnduringCaptureNet:AllowList=minecraft:cow,minecraft:sheep,minecraft:chicken
EnduringCaptureNet:DenyList=
EnduringCaptureNet:Enabled=false
EnduringCaptureNet:MaxDurability=64
EnduringCaptureNet:MaxEntityHeightToCapture=1.4
EnduringCaptureNet:MaxEntityWidthToCapture=0.9
EnduringCaptureNet:RequiredHealthPercentageToCapture=0.5

IronboundContainmentCage:AllowList=
IronboundContainmentCage:DenyList=
IronboundContainmentCage:Enabled=true
IronboundContainmentCage:MaxDurability=32
IronboundContainmentCage:MaxEntityHeightToCapture=2.0
IronboundContainmentCage:MaxEntityWidthToCapture=1.5
IronboundContainmentCage:RequiredHealthPercentageToCapture=0.25
```

## 🔗 Related

- [Mob Capture Card](Mob-Capture-Card) - the other way to get a mob.
- [Mob Farm](Mob-Farm) - where the caught mob goes.
