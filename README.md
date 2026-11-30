<p align="center"><img src="images/manager.png" width="96" alt=""></p>

<h1 align="center">Topp Addons for WoW Forever</h1>

<p align="center">11 handmade addons for <b>WoW Forever</b>, and a small manager that installs them and keeps them up to date.</p>

<p align="center"><a href="https://github.com/Thrakal/wow-topp-addons/releases/download/manager-v1.3.10/Topp-Addon-Manager-1.3.10.zip"><img src="images/download.png" width="398" alt="Download Topp Addon Manager"></a></p>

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

1. **Download** [Topp-Addon-Manager-1.3.10.zip](https://github.com/Thrakal/wow-topp-addons/releases/download/manager-v1.3.10/Topp-Addon-Manager-1.3.10.zip) and unzip it somewhere you keep things, for example *Documents*. Not *Program Files*: the manager updates itself in that folder.
2. **Start** `Topp Addon Manager.exe`. The first time, Windows may say *"Windows protected your PC"*: click **More info** and **Run anyway**. The launcher isn't code-signed; it only runs the PowerShell script next to it, which you can read.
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
| <img src="images/ToppAHPrices.png" width="48" height="48" alt=""><br>**Topp AH Prices**<br><sub>v1.0.67</sub> | Know what everything is worth. Scan the auction house once and see prices right on your item tooltips, plus what each recipe costs to make and whether it sells for a profit. It only reads prices, so it never buys or sells anything for you. |
| <img src="images/ToppBestiary.png" width="48" height="48" alt=""><br>**Topp Bestiary**<br><sub>v1.5.9</sub> | Turn every fight into a collection. Discover creatures zone by zone, master them to unlock their loot and lore, and keep an eye out for rare silver, gold and shiny variants. Every new find is celebrated with a big discovery banner. Based on Field Guide Forever by cjber.<br><sub>Needs QuestieDB 1.1.7, which the manager installs with it (the version it's tested with).</sub> |
| <img src="images/ToppCombatText.png" width="48" height="48" alt=""><br>**Topp Combat Text**<br><sub>v1.1.0</sub> | Watch your hits land. Clean, lightweight damage numbers pop up over your enemies, styled the way you like with your own font, colours and animations. |
| <img src="images/ToppCompass.png" width="48" height="48" alt=""><br>**Topp Compass**<br><sub>v1.6.0</sub> | Never lose your way. A sleek compass across the top of your screen shows where you are heading, your nearest quests, your map pin and your party, with the distance to each. |
| <img src="images/ToppFishing.png" width="48" height="48" alt=""><br>**Topp Fishing**<br><sub>v1.6.3</sub> | Fishing made effortless. One key grabs your best fishing pole and casts, and when you are done your weapons are back in your hands automatically. |
| <img src="images/ToppNameplates.png" width="48" height="48" alt=""><br>**Topp Nameplates**<br><sub>v1.1.0</sub> | Read every fight at a glance. Nameplates show exact health, which enemies you need for your quests, and your combo points right where you are already looking. |
| <img src="images/ToppPlayerMenu.png" width="48" height="48" alt=""><br>**Topp Player Menu**<br><sub>v1.4.0</sub> | Everything you want to do with another player, one right-click away: trade, invite, follow, whisper, emotes and more, straight from the game world. |
| <img src="images/ToppPoison.png" width="48" height="48" alt=""><br>**Topp Poison**<br><sub>v1.1.0</sub> | For Rogues who would rather fight than fiddle. Apply your favourite poisons to both weapons with a single click, and see at a glance when they are about to wear off. |
| <img src="images/ToppProfessions.png" width="48" height="48" alt=""><br>**Topp Professions**<br><sub>v1.1.8</sub> | Level your professions without the guesswork. See when each recipe stops giving skill-ups, your real chance of a skill-up on every craft, and a shopping list of the materials you need. |
| <img src="images/ToppQoLTweaks.png" width="48" height="48" alt=""><br>**Topp QoL Tweaks**<br><sub>v1.0.2</sub> | A collection of small touches that make the game nicer to play, like your reagent bag opening together with your backpack, and a shower of flags when your party wishes you a happy birthday. |
| <img src="images/ToppTalents.png" width="48" height="48" alt=""><br>**Topp Talents**<br><sub>v1.1.3</sub> | Spend your talent points with confidence. Get a recommended order for your class and spec, with clear marks right in the talent tree and a plan to follow as you level. |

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

<sub>Updated 30 November 2026. Manager 1.3.10. This page is generated by the publish script.</sub>
