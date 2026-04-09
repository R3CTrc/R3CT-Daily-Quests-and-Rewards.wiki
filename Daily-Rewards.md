# 📅 Daily Rewards Setup

The `daily_rewards.json` file controls the loot players receive simply for logging into the server consecutive days in a row. It features a tiered progression system, rewarding players with better loot the longer they maintain their streak!

**File Location:** `config/r3ct/daily_rewards.json`

---

## 📝 The JSON Structure & Day Tiers

The file is divided into three main day tiers: `"days_1_to_4"`, `"days_5_to_6"`, and `"day_7"`. 
Inside each tier, you will find **nested arrays** (arrays within arrays). This represents the **Reward Pools**.

```json
{
  "days_1_to_4": [
    [
      { "item": "minecraft:leather", "min_amount": 4, "max_amount": 16, "weight": 100 },
      { "item": "minecraft:iron_ingot", "min_amount": 4, "max_amount": 8, "weight": 100 }
    ],
    [
      { "item": "minecraft:cooked_beef", "min_amount": 4, "max_amount": 8, "weight": 100 },
      { "item": "minecraft:cooked_chicken", "min_amount": 4, "max_amount": 8, "weight": 100 }
    ]
  ],
  "day_7": [
    [
      { "item": "minecraft:netherite_scrap", "min_amount": 2, "max_amount": 2, "weight": 100 }
    ]
  ]
}
```

---

## 🎲 How the Reward Pools Work

Notice how `days_1_to_4` in the example above contains **two** separate blocks (pools) of items? 
When a player claims their reward for Day 2, the mod will:
1. Roll **one** random item from the first pool (e.g., Iron Ingot).
2. Roll **one** random item from the second pool (e.g., Cooked Beef).
3. Give **both** items to the player!

By adding more pools (brackets `[...]`) inside a day tier, you increase the total number of distinct items a player receives at once.

---

## 🔍 Parameter Breakdown

Every object inside the pools uses the same logic:

* **`item`** *(String)*: The ID of the item (e.g., `minecraft:gold_ingot` or a custom tag like `r3ct:random_trim_template`).
* **`min_amount`** *(Integer)*: Minimum drop quantity.
* **`max_amount`** *(Integer)*: Maximum drop quantity.
* **`weight`** *(Integer)*: The chance of this specific item being chosen **from its specific pool**. Higher weight = higher chance.

---

## 💡 Balancing Tips
* **The Day 7 Milestone:** The `"day_7"` tier is the ultimate weekly reward. It is highly recommended to put rare, high-value items here (like Netherite, Enchanted Golden Apples, or exclusive modded items) to keep players motivated to log in every day.
* **Food & Resources:** Use the multiple pools system to ensure players get a balanced mix of items daily (e.g., Pool 1 = Building blocks, Pool 2 = Food, Pool 3 = Small utility items).