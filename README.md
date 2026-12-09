# Mods for Star Wars: Episode I – Jedi Power Battles

**English** | [Français](README.fr.md)

This repository contains mods for the game, with one folder per mod.

## Mod catalog

- [Fixes - Gameplay and Audio](Fixes%20-%20Gameplay%20and%20Audio/)
- [Levels - Trade Federation Ship Enhancements](Levels%20-%20Trade%20Federation%20Ship%20Enhancements/)
- [Models - PS1 Power-Up](Models%20-%20PS1%20Power-Up/)
- [UI - Character Select Background](UI%20-%20Character%20Select%20Background/)
- [UI - Classic Intro and Menu Colors](UI%20-%20Classic%20Intro%20and%20Menu%20Colors/)
- [UI - Enhanced Interface](UI%20-%20Enhanced%20Interface/)

Battle Mod Manager uses folder names to identify mods. If you already have one of these mods active under its old name, uninstall the old entry in the manager before installing the renamed one.

## Mods by Chaupatates

[Chaupatates](https://www.nexusmods.com/profile/Chaupatates/mods) created these three mods:

- [Adi Gallia PS1 - Chaupatates](Adi%20Gallia%20PS1%20-%20Chaupatates/)
- [Obi-Wan PS1 - Chaupatates](Obi-Wan%20PS1%20-%20Chaupatates/)
- [French voices - Chaupatates](Voix%20fran%C3%A7aises%20-%20Chaupatates/) — [original release on Nexus Mods](https://www.nexusmods.com/starwarsepisode1jedipowerbattles/mods/5)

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
3. Copy the mod’s `res/` folder into the folder containing `game.exe`. Merge it with the existing `res/` folder and allow the matching files to be replaced. For example, `Models - PS1 Power-Up/res/MODEL/check.bmd` goes in the game as `res/MODEL/check.bmd`.

To uninstall the mod, close the game, restore your backups, and remove only the files that the mod added.

**Exception:** [Fixes - Gameplay and Audio](Fixes%20-%20Gameplay%20and%20Audio/) includes the AMP, FED audio, Adi Gallia Force, and Ruins fixes for GOG Windows 1.0 Patch 1. It uses `powerbattle-patch.json` to patch `game.exe` and `gungan.cad`. Copying the `files/` folder alone does not apply those fixes; use Battle Mod Manager to install this pack.

## Add a mod to the repository

Create a folder at the repository root, name it after the mod, and put the files inside it as they should be imported by the manager. Keep the game’s resource paths intact (for example, `res/model/`).
