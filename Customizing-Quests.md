# ⚔️ Customizing Quests

The `r3ct_daily_quests.json` file is the heart of the daily tasks system. It contains the entire pool of quests that the mod will randomly select from, sorted by dimension!

**File Location:** `config/r3ct_daily/r3ct_daily_quests.json`

---

## 📝 The JSON Structure

Quests are divided into three main arrays: `"overworld_quests"`, `"nether_quests"`, and `"end_quests"`. Here is a structural example of how a quest is built:

```json
{
  "overworld_quests": [
    {
      "id": "plynny_ogien",
      "name": "r3ct_daily.quest.plynny_ogien.name",
      "description": "r3ct_daily.quest.plynny_ogien.desc",
      "difficulty": 1,
      "action_type": "SUBMIT_ITEMS",
      "target": "minecraft:lava_bucket",
      "amount": 1,
      "required_location": "any",
      "reward_item": "minecraft:magma_block",
      "reward_amount": 2
    },
    {
      "id": "zelazna_protekcja",
      "name": "r3ct_daily.quest.zelazna_protekcja.name",
      "description": "r3ct_daily.quest.zelazna_protekcja.desc",
      "difficulty": 1,
      "action_type": "BUILD_GOLEM",
      "target": "iron",
      "amount": 1,
      "required_location": "structure:#minecraft:village",
      "reward_item": "minecraft:iron_block",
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
* **`required_location`** *(String)*: Forces the quest to be completed in a specific area. Can be `"any"`, a biome (`"biome:#minecraft:is_ocean"` or `"biome:minecraft:dark_forest"`), or a structure (`"structure:#minecraft:village"` or `"structure:minecraft:ancient_city"`).
* **`reward_item`** *(String)*: The registry ID of the item given immediately upon completing this specific quest.
* **`reward_amount`** *(Integer)*: How many of the reward items to give.

---

## ⚙️ Full List of Action Types & Targets

Below is the complete list of all valid `action_type` keys available in the mod, categorized by gameplay style.

### ⛏️ Blocks & Environment
* **`BREAK_BLOCK`** - Mine a block (Target: Block ID or custom `r3ct_daily:` tags).
* **`PLACE_BLOCK`** - Place a block (Target: Block ID or custom `r3ct_daily:` tags).
* **`PLACE_SAPLING`** - Place any sapling (Target: Block ID or `any`).
* **`PLACE_SEED`** - Plant any crop/seed (Target: Block ID or `any`).
* **`COLLECT_HONEY`** - Use a glass bottle on a full beehive/nest.
* **`CHARGE_RESPAWN_ANCHOR`** - Use glowstone on a respawn anchor.
* **`IGNITE_TNT`** - Ignite TNT using Flint & Steel or a Fire Charge.
* **`EMPTY_COMPOSTER`** - Empty a fully composted Composter.
* **`PLAY_JUKEBOX`** - Insert any music disc into a Jukebox.
* **`OPEN_VAULT`** - Unlock a Vault using a Trial Key.
* **`BRUSH_BLOCK`** - Use a brush on suspicious sand/gravel.

### ⚔️ Combat & Mobs
* **`KILL_MOB`** - Kill an entity (Target: Entity ID).
* **`KILL_LOW_HP`** - Kill a mob while having 2 hearts or less (Target: Entity ID or `any`).
* **`KILL_MOB_NO_RAID`** - Kill a pillager OUTSIDE of a raid.
* **`KILL_MOB_IN_RAID`** - Kill a ravager DURING a raid.
* **`KILL_GHAST_FIREBALL`** - Kill a Ghast by deflecting its own fireball back at it.
* **`DEAL_DAMAGE`** / **`TAKE_DAMAGE`** / **`TAKE_DAMAGE_DAY`** - Deal/Take damage (Target: Entity ID or `any`).
* **`POTION_DAMAGE`** - Damage a mob with a splash/lingering potion.
* **`PROJECTILE_DAMAGE`** - Shoot a mob with an arrow.
* **`TRIDENT_SNIPER`** - Hit a mob with a Trident from at least 20 blocks away.
* **`KNOCKBACK_ATTACK`** - Hit a mob while sprinting.
* **`FALLING_ATTACK`** - Hit a mob while falling (fall distance > 3 blocks).
* **`CRITICAL_STRIKE`** - Land a critical melee hit.
* **`BLOCK_PROJECTILE`** - Block a projectile with a shield.
* **`BLOCK_EXPLOSION`** - Block an explosion with a shield.
* **`MACE_SMASH`** - Successfully land a smash attack with a Mace.

### 🐾 Animals & Villagers
* **`TAME_MOB`** - Tame an animal (Target: Entity ID).
* **`BREED_ANIMAL`** - Breed two animals (Target: Entity ID).
* **`CURE_ZOMBIE_VILLAGER`** - Cure a Zombie Villager.
* **`BRUSH_ARMADILLO`** - Use a brush on an Armadillo.
* **`CATCH_FISH_BUCKET`** - Catch a fish in a water bucket.
* **`PIGLIN_BARTER`** - Successfully barter with a Piglin using gold.
* **`INTERACT_ENTITY`** - Interact with an entity (Target: `minecraft:sheep_shear` or `minecraft:snow_golem_shear`).
* **`VILLAGER_PROFESSION`** - Be nearby when a villager claims a new profession.
* **`TRADE`** - Complete any trade with a villager.
* **`TRADE_ITEM`** - Receive a specific item from a trade (Target: Item ID).
* **`TRADE_WANDERING`** - Trade with a Wandering Trader.
* **`TRADE_MASTER`** - Trade with a Master-level villager (Level 5).
* **`BUILD_GOLEM`** - Build a golem (Target: `snow`, `iron`, or `copper`).
* **`MILK_COW`** - Use a bucket on a cow.

### 🏃 Movement & Distance
*(Note: Amount = blocks traveled / distance)*
* **`WALK_DISTANCE`** / **`SPRINT_DISTANCE`** / **`WALK_OR_SPRINT_DISTANCE`**
* **`SWIM_DISTANCE`** / **`BOAT_DISTANCE`** / **`MINECART_DISTANCE`**
* **`HORSE_DISTANCE`** / **`STRIDER_DISTANCE`** / **`PIG_DISTANCE`**
* **`PEARL_DISTANCE`** - Throw an Ender Pearl (Amount = teleport distance).
* **`ELYTRA_FLIGHT_NO_LAND`** - Fly consecutively with an Elytra.
* **`LEVITATION_HEIGHT`** - Gain height while under the Levitation effect.
* **`FALL_FROM_HEIGHT`** - Survive a fall (Target: Height integer, e.g., `"30"`).
* **`JUMP`** - Number of times jumped.

### 🛠️ Crafting, Items & Inventory
* **`CRAFT_ITEM`** - Craft an item (Target: Item ID).
* **`CRAFT_FENCE_GATE`** / **`CRAFT_BOAT_WITH_CHEST`** - Craft specific item types.
* **`BREAK_ITEM`** - Deplete an item's durability until it breaks.
* **`CONSUME_ITEM`** - Eat/drink an item.
* **`USE_ITEM`** / **`THROW_EGG`** - Use an item.
* **`SUBMIT_ITEMS`** - Submit gathered items through the GUI to complete the quest (Target: Item ID or `r3ct_daily:` tag).
* **`USE_LOOM`** / **`GRINDSTONE_ITEM`** / **`TRIM_ARMOR`** - Modify items in specific GUI menus.
* **`SMELT_ITEM`** / **`BLAST_SMELT`** / **`SMELT_NUGGETS`** - Smelt items in a furnace/blast furnace/smoker.
* **`BREW_POTION`** / **`BREW_POTION_LEVEL_2`** / **`BREW_POTION_EXTENDED`** / **`BREW_SPLASH_POTION`** - Brew potions in a brewing stand.
* **`ENCHANT_ITEM`** - Enchant any item in the Enchanting Table.
* **`ENCHANT_WITH`** - Apply a specific enchantment (Target: Enchantment ID, e.g., `minecraft:unbreaking`).
* **`FISHING`** - Catch fish/items using a fishing rod (Target: Item ID or `r3ct_daily:raw_fishes`).

### 🌍 Exploration & Misc
* **`VISIT_BIOME`** / **`TIME_IN_BIOME`** - Be in a specific biome (Target: Biome ID like `ocean`, `pale_garden`, `cherry_grove`).
* **`ENTER_STRUCTURE`** - Enter a specific structure (Target: Structure ID like `minecraft:end_city`).
* **`TIME_BELOW_Y0`** - Spend time below Y=0.
* **`ALTITUDE_HIGH`** - Spend time above Y=200.
* **`HAS_EFFECTS`** - Have a specific number of simultaneous potion effects (Target: integer, e.g., `"3"`).
* **`HEAL`** - Restore missing health (Amount = health points).
* **`SLEEP_IN_BED`** - Successfully sleep in a bed (Pair with `"required_location": "structure:#minecraft:village"` for village sleeping).
* **`SWIM_LAVA_FIRE_RES`** - Swim in lava while Fire Resistance is active.
* **`HERO_OF_THE_VILLAGE`** - Have the Hero of the Village effect active.
* **`RING_BELL`** - Ring a bell.

---

## 🎯 Custom `r3ct_daily:` Namespace Tags

Sometimes you want a quest (or a reward) to use multiple items without creating separate tasks. We've hardcoded these specific `r3ct_daily:` tags that you can use as the `target` or `reward_item` parameter:

### Targets for `BREAK_BLOCK`
* `r3ct_daily:oak_logs`, `r3ct_daily:birch_logs`, `r3ct_daily:spruce_logs`, `r3ct_daily:jungle_logs`, `r3ct_daily:acacia_logs`, `r3ct_daily:dark_oak_logs`, `r3ct_daily:mangrove_logs`, `r3ct_daily:cherry_logs`, `r3ct_daily:pale_oak_logs` *(Accepts logs, wood, stripped variants)*
* `r3ct_daily:coal_ores`, `r3ct_daily:iron_ores`, `r3ct_daily:gold_ores`, `r3ct_daily:copper_ores`, `r3ct_daily:diamond_ores`, `r3ct_daily:lapis_ores`, `r3ct_daily:nether_quartz_ores`, `r3ct_daily:redstone_ores` *(Accepts regular and Deepslate variants)*

### Targets for `PLACE_BLOCK`
* `r3ct_daily:beds` *(Places any bed)*

### Targets for `CRAFT_ITEM`
* `r3ct_daily:banner_patterns` *(Any banner pattern)*
* `r3ct_daily:harnesses` *(Any item ending with _harness)*
* `r3ct_daily:clock_or_compass` *(Craft either a clock or a compass)*

### Targets for `SUBMIT_ITEMS` & `FISHING`
* `r3ct_daily:mushrooms` *(Red or Brown)*
* `r3ct_daily:sniffer_seeds` *(Torchflower Seeds or Pitcher Pod)*
* `r3ct_daily:flowers` *(Any item in the `#minecraft:flowers` tag)*
* `r3ct_daily:leaves` *(Any item in the `#minecraft:leaves` tag)*
* `r3ct_daily:wool` *(Any item in the `#minecraft:wool` tag)*
* `r3ct_daily:raw_fishes` *(Any item in the `#minecraft:fishes` tag)*
* `r3ct_daily:eggs` *(Regular, Brown, or Blue eggs)*
* `r3ct_daily:froglights` *(Ochre, Verdant, or Pearlescent Froglight)*
* `r3ct_daily:full_beehive` *(A Beehive/Nest containing 3 or more bees)*

