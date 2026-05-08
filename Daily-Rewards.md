# 📅 Daily Rewards Setup

The `r3ct_daily_rewards.json` file controls the loot players receive simply for logging into the server. It features a tiered progression system, rewarding players with better loot the further they are in their 7-day week!

*Note: Missing a day does NOT reset your 7-day progress. It only resets your Streak Multiplier!*

**File Location:** `config/r3ct_daily/r3ct_daily_rewards.json`

---

## 📝 The JSON Structure & Day Tiers

The file is divided into three main day tiers: `"days_1_to_4"`, `"days_5_to_6"`, and `"day_7"`. 
Inside each tier, you will find **nested arrays** (arrays within arrays). This represents the **Reward Pools**.

```json
{
  "days_1_to_4": [
    [
      { "item": "minecraft:leather", "min_amount": 4, "max_amount": 16, "weight": 100, "color": "&e" },
      { "item": "minecraft:iron_ingot", "min_amount": 4, "max_amount": 8, "weight": 100, "color": "&f" }
    ],
    [
      { "item": "minecraft:cooked_beef", "min_amount": 4, "max_amount": 8, "weight": 100, "color": "&c" }
    ]
  ],
  "day_7": [
    [
      { "item": "minecraft:netherite_scrap", "min_amount": 2, "max_amount": 2, "weight": 100, "color": "&4" }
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

* **`item`** *(String)*: The ID of the item (e.g., `minecraft:gold_ingot`).
* **`min_amount`** *(Integer)*: Minimum drop quantity.
* **`max_amount`** *(Integer)*: Maximum drop quantity.
* **`weight`** *(Integer)*: The chance of this specific item being chosen **from its specific pool**.
* **`color`** *(String)*: Colors the tooltip text in the GUI using standard Minecraft color codes (`&a`, `&b`, etc.).

---

## 💡 Balancing Tips
* **The Day 7 Milestone:** The `"day_7"` tier is the ultimate weekly reward. Put rare, high-value items here (like Netherite, Enchanted Golden Apples, or exclusive modded items).
* **Food & Resources:** Use the multiple pools system to ensure players get a balanced mix of items daily (e.g., Pool 1 = Building blocks, Pool 2 = Food, Pool 3 = Small utility items).