# 🤖 Automation

A Mob Farm keeps its drops in its output slots until you take them out. You don't have to do that
by hand: hoppers, pipes and storage mods can empty the farm for you.

## 📤 The Basics

- Items come out of the bottom and the four sides of the farm.
- The top of the farm gives out nothing.
- A plain hopper under or next to the farm already works.
- If nothing takes the items out, the farm fills up and stops with the status *"Full, free up
  space!"*.

> 💡 You can also turn a farm on and off with redstone. See
> [Redstone Control](Mob-Farm#-redstone-control).

## 🧪 Example Setups

All setups below are tested and work.

### ⚙️ Create: Belt and Mechanical Arm

Three farms sit above a Create belt. The drops travel along the belt, and a Mechanical Arm puts
them into a chest.

![Create belt and Mechanical Arm](images/automation/create_belt.png)

### ⚙️ Create: Chutes

The farm sits on top of a column of Create chutes. The items fall down the chutes into a chest.

![Create chutes](images/automation/create_chute.png)

### 💠 Applied Energistics 2

An ME Import Bus pulls the drops out of the farm into the ME network. A Storage Bus on a chest
stores them there.

![Applied Energistics 2](images/automation/applied_energistics.png)

### 🔶 Refined Storage

An Importer pulls the drops out of the farm. An External Storage on a chest stores them there.

![Refined Storage](images/automation/refined_storage.png)

### 🟨 Pipez

An item pipe takes the drops out of the farm and carries them into a chest.

![Pipez](images/automation/pipez.png)

### 🛢️ Sophisticated Storage

Three different farms each sit on a Sophisticated Storage block with a Hopper Upgrade. The
upgrade pulls the drops out of the farm above it.

![Sophisticated Storage](images/automation/sophisticated_storage.png)

### 🗄️ Storage Drawers

A hopper under the farm feeds a wall of Storage Drawers.

![Storage Drawers](images/automation/storage_drawers.png)

## 💡 Tips

- A high-tier farm with upgrades makes items fast. For big setups, use fast transport like LaserIO,
  XNet or Integrated Dynamics.
- Filters in the farm decide what the farm keeps. Unwanted drops never reach your pipes. See
  [Filter Upgrades](Mob-Farm#-filter-upgrades).
- With Jade installed, look at a farm to see its mob, status, next drop and redstone mode. See
  [Mod Support](Mod-Support-and-Mod-Pack-Support#-jade).

## 🔗 Related

- [Mob Farm](Mob-Farm) - setting up the farm.
- [Mob Farm Processing](Mob-Farm-Processing) - what happens when the farm is full.
