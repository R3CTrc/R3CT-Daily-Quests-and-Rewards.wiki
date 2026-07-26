# 🖥️ Client Settings & Config Overview

**R3CT Daily Quests & Rewards** is designed to be as flexible as possible. The configuration is split into two parts: **Client-side** visual settings and **Server-side** core mechanics.

---

## 🖥️ Client-Side Settings (In-Game)

Client settings only affect the player's personal visual experience and do not change any gameplay mechanics or server rules. They are stored locally in `config/r3ct_daily/r3ct_daily_client.json`.

Players can access these settings directly in the game:
* **Fabric:** Accessible via the **Mod Menu** mod.
* **NeoForge:** Accessible via the built-in **Mods** tab in the main menu.

### Available Options:
* **HUD Toggle:** Turn the on-screen Quest HUD on or off (Can also be toggled using the `.` key by default).
* **HUD Alignment:** Set to 'left' or 'right' to align the HUD perfectly on your screen.
* **HUD Position:** Adjust the exact X and Y coordinates (offsets) to move the HUD.
* **HUD Scale:** Increase or decrease the overall size of the on-screen tracker.
* **Menu Scaling:** Independently adjust the visual scale of the **Quest Screen**, **Reward Screen**, and **Leaderboard Screen** to perfectly fit your monitor's resolution.

---

## 🛠️ Server-Side Configuration (JSON Files)

If you are running a server or building a modpack, this is where the magic happens! All core mechanics are fully data-driven. You can even click the buttons in the in-game Server Config menu to open these files instantly.

After running the game or server with the mod for the first time, navigate to the following directory:
👉 `config/r3ct_daily/`

Inside, you will find 3 main configuration files. Here is a quick overview of what each file does:

### 1. `r3ct_daily_server.json` (Core Mechanics)
This file controls the global technical rules of the mod.
* **Quests & XP:** Configure quest rerolling costs and experience point multipliers.
* **Streak Shields:** Configure how many perfect days are needed to earn a Quest Shield, and set the maximum storage limit for shields.
* **Technical & Performance:** Adjust cache limits, leaderboard update intervals, quest refresh hour, and network sync intervals to optimize server performance.
* *Detailed setup guide:* ➡️ **[Server Mechanics](Server-Mechanics)**

### 2. `r3ct_daily_quests.json` (The Quest Pool)
The heart of the mod! Here you can add, edit, or remove all the daily tasks players can receive based on their unlocked dimensions (`overworld_quests`, `nether_quests`, `end_quests`).
* *Detailed setup guide:* ➡️ **[Customizing Quests](Customizing-Quests)**

### 3. `r3ct_daily_rewards.json` (Loot & Rewards)
The ultimate loot configuration file! All rewards have been merged into this single file for easier management.
* **Daily Rewards:** Customize the tiered login loot pools (Days 1-4, Days 5-6, and the big Day 7 milestone).
* **Streak Bonuses:** Extra rewards for players maintaining a 7+ day login streak.
* **Quest Completion:** The randomized bonus loot given for completing all 3 daily quests.
* **Milestones & Bonuses:** Guaranteed epic rewards for reaching specific Total Points or Total Login Days thresholds.
* *Detailed setup guide:* ➡️ **[Loot & Rewards System](Loot-and-Rewards)**

---

## 🔄 Applying Changes

You don't need to restart your entire server or game just to change a quest reward or reroll cost! 
After editing and saving your `.json` files, simply use the built-in admin command in-game or in the server console to apply your changes instantly:

    /daily admin reload

*(Make sure you are a Server Operator to use this command).*