# 🛡️ Commands & Permissions

This page lists all the commands available in **R3CT Daily Quests & Rewards**. The commands are split into two categories: standard player commands (mostly handled automatically by the GUI) and powerful Admin commands for server operators to manage player data.

---

## 🎮 Player Commands

Players do not need any special permissions to use these commands. In most cases, players will never type these manually, as they are triggered automatically by pressing the default keybinds (`G` and `H`) or clicking buttons inside the GUI.

* **`/daily quests`** - Opens the Daily Quests & Leaderboard GUI.
* **`/daily rewards`** - Opens the Daily Login Rewards GUI.
* **`/daily claimreward`** - Claims the daily login reward (Triggered by the GUI).
* **`/daily claimquest <index>`** - Claims a specific quest's completion reward (Triggered by the GUI).
* **`/daily claimpoints <amount>`** - Claims a Milestone reward from the progress bar (Triggered by the GUI).
* **`/daily claimbonus <day>`** - Claims a 7/14/21 day bonus reward (Triggered by the GUI).

---

## 🛠️ Admin Commands (`/daily admin`)

All administrative commands require **Server Operator (OP)** status (Permission Level 2+). These commands are incredibly useful for managing players, fixing issues, or testing your custom configurations.

### ⚙️ Server Configuration
* **`/daily admin reload`**
  * **Description:** Instantly reloads all server-side `.json` configuration files without needing to restart the server.

### 📝 Quest Management
* **`/daily admin forcecomplete <target> all`**
  * **Description:** Instantly completes all active daily quests for the specified player.
* **`/daily admin forcecomplete <target> <index 1-5>`**
  * **Description:** Instantly completes a specific quest slot (1 to 5) for the player.
* **`/daily admin new_quests <target>`**
  * **Description:** Wipes the player's current quests and forces the mod to immediately generate a fresh batch of daily tasks.
* **`/daily admin reset_progress <target>`**
  * **Description:** Resets the player's quest progress for the day back to zero (does not generate new quests, just clears the progress of existing ones).

### 🏆 Points & Progression
* **`/daily admin points add <target> <amount>`**
  * **Description:** Adds a specific amount of Quest Points to the player's milestone bar.
* **`/daily admin points set <target> <amount>`**
  * **Description:** Sets the player's Quest Points to a specific exact number.
* **`/daily admin points remove <target> <amount>`**
  * **Description:** Removes a specific amount of Quest Points from the player.

### 🔥 Streaks & Shields (Freezes)
* **`/daily admin streak set quests <target> <amount>`**
  * **Description:** Changes the player's Quest Completion streak.
* **`/daily admin streak set rewards <target> <amount>`**
  * **Description:** Changes the player's Daily Login streak.
* **`/daily admin shields set quests <target> <amount>`**
  * **Description:** Gives or removes Quest Shields (Freezes) for the target player.
* **`/daily admin shields set rewards <target> <amount>`**
  * **Description:** Gives or removes Reward Shields (Freezes) for the target player.

### 🌍 Dimensions
* **`/daily admin dimensions unlock <target> <dimension_name>`**
  * **Description:** Manually unlocks a dimension for a player so they can start receiving quests from that dimension's pool (e.g., `nether`, `end`).
* **`/daily admin dimensions revoke <target> <dimension_name>`**
  * **Description:** Removes a dimension unlock from a player.

### ⚠️ Danger Zone
* **`/daily admin clear_data <target>`**
  * **Description:** Completely wipes **ALL** R3CT Daily data for the specified player. This resets their streaks, points, claimed rewards, and quests back to a brand-new state. **Use with caution!**