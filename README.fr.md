# Mods pour Star Wars: Episode I – Jedi Power Battles

[English](README.md) | **Français**

Ce dépôt rassemble les mods du jeu, à raison d’un dossier par mod.

## Catalogue des mods

- [Fixes - Gameplay and Audio](Fixes%20-%20Gameplay%20and%20Audio/) : correctifs de gameplay et de son.
- [Fixes - RUINS 2025](Fixes%20-%20RUINS%202025/) : correctif de saut autonome pour les collisions de Ruins 2025. À utiliser uniquement sans **PS1 Scenery**, qui intègre déjà ce correctif.
- [Gameplay - Palette des sabres](Gameplay%20-%20Palette%20des%20sabres/) : sept couleurs pour les sept personnages jouables équipés d’un sabre laser sur GOG Windows Patch 1. Dans la sélection de personnage, appuyez sur **K** au clavier ou **X** sur une manette Xbox pour changer de couleur. À installer avec Battle Mod Manager **0.1.7** ou ultérieur. Fonctionne avec le menu d’origine et avec **PS1 Character Select R11**.
- [Levels - Trade Federation Ship Enhancements](Levels%20-%20Trade%20Federation%20Ship%20Enhancements/) : améliorations du vaisseau de la Fédération du commerce.
- [Levels - PS1 Scenery](Levels%20-%20PS1%20Scenery/) : décors et textures PS1 de 14 mondes, avec 11 fichiers de collision partiellement portés. Sur les 14 mondes, 381 979 des 394 070 triangles de collision initiaux PS1 concordent, 12 091 manquent et 32 816 sont supplémentaires. Ces collisions restent à valider en jeu. Incompatible avec **Trade Federation Ship Enhancements** (`fed.fbx`).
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

**Cas particulier :** [Fixes - Gameplay and Audio](Fixes%20-%20Gameplay%20and%20Audio/) conserve les corrections AMP, audio FED, Force d’Adi Gallia et le son de Ruins pour GOG Windows 1.0 Patch 1. Utilisez Battle Mod Manager : `powerbattle-patch.json` modifie `game.exe` et `gungan.cad`. Le pack actualisé est compatible avec chacune des deux options de collision.

**Levels - PS1 Scenery (v8r4b)** nécessite Battle Mod Manager pour GOG Windows 1.0 Patch 1. Le pack ajoute les consoles destructibles du vaisseau de la Fédération du commerce. Leur destruction a été vérifiée avec **PS1 Character Select R11** en passant du solo à la coopération puis au solo sans redémarrer le jeu.

**Migration depuis la version qui incluait le correctif de Ruins :**

- Sans Scenery, activez **Fixes - RUINS 2025** avant d’actualiser **Fixes - Gameplay and Audio** pour conserver le comportement précédent.
- Avec Scenery, actualisez **Fixes - Gameplay and Audio**, puis **Levels - PS1 Scenery**. Laissez **Fixes - RUINS 2025** désactivé : le seul conflit entre les deux options de collision est `res/level/W3D/ruins.j3d`.

**Models - PS1 Power-Up** nécessite aussi le gestionnaire : son patch relie le jeu au module de rendu des sprites. Il remplace sous le même nom l’ancien pack qui ne changeait que le checkpoint. Si vous aviez copié `res/MODEL/check.bmd` à la main, restaurez d’abord le modèle original depuis votre sauvegarde.

## Ajouter un mod au dépôt

Créez un dossier à la racine, au nom du mod, et placez-y le pack tel qu’il
doit être importé par le gestionnaire. Conservez les chemins des ressources
du jeu (par exemple `res/model/`).