### Targets for Biomes (`VISIT_BIOME`)
* `r3ct_daily:frozen_biomes` *(Any snowy/icy/frozen biome or grove)*

### Custom Loot for `reward_item`
You can also use custom tags to give players randomized or pre-enchanted loot directly from individual quests:
* `r3ct_daily:random_dye` / `r3ct_daily:random_wool` / `r3ct_daily:random_carpet`
* `r3ct_daily:random_potion` / `r3ct_daily:random_sapling` / `r3ct_daily:random_coral_block`
* `r3ct_daily:random_pottery_sherd` / `r3ct_daily:random_job_block`
* Pre-enchanted books: `r3ct_daily:efficiency_3_book`, `r3ct_daily:sharpness_2_book`, `r3ct_daily:feather_falling_3_book`, `r3ct_daily:infinity_book`, `r3ct_daily:unbreaking_2_book`
* Custom Potions: `r3ct_daily:healing_2_potion`, `r3ct_daily:slow_falling_potion`, `r3ct_daily:night_vision_potion`, `r3ct_daily:water_breathing_potion`, `r3ct_daily:speed_potion`, `r3ct_daily:fire_resistance_potion`, `r3ct_daily:regeneration_potion`
* Special Items: `r3ct_daily:firework_tier_3`

---

## ⚠️ Important Note on `r3ct_daily:` Namespaces

In the default configuration, you will notice some targets and rewards using the `r3ct_daily:` namespace. These are **hardcoded custom features** specifically built into the mod's backend.

**What you need to know when making custom quests:**
1. **You can safely use the existing ones:** If an `r3ct_daily:` tag is already present in the default file, you can copy it and use it.
2. **Do NOT invent new ones:** Writing something like `"r3ct_daily:my_custom_item"` will not work.
3. **Stick to standard IDs:** When creating entirely new quests, always use standard registries like `minecraft:diamond`, `minecraft:zombie`, or IDs from other mods like `create:andesite_alloy`.