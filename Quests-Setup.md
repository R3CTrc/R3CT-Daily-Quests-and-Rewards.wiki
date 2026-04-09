# ⚔️ Quests Setup

The `quests.json` file is the heart of the daily tasks system. It contains the entire pool of quests that the mod will randomly select from. 

**File Location:** `config/r3ct/quests.json`

---

## 📝 The JSON Structure

Unlike standard flat lists, the quests are divided into three distinct categories based on dimensions. This ensures players get a balanced variety of tasks.

The file uses three main arrays: `"overworld_quests"`, `"nether_quests"`, and `"end_quests"`. Here is a structural example:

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
  ],
  "end_quests": [
    {
      "id": "as_przestworzy",
      "name": "r3ct.quest.as_przestworzy.name",
      "description": "r3ct.quest.as_przestworzy.desc",
      "difficulty": 2,
      "action_type": "ELYTRA_FLIGHT_NO_LAND",
      "target": "any",
      "amount": 2000,
      "points": 4,
      "reward_item": "r3ct:firework_tier_3",
      "reward_amount": 16
    }
  ]
}
```

---

## 🔍 Parameter Breakdown

Every quest requires specific parameters to function.

* **`id`** *(String)*: A unique internal identifier for the quest.
* **`name` & `description`** *(String)*: The text shown in the GUI. 
  * *Note:* By default, these use Translation Keys (e.g., `r3ct.quest.id.name`) to support multiple languages via Resource Packs. However, you can simply write normal text here like `"Mine 10 Iron"`.
* **`difficulty`** *(Integer)*: The tier of the quest. Typically `0` (Easy), `1` (Medium), or `2` (Hard).
* **`action_type`** *(String)*: The exact trigger required to progress the quest. *(See section below).*
* **`target`** *(String)*: What the player needs to interact with. It can be a specific item (`minecraft:diamond`), a biome (`desert`), or simply `"any"` if the action itself is enough.
* **`amount`** *(Integer)*: The number of times or distance required to complete the task.
* **`points`** *(Integer)*: How many streak/ranking points the player earns upon completion.
* **`reward_item`** *(String)*: The registry name of the item given to the player.
* **`reward_amount`** *(Integer)*: How many of the reward items to give.

---

## ⚙️ Action Types & Targets

The mod features a massive library of built-in triggers. 

### Standard Actions
These actions require a specific `target` (like a block, item, or mob ID):
* `"BREAK_BLOCK"` (Target: `minecraft:obsidian`)
* `"PICKUP_ITEM"` (Target: `minecraft:sugar_cane`)
* `"KILL_MOB"` (Target: `minecraft:zombie`)
* `"CRAFT_ITEM"`, `"SMELT_ITEM"`, `"TAME_MOB"`, `"BREED_ANIMAL"`

### Specialized Actions
These actions are highly specific and usually use `"any"` as the target, as the action itself is the entire objective:
* `"ELYTRA_FLIGHT_NO_LAND"` - Fly with Elytra without touching the ground (Amount = Distance).
* `"CURE_ZOMBIE_VILLAGER"` - Cure a zombie villager.
* `"SILK_TOUCH_BEE_NEST"` - Mine a bee nest using a Silk Touch tool.
* `"BLOCK_PROJECTILE"` - Block an incoming projectile with a shield.
* `"SWIM_LAVA_FIRE_RES"` - Swim in lava while having the Fire Resistance effect.

---

## 🎁 Custom `r3ct:` Features

You might notice that some targets and rewards use the `r3ct:` namespace instead of `minecraft:`. This is a powerful feature built into the mod!

### 1. Custom Targets (Groups)
Instead of creating 10 different quests for every type of wood, you can use built-in groups as your `target`:
* `"r3ct:oak_logs"`, `"r3ct:birch_logs"`, etc. - Accepts any log or wood variant of that tree.
* `"r3ct:flowers"` - Accepts any small flower.
* `"r3ct:iron_ores"`, `"r3ct:gold_ores"` - Accepts both standard and deepslate variants.

### 2. Custom Rewards (Randomizers & Special Items)
You can reward players with dynamic items or pre-enchanted gear by using these special IDs in the `reward_item` field:
* `"r3ct:random_dye"`, `"r3ct:random_head"`, `"r3ct:random_wool"` - Gives a random item from that category.
* `"r3ct:slow_falling_potion"`, `"r3ct:regeneration_potion"` - Gives a correctly brewed potion.
* `"r3ct:efficiency_3_book"`, `"r3ct:infinity_book"` - Gives an Enchanted Book with the specific enchantment.