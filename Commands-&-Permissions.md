# 🖥️ Commands & Permissions

The mod provides several commands for both regular players and server administrators. Most graphical features can be accessed via Keybinds (Default: `G` for Quests, `H` for Rewards), but you can also trigger them through chat commands.

All commands use the base prefix `/rdq` (short for R3CT Daily Quests).

---

## 👨‍💻 Admin Commands
These commands require the player to be a Server Operator (OP Level 2+) or have the appropriate permission node.

| Command | Permission/Access | Description |
| :--- | :--- | :--- |
| `/rdq reload` | OP required | Instantly reloads all JSON configuration files (`quests.json`, `r3ctdailyquests.json`, etc.) without restarting the server. |
| `/rdq forcecomplete <target> all` | OP required | Forces the completion of all 5 daily quests for the specified player. Useful for debugging or compensating a player. |
| `/rdq forcecomplete <target> <index>` | OP required | Forces the completion of a specific quest slot (from 1 to 5) for the specified player. Example: `/rdq forcecomplete Notch 3`. |

---

## 🎮 Player Commands
These commands are available to everyone by default. They are mainly used internally by the GUI to claim rewards, but can be typed manually by players.

| Command | Access | Description |
| :--- | :--- | :--- |
| `/rdq quests` | Everyone | Opens the Daily Quests GUI menu (same as pressing `G`). |
| `/rdq rewards` | Everyone | Opens the Daily Login Rewards GUI menu (same as pressing `H`). |
| `/rdq claimreward` | Everyone | Claims the daily login reward for the current day. |
| `/rdq claimquest <index>` | Everyone | Claims the reward for a specific completed quest (Index: `0` to `4`). |
| `/rdq claimpoints <points>` | Everyone | Claims a global milestone reward based on total collected points. |
| `/rdq claimbonus <day>` | Everyone | Claims a specific bonus streak reward (e.g., day 7, 14, 21). |

---

## ⌨️ Client-Side Keybinds

Players can quickly navigate the mod's features using the following default keybinds. These can be changed at any time in the standard Minecraft Controls menu.

* **`G`** - Open Daily Quests Menu
* **`H`** - Open Login Rewards Menu
* **`.` (Period)** - Toggle the on-screen Quest HUD (HUD minimizes to just show status icons).