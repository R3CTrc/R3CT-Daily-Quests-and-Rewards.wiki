# ⚙️ Server Mechanics

The `r3ct_daily_server.json` file is the master configuration for your server's global rules. Instead of changing individual quests or rewards, this file controls the overarching mechanics like reroll costs, streak shields, and server optimization.

**File Location:** `config/r3ct_daily/r3ct_daily_server.json`

---

## 📝 The JSON Structure

The file is divided into three main categories: `"quests"`, `"streaks"`, and `"technical"`. 
*(Note: Milestone rewards have been moved to the [Loot and Rewards](Loot-and-Rewards) configuration).*

```json
{
  "_comment_version": "Do not change the version number! It is used for automatic config updates.",
  "version": 2,

  "quests": {
    "enableQuestRerolling": true,
    "rerollCostEasy": 1,
    "rerollCostMedium": 2,
    "rerollCostHard": 4,
    "xpPerQuestEasy": 25,
    "xpPerQuestMedium": 50,
    "xpPerQuestHard": 75,
    "xpDailyReward": 75,
    "questStreakXpMultiplier": 1.5
  },

  "streaks": {
    "perfectDaysForShield": 5,
    "maxStoredQuestShields": 3,
    "maxStoredRewardShields": 3
  },

  "technical": {
    "placedBlocksCacheLimit": 10000,
    "leaderboardUpdateIntervalTicks": 1200,
    "questRefreshHour": 0,
    "actionSyncInterval": 1,
    "distanceSyncInterval": 5,
    "elytraSyncInterval": 50
  }
}
```

---

## 🔍 Parameter Breakdown

### ⚔️ Quests Settings
This section controls the economy and experience rewards of the daily tasks.
* **`enableQuestRerolling`** *(Boolean)*: Allow players to skip/reroll quests using their accumulated Quest Points.
* **`rerollCostEasy / Medium / Hard`** *(Integer)*: Point cost for rerolling quests based on their difficulty tier.
* **`xpPerQuestEasy / Medium / Hard`** *(Integer)*: Experience points (XP) granted to the player per completed quest.
* **`xpDailyReward`** *(Integer)*: Bonus XP granted for completing all daily quests.
* **`questStreakXpMultiplier`** *(Float)*: A multiplier applied to all XP rewards if the player maintains a 7+ day quest completion streak (e.g., `1.5` means +50% XP).

### 🛡️ Streaks Settings
Controls the "Streak Shield" (Freeze) system, which automatically saves a player's streak if they miss a day.
* **`perfectDaysForShield`** *(Integer)*: Number of consecutive "perfect days" (completing all 5 quests) needed to earn 1 Quest Shield.
* **`maxStoredQuestShields`** *(Integer)*: The maximum number of Quest Shields a player can hoard.
* **`maxStoredRewardShields`** *(Integer)*: The maximum number of Reward Shields a player can hoard.

### ⚙️ Technical Settings
Settings designed to optimize server performance and define global timing rules.
* **`placedBlocksCacheLimit`** *(Integer)*: Maximum amount of block coordinates the server remembers to prevent players from exploiting mining quests (placing and immediately breaking the same block).
* **`leaderboardUpdateIntervalTicks`** *(Integer)*: How often the leaderboard refreshes from memory (1200 ticks = 60 seconds).
* **`questRefreshHour`** *(Integer)*: The 24h server time when quests and rewards reset for the new day (e.g., `0` for midnight).
* **`actionSyncInterval`** *(Integer)*: Network optimization: How often standard quest progress is synced to the client. Increase this number to reduce server lag on heavily populated servers.
* **`distanceSyncInterval`** *(Integer)*: Network optimization: Sync interval specifically for walking/running/swimming distance quests.
* **`elytraSyncInterval`** *(Integer)*: Network optimization: Sync interval specifically for high-speed Elytra flying quests.