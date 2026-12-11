# Mods for Star Wars: Episode I – Jedi Power Battles

**English** | [Français](README.fr.md)

This repository contains mods for the game, with one folder per mod.

## Mod catalog

- [Fixes - Gameplay and Audio](Fixes%20-%20Gameplay%20and%20Audio/)
- [Gameplay - Palette des sabres](Gameplay%20-%20Palette%20des%20sabres/) — Cycle through seven blade colors for the seven playable lightsaber wielders on GOG Windows Patch 1. Press **K** on the character select screen (**X** on an Xbox controller). Install with Battle Mod Manager **0.1.7** or later. Works with the original menu and **PS1 Character Select R11**.
- [Levels - Trade Federation Ship Enhancements](Levels%20-%20Trade%20Federation%20Ship%20Enhancements/)
- [Models - PS1 Power-Up](Models%20-%20PS1%20Power-Up/) — camera-facing PS1 sprites for 15 power-up types on GOG Windows Patch 1. Install with Battle Mod Manager; it can be enabled alongside **Fixes - Gameplay and Audio**.
- [UI - Character Select Background](UI%20-%20Character%20Select%20Background/)
- [UI - Classic Intro and Menu Colors](UI%20-%20Classic%20Intro%20and%20Menu%20Colors/)
- [UI - Enhanced Interface](UI%20-%20Enhanced%20Interface/)
- [UI - PS1 Character Select](UI%20-%20PS1%20Character%20Select/) — Solo/co-op character select for GOG Windows Patch 1. The camera pans from the five Council Jedi to arcs of up to seven characters in the same room, with padlocks marking unavailable places. **R11** shows green and yellow blades on Ki-Adi-Mundi and both ends of Darth Maul’s saber when those colors are selected. To combine with **Fixes - Gameplay and Audio**, import this folder in Battle Mod Manager **0.1.7** or later. Each mod can be toggled separately, including **Models - PS1 Power-Up**.

Battle Mod Manager uses folder names to identify mods. If you already have one of these mods active under its old name, uninstall the old entry in the manager before installing the renamed one.

## Install a mod

### With Battle Mod Manager

[Battle Mod Manager](https://github.com/EnneiteG/Battle-Mod-Manager) is a Windows tool for installing mods. Its GitHub repository includes the source code and user guide.

1. Download `Battle-Mod-Manager.exe` from the [latest release](https://github.com/EnneiteG/Battle-Mod-Manager/releases/latest).
2. Launch the manager and select your game installation folder. Click **Add a mod…** and choose the folder of the mod you want to install.
3. Close the game, check the mod in the list, and click **Install**.

To see all the mods in the manager, you can also have it watch the root of this repository as a mod directory.

### Manually, without a mod manager

Use this method for mods that have a `res/` folder at the top level:

1. Close the game and open its installation folder (the one containing `game.exe` and `res/`).
2. Compare the mod’s `res/` folder with the game’s. Back up any files the mod will replace, keeping their folder structure, and note which files the mod will add.
3. Copy the mod’s `res/` folder into the folder containing `game.exe`. Merge it with the existing `res/` folder and allow the matching files to be replaced.

To uninstall the mod, close the game, restore your backups, and remove only the files that the mod added.

**Exception:** [Fixes - Gameplay and Audio](Fixes%20-%20Gameplay%20and%20Audio/) includes the AMP, FED audio, Adi Gallia Force, and Ruins fixes for GOG Windows 1.0 Patch 1. It uses `powerbattle-patch.json` to patch `game.exe` and `gungan.cad`. Copying the `files/` folder alone does not apply those fixes; use Battle Mod Manager to install this pack.
The pack also replaces `res/level/W3D/ruins.j3d` with the edited Ruins level collisions.

**Models - PS1 Power-Up** also requires the manager: its patch connects the game to the sprite renderer. It replaces the former checkpoint-only pack under the same name. If you manually installed the old `res/MODEL/check.bmd`, restore the original model from your backup first.

## Add a mod to the repository

Create a folder at the repository root, name it after the mod, and put the files inside it as they should be imported by the manager. Keep the game’s resource paths intact (for example, `res/model/`).
