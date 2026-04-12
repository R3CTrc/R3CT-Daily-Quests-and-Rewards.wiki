# ⚙️ Core Mechanics Configuration

The `r3ctdailyquests.json` file is the master configuration for your server's global rules. Instead of changing individual quests, this file controls the overarching mechanics like reroll costs, experience rewards, streak shields, and server optimization.

**File Location:** `config/r3ct/r3ctdailyquests.json`

---

## 📝 The JSON Structure

The file is divided into three main categories: `"quests"`, `"streaks"`, and `"technical"`.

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
  }
}
```

---

## 🔍 Parameter Breakdown

### ⚔️ Quests Settings
This section controls the economy and experience rewards of the daily tasks.
* **`enableQuestRerolling`** *(Boolean)*: Set to `true` to allow players to reroll unwanted quests, or `false` to disable the feature entirely.
* **`rerollCostEasy` / `Medium` / `Hard`** *(Integer)*: How many Total Points it costs a player to reroll a quest of a specific difficulty.
* **`xpPerQuestEasy` / `Medium` / `Hard`** *(Integer)*: The amount of experience points (XP) granted to the player upon completing a single quest of that difficulty.
* **`xpDailyReward`** *(Integer)*: The bonus experience granted when a player completes all their daily quests.

### 🛡️ Streaks Settings
Controls the "Streak Shield" (Freeze) system, which automatically saves a player's streak if they miss a day.
* **`perfectDaysForShield`** *(Integer)*: How many consecutive "perfect days" (completing all tasks) a player needs to earn 1 Streak Shield.
* **`maxStoredQuestShields`** *(Integer)*: The maximum number of Quest Streak Shields a player can stockpile at one time.
* **`maxStoredRewardShields`** *(Integer)*: The maximum number of Reward Streak Shields a player can stockpile at one time.

### ⚙️ Technical Settings
Advanced options for server optimization and scheduling.
* **`placedBlocksCacheLimit`** *(Integer)*: The maximum number of block coordinates the mod remembers. This prevents players from cheating by placing and breaking the same block repeatedly for mining quests.
* **`leaderboardUpdateIntervalTicks`** *(Integer)*: How often the server updates the leaderboard data in the background. `1200` ticks = 60 seconds. Increase this number if you run a massive server to save performance.
* **`questRefreshHour`** *(Integer)*: The exact hour of the day (in 24h format, based on the server's system time) when all daily quests and login rewards reset. For example, `0` means midnight, and `12` means noon.