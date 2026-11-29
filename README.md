<p align="center"><img src="images/manager.png" width="96" alt=""></p>

<h1 align="center">Topp Addons for WoW Forever</h1>

<p align="center">11 handmade addons for <b>WoW Forever</b>, and a small manager that installs them and keeps them up to date.</p>

<p align="center"><a href="https://github.com/Thrakal/wow-topp-addons/releases/download/manager-v1.3.6/Topp-Addon-Manager.zip"><img src="images/download.png" width="398" alt="Download Topp Addon Manager"></a></p>

<p align="center">
  <a href="https://github.com/Thrakal/wow-topp-addons/releases">What's new</a>
  &nbsp;&middot;&nbsp;
  <a href="#the-addons">The addons</a>
</p>

<p align="center">
  <img alt="Latest release" src="https://img.shields.io/github/v/release/Thrakal/wow-topp-addons?label=latest&style=flat-square">
  <img alt="Downloads" src="https://img.shields.io/github/downloads/Thrakal/wow-topp-addons/total?style=flat-square">
  <img alt="Windows" src="https://img.shields.io/badge/manager-Windows-148EFF?style=flat-square">
</p>

<p align="center"><img src="images/screenshot.png" width="860" alt="Topp Addon Manager"></p>

## Get started

1. **Download** [Topp-Addon-Manager.zip](https://github.com/Thrakal/wow-topp-addons/releases/download/manager-v1.3.6/Topp-Addon-Manager.zip) and unzip it somewhere you keep things, for example *Documents*. Not *Program Files*: the manager updates itself in that folder.
2. **Start** `Topp Addon Manager.exe`. The first time, Windows may say *"Windows protected your PC"*: click **More info** and **Run anyway**. The launcher isn't code-signed; it only starts the PowerShell script next to it, which you can read.
3. **Install.** The manager finds your WoW Forever folder by itself. Pick an addon and press **Install**. Under the gear icon you can point it to the right folder if it guessed wrong.
4. **Play.** Close the game while you install or update, or type `/reload` in game afterwards.

## Staying up to date

Every time the manager starts, and when you press **Refresh**, it checks the latest release here:

- **Addon updates** show in the **Updates** tab with the new version, and **Update all** installs them in one go.
- **New addons** appear as *Not installed*, with a description of what they do.
- **A new manager** asks whether to update itself, and restarts as the new version.

You never need to come back to this page: just keep the manager.

## The addons

| Addon | What it does |
|:-:|---|
| <img src="images/ToppAHPrices.png" width="48" height="48" alt=""><br>**Topp AH Prices**<br><sub>v1.0.53</sub> | Scans the auction house for prices and shows them on your items and in the profession window: what a recipe costs to make and whether it sells at a profit. It never buys or sells anything. |
| <img src="images/ToppBestiary.png" width="48" height="48" alt=""><br>**Topp Bestiary**<br><sub>v1.5.7</sub> | Topp's creature catalogue for Azeroth: hunt every beast zone by zone, master it at 20 kills and find the rare silver, gold and shiny (1 in 300) coats. Based on Field Guide Forever by cjber (GPL-3.0).<br><sub>Needs QuestieDB 1.1.7, which the manager installs with it (the version it's tested with).</sub> |
| <img src="images/ToppCombatText.png" width="48" height="48" alt=""><br>**Topp Combat Text**<br><sub>v1.1.0</sub> | Lightweight damage numbers on enemy nameplates with your own font, colours and animations (WoW Forever). |
| <img src="images/ToppCompass.png" width="48" height="48" alt=""><br>**Topp Compass**<br><sub>v1.6.0</sub> | A compass strip at the top of the screen: the way you face, the cardinal points, your nearest quests, the active quest and the map pin you track, with their distance, and your party members. |
| <img src="images/ToppFishing.png" width="48" height="48" alt=""><br>**Topp Fishing**<br><sub>v1.6.2</sub> | One press equips your best fishing pole and casts; your weapons are re-equipped automatically when you stop fishing. |
| <img src="images/ToppNameplates.png" width="48" height="48" alt=""><br>**Topp Nameplates**<br><sub>v1.1.0</sub> | Health numbers/percent, quest icons and Rogue combo points on nameplates, plus custom NPC Names presets (WoW Forever). |
| <img src="images/ToppPlayerMenu.png" width="48" height="48" alt=""><br>**Topp Player Menu**<br><sub>v1.4.0</sub> | Right-click another player in the world to get a menu with Trade, Invite, Follow, Whisper, Emotes and more (WoW Forever). |
| <img src="images/ToppPoison.png" width="48" height="48" alt=""><br>**Topp Poison**<br><sub>v1.1.0</sub> | Two small buttons that put your chosen poison on your main hand and off hand with one click, with a timer that shows when each runs out. |
| <img src="images/ToppProfessions.png" width="48" height="48" alt=""><br>**Topp Professions**<br><sub>v1.1.4</sub> | Shows where each recipe turns orange, yellow, green and grey on a bar under the recipe, the exact skill-up chance next to every recipe in the list, and a shopping list with the materials for the recipes you add. |
| <img src="images/ToppQoLTweaks.png" width="48" height="48" alt=""><br>**Topp QoL Tweaks**<br><sub>v1.0.2</sub> | Small quality-of-life tweaks for WoW Forever, collected in one addon. Reagent bag opens/closes with the backpack; Danish flags rain down when someone in your party writes "tillykke" and your name. Settings: /qol. Test the flags: /qol tillykke. |
| <img src="images/ToppTalents.png" width="48" height="48" alt=""><br>**Topp Talents**<br><sub>v1.1.0</sub> | Suggests the order to spend talent points in for your class and spec, with marks and a plan panel in the talent tree. /talentplan |

## Questions

<details><summary><b>Where are the addons installed?</b></summary><br>

In the game's own AddOns folder, usually `World of Warcraft\_forever_\Interface\AddOns`. The path is shown at the top of the manager.
</details>

<details><summary><b>How do I remove an addon?</b></summary><br>

Select it and press **Remove**. The folder goes to the Recycle Bin, and your saved settings in the game are kept, so reinstalling brings everything back.
</details>

<details><summary><b>Is it safe?</b></summary><br>

The addons are plain Lua files for the game, and the manager is one readable PowerShell script with a tiny launcher. Every download is checked against the SHA-256 checksum in the release's `manifest.json` before it is installed.
</details>

<details><summary><b>Can I install an addon without the manager?</b></summary><br>

Yes. Every addon version has its own release under [Releases](https://github.com/Thrakal/wow-topp-addons/releases) with a .zip. Unzip it into your AddOns folder. You won't get updates automatically that way.
</details>

## Credits

- **Topp Bestiary**: Field Guide Forever by cjber. License: GPL-3.0-or-later.
- **Topp Talents**: Talent plans from Polestar (https://github.com/fitzforge/polestar, GPL-3.0-only), picks from foreverdb.net.
- **QuestieDB** (https://github.com/Questie/QuestieDB): The quest and creature database by the Questie team, which Topp Bestiary reads its creatures from. The manager downloads it from its own releases. License: GPL-3.0.

<sub>Updated 29 November 2026. Manager 1.3.6. This page is generated by the publish script.</sub>
