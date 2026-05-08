# ⚙️ Core Mechanics Configuration

The `r3ct_daily_server.json` file is the master configuration for your server's global rules. Instead of changing individual quests, this file controls the overarching mechanics like reroll costs, milestone rewards, streak shields, and server optimization.

**File Location:** `config/r3ct_daily/r3ct_daily_server.json`

---

## 📝 The JSON Structure

The file is divided into four main categories: `"quests"`, `"streaks"`, `"technical"`, and `"milestones"`.

```json
{
  "quests": {
    "enableQuestRerolling": true,
    "rerollCostEasy": 1,
    "rerollCostMedium": 2,
    "rerollCostHard": 4,
    "xpPerQuestEasy": 30,
    "xpPerQuestMedium": 60,
    "xpPerQuestHard": 90,
    "xpDailyReward": 90
  },
  "streaks": {
    "perfectDaysForShield": 3,
    "maxStoredQuestShields": 3,
    "maxStoredRewardShields": 3
  },
  "technical": {
    "placedBlocksCacheLimit": 10000,
    "leaderboardUpdateIntervalTicks": 1200,
    "questRefreshHour": 0
  },
  "milestones": {
    "point_50": { "item": "minecraft:amethyst_shard", "amount": 32, "color": "&d" },
    "point_100": { "item": "minecraft:emerald", "amount": 16, "color": "&a" },
    "point_150": { "item": "minecraft:diamond", "amount": 8, "color": "&b" },
    "point_200": { "item": "minecraft:netherite_scrap", "amount": 4, "color": "&c" },
    "bonus_7": { "item": "minecraft:emerald", "amount": 32, "color": "&a" },
    "bonus_14": { "item": "minecraft:diamond", "amount": 16, "color": "&b" },
    "bonus_21": { "item": "minecraft:netherite_scrap", "amount": 4, "color": "&c" }
  }
}
```

---

## 🔍 Parameter Breakdown

### ⚔️ Quests Settings
This section controls the economy and experience rewards of the daily tasks.
* **`enableQuestRerolling`** *(Boolean)*: Allow players to skip/reroll quests using points.
* **`rerollCostEasy / Medium / Hard`** *(Integer)*: Point cost for rerolling quests based on their difficulty.
* **`xpPerQuestEasy / Medium / Hard`** *(Integer)*: Experience points (XP) granted per completed quest.
* **`xpDailyReward`** *(Integer)*: Bonus XP for completing the daily quest goal (default: 3).

### 🛡️ Streaks Settings
Controls the "Streak Shield" (Freeze) system, which automatically saves a player's streak if they miss a day.
* **`perfectDaysForShield`** *(Integer)*: Consecutive "perfect days" needed to earn 1 Quest Shield.
* **`maxStoredQuestShields`** *(Integer)*: Max Quest Shields a player can hoard.
* **`maxStoredRewardShields`** *(Integer)*: Max Reward Shields a player can hoard.

### ⚙️ Technical Settings
* **`placedBlocksCacheLimit`** *(Integer)*: Maximum coordinates the mod remembers to prevent mining quest exploits (placing/breaking the same block).
* **`leaderboardUpdateIntervalTicks`** *(Integer)*: How often the leaderboard refreshes (1200 ticks = 60 seconds).
* **`questRefreshHour`** *(Integer)*: The 24h server time when quests/rewards reset (e.g., `0` for midnight).

### 🏆 Milestones Settings
The massive rewards given out when players reach specific point thresholds or long-term login streaks.
* **`point_X`**: Rewards for gathering cumulative quest points. Once a player claims the 200 point reward, their cycle resets.
* **`bonus_X`**: Cycle rewards for total absolute login days (7, 14, 21 days).
* **`color`** *(String)*: Uses standard Minecraft color codes (`&a`, `&b`, etc.) to dye the item quantity and name in tooltips and chat broadcasts natively!