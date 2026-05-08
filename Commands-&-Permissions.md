# 🖥️ Commands & Permissions

The mod provides powerful commands for both regular players and server administrators. Most features can be accessed via the beautiful GUI, but admins have access to tools for modifying player data on the fly.

All commands use the base prefix `/daily`.

---

## 👨‍💻 Admin Commands
These commands require the player to be a Server Operator (OP Level 2+) or have the appropriate permission node.

| Command | Description |
| :--- | :--- |
| `/daily admin reload` | Instantly reloads all JSON configuration files (`r3ct_daily_server.json`, etc.) without restarting the server. |
| `/daily admin forcecomplete <target> all` | Forces the completion of all 5 daily quests for the specified player. |
| `/daily admin forcecomplete <target> <index>` | Forces the completion of a specific quest slot (from 1 to 5) for the specified player. |
| `/daily admin reset_progress <target>` | Wipes the current active quest progress and claim status for today without rerolling the quests. |
| `/daily admin new_quests <target>` | Instantly generates 5 brand new quests for the player, clearing today's progress. |
| `/daily admin points [add/set/remove] <target> <amount>` | Directly modify a player's global Milestone Points. |
| `/daily admin streak set [quests/rewards] <target> <amount>` | Instantly set a player's streak multiplier for either quests or logins. |
| `/daily admin shields set [quests/rewards] <target> <amount>` | Set how many Freeze Shields a player has in reserve. |
| `/daily admin dimensions [unlock/revoke] <target> <dim>` | Manually unlock or lock dimension-specific quests for a player (e.g., `minecraft:the_nether`). |
| `/daily admin clear_data <target>` | **WARNING:** Completely wipes all mod data for the specified player, treating them like a brand new join. |

---

## 🎮 Player Commands
These commands are available to everyone by default. They are mainly used internally by the GUI, but can be typed manually.

| Command | Description |
| :--- | :--- |
| `/daily quests` | Opens the Daily Quests & Leaderboard GUI. |
| `/daily rewards` | Opens the Login Rewards GUI. |
| `/daily claimreward` | Claims the daily login reward for the current day. |
| `/daily claimquest <index>` | Claims the reward for a specific completed quest (Index: `0` to `4`). |
| `/daily claimpoints <points>` | Claims a global milestone reward based on total collected points. |
| `/daily claimbonus <day>` | Claims a specific absolute login day bonus (7, 14, 21). |

---

## ⌨️ Client-Side Keybinds

Players can quickly navigate the mod's features using the following default keybinds. These can be changed at any time in the standard Minecraft Controls menu.

* **`G`** - Open Daily Quests & Leaderboards Menu
* **`H`** - Open Daily Rewards Menu
* **`.` (Period)** - Toggle the on-screen Quest HUD.