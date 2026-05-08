# ⚔️ Quests Setup

The `r3ct_daily_quests.json` file is the heart of the daily tasks system. It contains the entire pool of quests that the mod will randomly select from, sorted by dimension!

**File Location:** `config/r3ct_daily/r3ct_daily_quests.json`

---

## 📝 The JSON Structure

Quests are divided into three main arrays: `"overworld_quests"`, `"nether_quests"`, and `"end_quests"`. Here is a structural example:

```json
{
  "overworld_quests": [
    {
      "id": "plynny_ogien",
      "name": "r3ct.quest.plynny_ogien.name",
      "description": "r3ct.quest.plynny_ogien.desc",
      "difficulty": 0,
      "action_type": "PICKUP_ITEM",
      "target": "minecraft:lava_bucket",
      "amount": 1,
      "points": 1,
      "reward_item": "minecraft:magma_block",
      "reward_amount": 3
    }
  ],
  "nether_quests": [
    {
      "id": "pradawny_skarb",
      "name": "r3ct.quest.pradawny_skarb.name",
      "description": "r3ct.quest.pradawny_skarb.desc",
      "difficulty": 2,
      "action_type": "BREAK_BLOCK",
      "target": "minecraft:ancient_debris",
      "amount": 1,
      "points": 4,
      "reward_item": "minecraft:netherite_scrap",
      "reward_amount": 1
    }
  ]
}
```

---

## 🔍 Parameter Breakdown

* **`id`** *(String)*: A unique internal identifier for the quest.
* **`name` & `description`** *(String)*: The text shown in the GUI. Uses Translation Keys by default to support multi-language, but you can write standard text like `"Mine 10 Iron"`.
* **`difficulty`** *(Integer)*: `0` (Easy), `1` (Medium), or `2` (Hard).
* **`action_type`** *(String)*: The exact trigger required to progress the quest. *(See section below).*
* **`target`** *(String)*: What the player needs to interact with (`minecraft:diamond`, `desert`, or `"any"`).
* **`amount`** *(Integer)*: The number of times or distance required.
* **`points`** *(Integer)*: Points earned towards the global Milestone bar.
* **`reward_item`** *(String)*: The registry ID of the item given.
* **`reward_amount`** *(Integer)*: How many of the reward items to give.

---

## ⚙️ Full List of Action Types & Targets

Below is the complete list of all valid `action_type` keys available in the mod, categorized by gameplay style. 

### ⛏️ Blocks & Environment
* **`BREAK_BLOCK`** - Mine a block (Target: Block ID or custom `r3ct:` tags).
* **`PLACE_BLOCK`** - Place a block (Target: Block ID).
* **`PLACE_SAPLING`** - Place any sapling (Target: Block ID).
* **`PLACE_SEED`** - Plant any crop/seed (Target: Block ID).
* **`PLACE_BED_IN_VILLAGE`** - Place a bed within a village boundary.
* **`COLLECT_HONEY`** - Use a glass bottle on a full beehive/nest.
* **`CHARGE_RESPAWN_ANCHOR`** - Use glowstone on a respawn anchor.
* **`IGNITE_TNT`** - Ignite TNT using Flint & Steel or a Fire Charge.
* **`EMPTY_COMPOSTER`** - Empty a fully composted Composter.
* **`PLAY_JUKEBOX`** - Insert any music disc into a Jukebox.

