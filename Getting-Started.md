# 📥 Getting Started

Welcome to the **R3CT Daily Quests & Rewards** setup guide! This page will walk you through downloading the mod, installing the required dependencies, and getting it running on your client or server.

## 🔌 Requirements & Dependencies

Before installing, ensure your game or server is running **Minecraft 1.21.11**. You will also need to install a few library mods depending on your chosen mod loader:

### 🟠 For Fabric:
* **[Fabric API](https://modrinth.com/mod/fabric-api)** (Required)
* **[Cloth Config API](https://modrinth.com/mod/cloth-config)** (Required)
* **[Mod Menu](https://modrinth.com/mod/modmenu)** (Recommended - allows players to access the in-game settings screen)

### 🔵 For NeoForge:
* **[Cloth Config API](https://modrinth.com/mod/cloth-config)** (Required)

---

## 💾 Installation Guide

Installing the mod is exactly the same for both Singleplayer (Client) and Multiplayer (Server).

1. **Download the Mod:** Grab the latest `.jar` file for your mod loader from **[Modrinth](https://modrinth.com/mod/r3ct-daily-quests-rewards)**, **[CurseForge](https://legacy.curseforge.com/minecraft/mc-mods/r3ct-daily-quests-rewards)**, or the GitHub **[Releases](../../releases)** tab.
2. **Download Dependencies:** Download the required libraries listed above for your specific loader.
3. **Locate your `mods` folder:**
   * *Windows:* Press `Win + R`, type `%appdata%\.minecraft\mods` and hit Enter.
   * *Mac:* `~/Library/Application Support/minecraft/mods`
   * *Linux:* `~/.minecraft/mods`
   * *Servers:* Open your server's root directory and find the `mods` folder.
4. **Install:** Drag and drop all the downloaded `.jar` files into the `mods` folder.
5. **Launch the game/server!** 🚀

---

## 🚀 First Launch & What's Next?

When you launch the game or start your server for the first time with the mod installed, it will automatically generate the default configuration files. 

You can find them in your directory under: `config/r3ct/`

**🎮 If you are a Player:**
You are good to go! Jump into the game and:
* Press **`G`** to open your Daily Quests menu.
* Press **`H`** to open your Login Rewards menu.
* Press **`.`** (period) to toggle the on-screen Quest HUD.

**🛠️ If you are a Server Admin or Modpack Creator:**
The default settings are great, but the true power of this mod is customization! Head over to the next pages to learn how to rewrite the rules to fit your project:
* ➡️ **[Configuration Guide](Configuration-Guide)**
* ➡️ **[Core Mechanics](Core-Mechanics)**
* ➡️ **[Quests Setup](Quests-Setup)**
* ➡️ **[Daily Quest Rewards](Daily-Quest-Rewards)**
* ➡️ **[Daily Rewards](Daily-Rewards)**