# 🎁 Daily Quest Rewards Setup

When a player completes all their daily quests (usually 3 per day), they receive a special bonus reward. The `r3ct_daily_quests_rewards.json` file controls the loot pool for this exact bonus.

**File Location:** `config/r3ct_daily/r3ct_daily_quests_rewards.json`

---

## 📝 The JSON Structure

The file uses a `"rewards"` JSON array containing multiple reward objects. Each time a player finishes their daily tasks, the mod randomly selects **one** item from this list based on its weight.

```json
{
  "rewards": [
    { "item": "minecraft:iron_ingot", "min_amount": 8, "max_amount": 16, "weight": 100, "color": "&f" },
    { "item": "minecraft:emerald", "min_amount": 4, "max_amount": 8, "weight": 100, "color": "&a" },
    { "item": "minecraft:diamond", "min_amount": 1, "max_amount": 4, "weight": 50, "color": "&b" }
  ]
}
```

---

## 🔍 Parameter Breakdown

* **`item`** *(String)*: The registry name of the item to reward. You can use standard items (e.g., `minecraft:coal`), modded items, or the built-in `r3ct:` custom reward tags.
* **`min_amount`** *(Integer)*: The minimum number of this item.
* **`max_amount`** *(Integer)*: The maximum number of this item. The mod will pick a random number between the min and max.
* **`weight`** *(Integer)*: Determines the drop chance. Higher weight = higher chance.
* **`color`** *(String)*: Uses Minecraft color codes (e.g., `&a`, `&6`) to color the tooltip text dynamically!

---

## ⚠️ Note on `r3ct:` Namespaces

Just like in the quests file, you may use built-in custom tags (like `"r3ct:random_potion"` or `"r3ct:random_enchanted_book"`) as the `item`. 
**Important:** Only use `r3ct:` tags that are already provided in the default configurations. Stick to standard `minecraft:` IDs when creating completely new items.