# Mods pour Star Wars: Episode I – Jedi Power Battles

[English](README.md) | **Français**

Ce dépôt rassemble les mods du jeu, à raison d’un dossier par mod.

## Catalogue des mods

- [Fixes - Gameplay and Audio](Fixes%20-%20Gameplay%20and%20Audio/) : correctifs de gameplay et de son.
- [Levels - Trade Federation Ship Enhancements](Levels%20-%20Trade%20Federation%20Ship%20Enhancements/) : améliorations du vaisseau de la Fédération du commerce.
- [Models - PS1 Power-Up](Models%20-%20PS1%20Power-Up/) : modèle du bonus PS1.
- [UI - Character Select Background](UI%20-%20Character%20Select%20Background/) : fond de sélection des personnages.
- [UI - Classic Intro and Menu Colors](UI%20-%20Classic%20Intro%20and%20Menu%20Colors/) : couleurs classiques de l’intro et du menu.
- [UI - Enhanced Interface](UI%20-%20Enhanced%20Interface/) : interface améliorée.

Battle Mod Manager identifie les mods par leur nom de dossier. Si l’un de ces mods est déjà actif sous son ancien nom, désinstallez l’ancienne entrée dans le gestionnaire avant d’installer la nouvelle.

## Mods de Chaupatates

[Chaupatates](https://www.nexusmods.com/profile/Chaupatates/mods) est l’auteur de ces trois mods :

- [Adi Gallia PS1 - Chaupatates](Adi%20Gallia%20PS1%20-%20Chaupatates/)
- [Obi-Wan PS1 - Chaupatates](Obi-Wan%20PS1%20-%20Chaupatates/)
- [Voix françaises - Chaupatates](Voix%20fran%C3%A7aises%20-%20Chaupatates/) — [page originale sur Nexus Mods](https://www.nexusmods.com/starwarsepisode1jedipowerbattles/mods/5)

## Installer un mod

### Avec Battle Mod Manager

Utilisez **Battle Mod Manager** pour installer les mods sous Windows. Son
[dépôt GitHub](https://github.com/EnneiteG/Battle-Mod-Manager) contient le code
source et le guide du gestionnaire.

1. Téléchargez `Battle-Mod-Manager.exe` depuis la [dernière version du gestionnaire](https://github.com/EnneiteG/Battle-Mod-Manager/releases/latest).
2. Lancez-le, sélectionnez le dossier d’installation du jeu, puis cliquez sur
   **Ajouter un mod…** et choisissez le dossier du mod voulu.
3. Fermez le jeu, cochez le mod dans la liste et cliquez sur **Installer**.

Pour retrouver tous les mods dans le gestionnaire, vous pouvez aussi suivre
la racine de ce dépôt comme **répertoire de mods**.

### À la main, sans gestionnaire

Pour les mods qui contiennent un dossier `res/` à leur racine :

1. Fermez le jeu et ouvrez son dossier d’installation (celui qui contient `game.exe` et `res/`).
2. Repérez les fichiers du mod dans le `res/` du jeu. Sauvegardez ceux qui vont être remplacés en conservant leurs chemins, et notez ceux que le mod va ajouter.
3. Copiez le dossier `res/` **du mod** à côté de `game.exe`. Acceptez la fusion avec le dossier `res/` existant et le remplacement des fichiers concernés. Par exemple, `Models - PS1 Power-Up/res/MODEL/check.bmd` doit se retrouver dans `res/MODEL/check.bmd` du jeu.

Pour désinstaller le mod, fermez le jeu, restaurez les fichiers sauvegardés et retirez uniquement les fichiers ajoutés par ce mod.

**Cas particulier :** [Fixes - Gameplay and Audio](Fixes%20-%20Gameplay%20and%20Audio/) regroupe les corrections AMP, audio FED, Force d’Adi Gallia et celles de Ruins pour la version GOG Windows 1.0 Patch 1. Il utilise un manifeste `powerbattle-patch.json` pour modifier `game.exe` et `gungan.cad`. Une simple copie du dossier `files/` n’applique pas ces corrections ; utilisez Battle Mod Manager pour installer ce pack.

## Ajouter un mod au dépôt

Créez un dossier à la racine, au nom du mod, et placez-y le pack tel qu’il
doit être importé par le gestionnaire. Conservez les chemins des ressources
du jeu (par exemple `res/model/`).
