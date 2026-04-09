# ⚔️ Quests Setup

The `quests.json` file is the core of the daily tasks system. Here, you can define an infinite pool of quests that the mod will randomly select from each day for your players.

**File Location:** `config/r3ct/quests.json`

---

## 📝 The JSON Structure

The file uses a JSON array `[...]` to store multiple quest objects `{...}`. Here is an example of what a fully configured quest looks like:

```json
[
  {
    "id": "mine_ancient_debris",
    "name": "Nether Miner",
    "description": "Mine some Ancient Debris in the Nether.",
    "type": "mine",
    "target": "minecraft:ancient_debris",
    "amount": 3,
    "points": 10,
    "reward": {
      "item": "minecraft:netherite_scrap",
      "amount": 1
    }
  },
  {
    "id": "kill_zombies",
    "name": "Zombie Hunter",
    "description": "Slay zombies to keep the village safe.",
    "type": "kill",
    "target": "minecraft:zombie",
    "amount": 20,
    "points": 5,
    "reward": {
      "item": "minecraft:emerald",
      "amount": 5
    }
  }
]
```

---

## 🔍 Parameter Breakdown

Every quest requires specific parameters to work correctly. Here is what each key does:

* **`id`** *(String)*: A unique identifier for the quest. It must be lowercase and contain no spaces (e.g., `mine_iron_1`). **Do not duplicate IDs!**
* **`name`** *(String)*: The display name of the quest shown in the GUI. You can use standard formatting if your server supports it.
* **`description`** *(String)*: A short description explaining the task to the player.
* **`type`** *(String)*: The action the player must perform. Common types include:
  * `"mine"` - Breaking blocks.
  * `"kill"` - Slaying entities/mobs.
  * `"craft"` - Crafting items in a crafting table.
* **`target`** *(String)*: The registry name of the block, item, or entity required for the task. Always use the namespace (e.g., `minecraft:diamond_ore` or `somemod:custom_block`).
* **`amount`** *(Integer)*: The exact number of times the player needs to perform the action to complete the quest.
* **`points`** *(Integer)*: How many points the player earns upon completion (used for streak/ranking calculations).
* **`reward`** *(Object)*: The specific item given immediately when this single quest is completed.
  * **`item`**: The item ID (e.g., `minecraft:gold_ingot`).
  * **`amount`**: How many of this item to give.

---

## 💡 Tips for Modpack Creators

* **Modded Items & Blocks:** You can easily use targets from other mods! Just replace `minecraft:` with the mod's namespace (e.g., `create:andesite_alloy` or `ae2:certus_quartz_crystal`).
* **Difficulty Balancing:** Try to mix easy, low-point quests (like mining dirt) with hard, high-reward quests (like killing the Wither) to keep the daily pool interesting.
* **Live Updates:** Remember that you can use `/r3ct reload` in-game to apply changes to `quests.json` without restarting the server!