### ⚔️ Combat & Mobs
* **`KILL_MOB`** - Kill an entity (Target: Entity ID).
* **`KILL_LOW_HP`** - Kill a mob while having 2 hearts or less (Target: Entity ID).
* **`KILL_MOB_IN_NETHER`** - Specifically kill skeletons in the Nether.
* **`KILL_MOB_NO_RAID`** - Kill a pillager OUTSIDE of a raid.
* **`KILL_MOB_IN_RAID`** - Kill a ravager DURING a raid.
* **`KILL_MOB_VILLAGE`** - Kill a monster within village boundaries.
* **`KILL_GHAST_FIREBALL`** - Kill a Ghast by deflecting its own fireball back at it.
* **`DEAL_DAMAGE`** / **`TAKE_DAMAGE`** / **`TAKE_DAMAGE_DAY`** - Deal/Take damage (Target: Entity ID).
* **`POTION_DAMAGE`** - Damage a mob with a splash/lingering potion.
* **`PROJECTILE_DAMAGE`** - Shoot a mob with an arrow.
* **`TRIDENT_SNIPER`** - Hit a mob with a Trident from at least 20 blocks away.
* **`KNOCKBACK_ATTACK`** - Hit a mob while sprinting.
* **`FALLING_ATTACK`** - Hit a mob while falling (fall distance > 3 blocks).
* **`CRITICAL_STRIKE`** - Land a critical melee hit.
* **`BLOCK_PROJECTILE`** - Block a projectile with a shield.
* **`BLOCK_EXPLOSION`** - Block a Creeper explosion with a shield (must be within 5 blocks).

### 🐾 Animals & Villagers
* **`TAME_MOB`** - Tame an animal (Target: Entity ID).
* **`BREED_ANIMAL`** - Breed two animals (Target: Entity ID, or `minecraft:mule`).
* **`CURE_ZOMBIE_VILLAGER`** - Cure a Zombie Villager.
* **`BRUSH_ARMADILLO`** - Use a brush on an Armadillo.
* **`CATCH_FISH_BUCKET`** - Catch a fish in a water bucket.
* **`PIGLIN_BARTER`** - Successfully barter with a Piglin using gold.
* **`INTERACT_ENTITY`** - Currently used for shearing sheep (Target: `minecraft:sheep_shear`).
* **`VILLAGER_PROFESSION`** - Be nearby when a villager claims a new profession (Target: Profession ID).
* **`TRADE`** - Complete any trade with a villager.
* **`TRADE_ITEM`** - Receive a specific item from a trade (Target: Item ID).
* **`TRADE_SELL`** - Give a specific item to a villager in a trade (Target: Item ID).
* **`TRADE_WANDERING`** - Trade with a Wandering Trader.
* **`TRADE_MASTER`** - Trade with a Master-level villager (Level 5).
* **`BUILD_GOLEM`** - Build a golem/boss (Target: `snow`, `iron`, `copper`, or `wither`).

### 🏃 Movement & Distance
*(Note: Amount = blocks traveled / distance)*
* **`WALK_DISTANCE`** / **`SPRINT_DISTANCE`** / **`WALK_OR_SPRINT_DISTANCE`**
* **`SWIM_DISTANCE`** / **`BOAT_DISTANCE`** / **`MINECART_DISTANCE`** * **`HORSE_DISTANCE`** / **`STRIDER_DISTANCE`**
* **`PEARL_DISTANCE`** - Throw an Ender Pearl (Amount = teleport distance).
* **`ELYTRA_FLIGHT_NO_LAND`** - Fly consecutively with an Elytra.
* **`LEVITATION_HEIGHT`** - Gain height while under the Levitation effect.
* **`FALL_FROM_HEIGHT`** - Survive a fall (Target: Height integer, e.g., `"50"`).
* **`JUMP`** - Number of times jumped.

### 🛠️ Crafting, Items & Inventory
* **`CRAFT_ITEM`** - Craft an item (Target: Item ID).
* **`CRAFT_FENCE_GATE`** / **`CRAFT_BOAT_WITH_CHEST`** - Craft specific item types.
* **`BREAK_ITEM`** - Deplete an item's durability until it breaks.
* **`CONSUME_ITEM`** - Eat/drink an item.
* **`USE_ITEM`** / **`THROW_EGG`** - Use an item.
* **`HAS_ITEMS`** - Keep specific items in the inventory.
* **`USE_LOOM`** / **`GRINDSTONE_ITEM`** / **`TRIM_ARMOR`** - Modify items in specific GUI menus.
* **`SMELT_ITEM`** / **`BLAST_SMELT`** / **`SMELT_NUGGETS`** - Smelt items in a furnace/blast furnace/smoker.
* **`BREW_POTION`** / **`BREW_POTION_LEVEL_2`** / **`BREW_POTION_EXTENDED`** - Brew potions in a brewing stand.
* **`ENCHANT_ITEM`** - Enchant any item in the Enchanting Table.
* **`ENCHANT_WITH`** - Apply a specific enchantment (Target: Enchantment ID, e.g., `minecraft:unbreaking`).

