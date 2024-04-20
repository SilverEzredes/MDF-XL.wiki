# 1. Introduction
## 1.1 - Overview

MDF-XL is a runtime material editor with a preset system that allows for a high level of customization with excellent compatibility.
MDF-XL consists of three main components: **MDF-XL, MDF-XL Editor**, and the **MDF-XL Outfit Manager**.

- **[MDF-XL]** This is the menu under Script Generated UI in the REF UI, where you can change the preset of your armor and change some of the tool settings.

- **[MDF-XL Editor]** This is where you can access the Material and Mesh Editors. The Material Editor allows you to modify the material parameters, such as color, of your currently equipped armor. The Mesh Editor allows you to hide or unhide parts of your armor, and this is where you can save presets.

- **[MDF-XL Outfit Manager]** This is where you can save all your currently applied presets to an outfit preset, allowing you to load multiple presets at once.

## 1.2 - Reporting a bug
If you're experiencing crashes or technical difficulties, please upload a screenshot of the error under 'ScriptRunner' along with your re2_framework_log.txt file from the game's root folder.

If the error is specific to a mesh or material, please enable Debug Mode in the MDF-XL settings before uploading your re2_framework_log.txt. Debug Mode is disabled by default.

## 1.3 - Troubleshooting
I'm getting a ScriptRunner Error Message when I boot up the game. It mentions something about hotkeys.

- You're either missing one of the requirements, which is _ScriptCore, or your version of _ScriptCore is outdated. MDF-XL requires _ScriptCore version 1.1.3 or newer.

MDF-XL used to work, but now I'm getting 2 FPS, and ScriptRunner mentions something about a nil value.

- MDF-XL encountered an issue it couldn't handle. If restarting the game doesn't resolve the problem, navigate to `[YourSteamLibrary/steamapps/common/Dragons Dogma 2/reframework/data/MDF-XL/]` and delete the `__Holders` folder.

If none of the above, then contact me on the Modding Haven discord server, or submit a bug report.

## 1.4 - FAQ

Q: Will this affect random NPCs in the game world?

- A: No, it won't. Everything is only applied to the player.

Q: How can I edit my main pawn's outfit?

- A: You can't at the moment.

Q: Will you add support for X?

- A: I won't promise anything, but I'd like to add support for weapons.

Q: Will this mod affect performance?

- A: The only noticeable performance impact is during loading screens when everything must be applied.

## 1.5 - Credits

praydog for creating REFramework.

alphaZomega for his work on EMV, which heavily inspired this tool, and for his guidance.

koune_samson, baronbeefbowl, b00marrows, Dimpleboob, mellamocarlos, hakz01, darckray, jenya66, lupercal2024, tempjen_90619 and others for testing.

# 2. Usage
## 2.1 - Installation

Install Order:
1. REFramework
1. _ScriptCore
1. MDF-XL
1. Any mod utilizing MDF-XL