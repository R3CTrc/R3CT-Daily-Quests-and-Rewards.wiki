# 🎁 Loot & Rewards System

The `r3ct_daily_rewards.json` file is the ultimate master configuration for all loot given by the mod. It combines daily login rewards, streak bonuses, daily quest completion loot, and long-term milestones into one easy-to-manage file.

**File Location:** `config/r3ct_daily/r3ct_daily_rewards.json`

---

## 📝 The JSON Structure

The file is divided into several distinct categories. Here is a simplified structural example showing how the different reward types are formatted:

```json
{
  "days_1_to_4": [
    [
      { "item": "minecraft:coal", "min_amount": 8, "max_amount": 24, "chance": 50 },
      { "item": "minecraft:iron_ingot", "min_amount": 4, "max_amount": 8, "chance": 50 }
    ]
  ],
  "streak_days_1_to_4": [
    { "item": "minecraft:golden_carrot", "min_amount": 2, "max_amount": 4, "chance": 100 }
  ],
  "quest_completion": [
    { "item": "minecraft:emerald", "min_amount": 4, "max_amount": 8, "chance": 100, "color": "&a" }
  ],
  "milestones": {
    "point_50":  { "item": "minecraft:experience_bottle", "amount": 16, "color": "&a" }
  },
  "bonuses": {
    "bonus_7":   { "item": "minecraft:emerald_block", "amount": 3, "color": "&a" }
  }
}

```

---

## 🎲 Reward Categories Explained

### 1. Daily Login Rewards (`days_1_to_4`, `days_5_to_6`, `day_7`)

These control the loot players receive simply for logging in and opening the Reward GUI.
They feature a **Tiered Pool System**:

* You will notice these use **nested arrays** (arrays within arrays like `[ [ ... ], [ ... ] ]`).
* Each inner array `[ ... ]` represents a **Reward Pool**.
* When a player claims a reward, the mod will roll **one item from every pool** provided for that day.
* *Example:* If `days_1_to_4` has 3 inner arrays, the player receives 3 distinct items at once!

### 2. Streak Bonuses (`streak_days_X_to_Y`)

If a player manages to maintain a 7+ day login streak, they get a bonus **4th reward slot** every day! This uses a standard single array, meaning the mod pulls exactly one bonus item from this list.

### 3. Quest Completion (`quest_completion`)

The randomized bonus loot given when a player completes all their daily quests (e.g., 3 out of 3 tasks). It uses a standard single array where one item is randomly drawn.

### 4. Milestones & Bonuses (`milestones`, `bonuses`)

These are **guaranteed** epic rewards given out when players reach specific long-term thresholds:

* **`milestones` (e.g., `point_50`):** Granted when players accumulate a certain amount of Total Quest Points. Resets after the 200 point mark.
* **`bonuses` (e.g., `bonus_7`):** Granted for reaching absolute Total Login Days (e.g., 7, 14, 21 days).

---

## 🔍 Parameter Breakdown

Every object inside the randomized pools uses the following logic:

* **`item`** *(String)*: The ID of the item (e.g., `minecraft:gold_ingot` or `r3ct_daily:random_potion`).
* **`min_amount`** *(Integer)*: Minimum drop quantity.
* **`max_amount`** *(Integer)*: Maximum drop quantity. The game will pick a random number between the min and max.
* **`amount`** *(Integer)*: Used exclusively in `milestones` and `bonuses` since they are guaranteed static drops, not randomized ranges.
* **`chance`** *(Integer)*: The probability of this specific item being chosen. **Important:** The `chance` values within a single pool should ideally sum up to exactly `100` for perfect percentage accuracy!
* **`color`** *(String)*: Colors the tooltip text in the GUI and chat using standard Minecraft color codes (`&a`, `&b`, `&c`, etc.).

---

## 💡 Balancing Tips

* **The Day 7 Tier:** The `"day_7"` array is the ultimate weekly reward. Put your rarest, highest-value items here (like Netherite, Enchanted Golden Apples, or exclusive modded items).
* **Food & Resources:** Use the multiple pools system in the Daily Login rewards to ensure players get a balanced mix of items daily (e.g., Pool 1 = Building blocks, Pool 2 = Food, Pool 3 = Small utility items/potions).
* **Custom `r3ct_daily:` Loot:** Remember that you can use the built-in custom reward tags as the `"item"` string (e.g., `r3ct_daily:random_enchanted_book`, `r3ct_daily:random_dye`, `r3ct_daily:random_disc`) to instantly grant randomized or pre-configured loot without creating massive tables!