# Mods pour Star Wars: Episode I – Jedi Power Battles

[English](README.md) | **Français**

Ce dépôt rassemble les mods du jeu, à raison d’un dossier par mod.

## Catalogue des mods

- [Fixes - Gameplay and Audio](Fixes%20-%20Gameplay%20and%20Audio/) : correctifs de gameplay et de son.
- [Gameplay - Palette des sabres](Gameplay%20-%20Palette%20des%20sabres/) : sept couleurs pour les sept personnages jouables équipés d’un sabre laser sur GOG Windows Patch 1. Dans la sélection de personnage, appuyez sur **K** au clavier ou **X** sur une manette Xbox pour changer de couleur. À installer avec Battle Mod Manager **0.1.7** ou ultérieur. Fonctionne avec le menu d’origine et avec **PS1 Character Select R11**.
- [Levels - Trade Federation Ship Enhancements](Levels%20-%20Trade%20Federation%20Ship%20Enhancements/) : améliorations du vaisseau de la Fédération du commerce.
- [Models - PS1 Power-Up](Models%20-%20PS1%20Power-Up/) : sprites PS1 face caméra pour 15 types de bonus sur GOG Windows Patch 1. À installer avec Battle Mod Manager ; il peut être activé en même temps que **Fixes - Gameplay and Audio**.
- [UI - Character Select Background](UI%20-%20Character%20Select%20Background/) : fond de sélection des personnages.
- [UI - Classic Intro and Menu Colors](UI%20-%20Classic%20Intro%20and%20Menu%20Colors/) : couleurs classiques de l’intro et du menu.
- [UI - Enhanced Interface](UI%20-%20Enhanced%20Interface/) : interface améliorée.
- [UI - PS1 Character Select](UI%20-%20PS1%20Character%20Select/) : sélection solo/duo dans une salle du Conseil panoramique. Les cinq Jedi occupent le premier arc ; les suivants accueillent jusqu’à sept personnages, avec un cadenas aux places verrouillées. La **R11** affiche le vert et le jaune sur la lame de Ki-Adi-Mundi et les deux lames de Dark Maul lorsque ces couleurs sont choisies. Pour GOG Windows Patch 1. Pour le combiner avec **Fixes - Gameplay and Audio**, utiliser Battle Mod Manager **0.1.7** ou ultérieur et importer cette version du dossier. Les deux mods restent activables séparément ; **Models - PS1 Power-Up** peut aussi être coché.

Battle Mod Manager identifie les mods par leur nom de dossier. Si l’un de ces mods est déjà actif sous son ancien nom, désinstallez l’ancienne entrée dans le gestionnaire avant d’installer la nouvelle.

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
3. Copiez le dossier `res/` **du mod** à côté de `game.exe`. Acceptez la fusion avec le dossier `res/` existant et le remplacement des fichiers concernés.

Pour désinstaller le mod, fermez le jeu, restaurez les fichiers sauvegardés et retirez uniquement les fichiers ajoutés par ce mod.

**Cas particulier :** [Fixes - Gameplay and Audio](Fixes%20-%20Gameplay%20and%20Audio/) regroupe les corrections AMP, audio FED, Force d’Adi Gallia et celles de Ruins pour la version GOG Windows 1.0 Patch 1. Il utilise un manifeste `powerbattle-patch.json` pour modifier `game.exe` et `gungan.cad`. Une simple copie du dossier `files/` n’applique pas ces corrections ; utilisez Battle Mod Manager pour installer ce pack.
Le pack remplace aussi `res/level/W3D/ruins.j3d` par la version modifiée des collisions du niveau Ruins.

**Models - PS1 Power-Up** nécessite aussi le gestionnaire : son patch relie le jeu au module de rendu des sprites. Il remplace sous le même nom l’ancien pack qui ne changeait que le checkpoint. Si vous aviez copié `res/MODEL/check.bmd` à la main, restaurez d’abord le modèle original depuis votre sauvegarde.

## Ajouter un mod au dépôt

Créez un dossier à la racine, au nom du mod, et placez-y le pack tel qu’il
doit être importé par le gestionnaire. Conservez les chemins des ressources
du jeu (par exemple `res/model/`).
