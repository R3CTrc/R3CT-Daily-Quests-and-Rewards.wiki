//Configuration Guide
# ⚙️ Configuration Guide

**R3CT Daily Quests & Rewards** is designed to be as flexible as possible. The configuration is split into two parts: **Client-side** visual settings and **Server-side** core mechanics.

---

## 🖥️ Client-Side Settings (In-Game)

Client settings only affect the player's personal visual experience and do not change any gameplay mechanics or server rules. They are stored locally in `config/r3ct_daily/r3ct_daily_client.json`.

Players can access these settings directly in the game:
* **Fabric:** Accessible via the **Mod Menu** mod.
* **NeoForge:** Accessible via the built-in **Mods** tab in the main menu.

### Available Options:
* **HUD Toggle:** Turn the on-screen Quest HUD on or off (Can also be toggled using the `.` key by default).
* **HUD Position:** Adjust the X and Y coordinates to move the HUD anywhere on your screen.
* **HUD Scale:** Increase or decrease the overall size of the on-screen tracker.
* **Menu Scaling:** Independently adjust the visual scale of the **Quest Screen**, **Reward Screen**, and **Leaderboard Screen** to perfectly fit your monitor's resolution.

---

## 🛠️ Server-Side Configuration (JSON Files)

If you are running a server or building a modpack, this is where the magic happens! All core mechanics are fully data-driven. You can even click the buttons in the in-game Server Config menu to open these files instantly.

After running the game or server with the mod for the first time, navigate to the following directory:
👉 `config/r3ct_daily/`

Inside, you will find 4 main configuration files. Here is a quick overview of what each file does:

### 1. `r3ct_daily_server.json` (Core Mechanics)
This file controls the global technical rules of the mod.
* **Milestone Rewards:** Configure the epic rewards for reaching 50/100/150/200 points, or 7/14/21 daily login cycles.
* **Quest Rerolling:** Set the point costs for rerolling tasks.
* **Streak Shields:** Configure how many perfect days are needed to earn a shield.
* *Detailed setup guide:* ➡️ **[Core Mechanics](Core-Mechanics)**

### 2. `r3ct_daily_quests.json` (The Quest Pool)
The heart of the mod! Here you can add, edit, or remove all the daily tasks players can receive based on dimensions (Overworld, Nether, End).
* *Detailed setup guide:* ➡️ **[Quests Setup](Quests-Setup)**

### 3. `r3ct_daily_quests_rewards.json` (Task Completion Loot)
Controls the randomized bonus rewards given to players when they successfully complete their daily quests. Adjust the item types, quantities, weights, and tooltip colors.
* *Detailed setup guide:* ➡️ **[Daily Quest Rewards](Daily-Quest-Rewards)**

### 4. `r3ct_daily_rewards.json` (Login Streak Loot)
Customizes the consecutive login rewards. You can create different loot pools for specific day tiers (e.g., Days 1-4, Days 5-6, and the big Day 7 milestone).
* *Detailed setup guide:* ➡️ **[Daily Rewards](Daily-Rewards)**

---

## 🔄 Applying Changes

You don't need to restart your entire server or game just to change a quest reward! 
After editing and saving your `.json` files, simply use the built-in admin command in-game or in the server console to apply your changes instantly:

    /daily admin reload

*(Make sure you are a Server Operator to use this command).*