### 🌍 Exploration & Misc
* **`VISIT_BIOME`** / **`TIME_IN_BIOME`** - Be in a specific biome (Target: Biome ID or `ocean`).
* **`ENTER_STRUCTURE`** - Enter a specific structure (Target: Structure ID).
* **`TIME_BELOW_Y0`** - Spend time below Y=0.
* **`ALTITUDE_HIGH`** - Spend time above Y=200.
* **`HAS_EFFECTS`** - Have a specific number of simultaneous potion effects (Target: integer, e.g., `"3"`).
* **`HEAL`** - Restore missing health (Amount = health points).
* **`SLEEP_IN_VILLAGE`** - Successfully sleep in a bed within village boundaries.
* **`SWIM_LAVA_FIRE_RES`** - Swim in lava while Fire Resistance is active.
* **`HERO_OF_THE_VILLAGE`** - Have the Hero of the Village effect active.

---

## 🎯 Custom `r3ct:` Target Tags

Sometimes you want a quest to accept multiple blocks or items without creating 10 separate tasks. We've hardcoded these specific `r3ct:` tags that you can use as the `target` parameter for specific action types:

### For `BREAK_BLOCK`
* `r3ct:oak_logs`, `r3ct:birch_logs`, `r3ct:spruce_logs`, `r3ct:jungle_logs`, `r3ct:acacia_logs`, `r3ct:dark_oak_logs`, `r3ct:mangrove_logs`, `r3ct:cherry_logs`, `r3ct:pale_oak_logs` *(Accepts logs, wood, stripped variants)*
* `r3ct:coal_ores`, `r3ct:iron_ores`, `r3ct:gold_ores`, `r3ct:copper_ores`, `r3ct:diamond_ores`, `r3ct:lapis_ores`, `r3ct:nether_quartz_ores`, `r3ct:redstone_ores` *(Accepts regular and Deepslate variants)*

### For `CRAFT_ITEM`
* `r3ct:banner_patterns` *(Any banner pattern)*
* `r3ct:harnesses` *(Any item ending with _harness)*
* `r3ct:clock_or_compass` *(Craft either a clock or a compass)*

### For `BREAK_ITEM`
* `r3ct:boots` *(Break any type of boots through durability loss)*

### For `SMELT_ITEM`
* `r3ct:glazed_terracotta` *(Smelt any terracotta into its glazed version)*

### For `HAS_ITEMS`
* `r3ct:mushrooms` *(Red or Brown)*
* `r3ct:sniffer_seeds` *(Torchflower Seeds or Pitcher Pod)*
* `r3ct:flowers` *(Any item in the `#minecraft:flowers` tag)*
* `r3ct:leaves` *(Any item in the `#minecraft:leaves` tag)*
* `r3ct:raw_fishes` *(Any item in the `#minecraft:fishes` tag)*
* `r3ct:eggs` *(Regular, Brown, or Blue eggs)*
* `r3ct:full_beehive` *(A Beehive/Nest containing 3 or more bees)*

### For Biomes
* `r3ct:frozen_biomes` *(Any snowy/icy/frozen biome or grove)*

---

## ⚠️ Important Note on `r3ct:` Namespaces

In the default configuration, you will notice some targets and rewards using the `r3ct:` namespace (e.g., Target: `"r3ct:flowers"`, Reward: `"r3ct:random_dye"`). 

These are **hardcoded custom features** specifically built into the mod's backend for those exact default quests.

**What you need to know when making custom quests:**
1. **You can safely use the existing ones:** If an `r3ct:` tag is already present in the default file, you can copy it and use it.
2. **Do NOT invent new ones:** Writing something like `"r3ct:my_custom_item"` will not work. 
3. **Stick to standard IDs:** When creating entirely new quests, always use standard registries like `minecraft:diamond`, `minecraft:zombie`, or IDs from other mods like `create:andesite_alloy`.