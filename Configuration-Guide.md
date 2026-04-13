# ⚙️ Configuration Guide

**R3CT Daily Quests & Rewards** is designed to be as flexible as possible. The configuration is split into two parts: **Client-side** visual settings and **Server-side** core mechanics.

---

## 🖥️ Client-Side Settings (In-Game)

Client settings only affect the player's personal visual experience and do not change any gameplay mechanics or server rules. 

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

If you are running a server or building a modpack, this is where the magic happens! All core mechanics are fully data-driven.

After running the game or server with the mod for the first time, navigate to the following directory:
👉 `config/r3ct/`

Inside, you will find 4 main configuration files. Here is a quick overview of what each file does:

### 1. `r3ctdailyquests.json` (Core Mechanics)
This file controls the global technical rules of the mod.
* **Quest Refresh Time:** Set the specific hour when daily quests reset.
* **Reroll Costs:** Determine what it costs a player to reroll an unwanted quest.
* **Streak Shields:** Configure how many consecutive "perfect days" are needed to earn a Streak Shield.
* **XP Rewards:** Tweak global experience multipliers.
* *Detailed setup guide:* ➡️ **[Core Mechanics](Core-Mechanics)**

### 2. `quests.json` (The Quest Pool)
The heart of the mod! Here you can add, edit, or remove all the daily tasks players can receive (e.g., mining blocks, killing mobs).
* *Detailed setup guide:* ➡️ **[Quests Setup](Quests-Setup)**

### 3. `daily_quest_rewards.json` (Task Completion Loot)
Controls the randomized bonus rewards given to players when they successfully complete their daily quests. Adjust the item types, quantities, and drop chances (weights).
* *Detailed setup guide:* ➡️ **[Daily Quest Rewards](Daily-Quest-Rewards)**

### 4. `daily_rewards.json` (Login Streak Loot)
Customizes the consecutive login rewards. You can create different loot pools for specific day tiers (e.g., Days 1-4, Days 5-6, and the big Day 7 milestone).
* *Detailed setup guide:* ➡️ **[Daily Rewards](Daily-Rewards)**

---

## 🔄 Applying Changes

You don't need to restart your entire server or game just to change a quest reward! 
After editing and saving your `.json` files, simply use the built-in admin command in-game or in the server console to apply your changes instantly:

    /daily reload

*(Make sure you have the appropriate admin permissions/OP to use this command).*

**💡 Pro Tip:** *Be sure your JSON formatting is valid before reloading! A single missing comma or bracket can break the file. You can use a free tool like [JSONLint](https://jsonlint.com/) to verify your code.*