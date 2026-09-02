# CF Vanguard: Stride to Victory — FR Fan Translation

Bienvenue sur le wiki du projet de traduction française (fan-trad) de **Cardfight!! Vanguard: Stride to Victory!!** (3DS, FuRyu).

Ce wiki documente le travail de rétro-ingénierie de la ROM (extraction, formats de fichiers, patch) ainsi que le suivi de l'avancement de la traduction.

## Par où commencer ?

- **Vous voulez juste extraire/reconstruire la ROM ?** → [Guides/ROM_MANAGEMENT](Guides/ROM_MANAGEMENT)
- **Vous voulez comprendre le pipeline complet de RE (extraction, IDA, patch)** → [Guides/WALKTHROUGH](Guides/WALKTHROUGH)
- **Vous traduisez du texte et cherchez les conventions (kana/kanji, balises couleur, symboles)** → [Translation/NOTES](Translation/NOTES)
- **Vous voulez savoir où en est la traduction fichier par fichier** → [Tracking/RTZ_LIST](Tracking/RTZ_LIST)
- **Vous cherchez à comprendre un format de fichier précis (`code.bin`, `.ctpk`, `.rtz`)** → section [Formats](#formats)

## Structure du wiki

| Dossier | Contenu |
|---|---|
| [Guides/](Guides/WALKTHROUGH) | Procédures pas-à-pas : extraction de la ROM, reconstruction, pipeline de RE complet avec IDA |
| [Formats/](Formats/RTZ) | Documentation technique des formats de fichiers du jeu (`code.bin`, `.ctpk`, `.rtz`) |
| [Translation/](Translation/NOTES) | Conventions et astuces pour la traduction du texte japonais (balises, symboles, outils de trad automatique) |
| [Tracking/](Tracking/RTZ_LIST) | Suivi de l'avancement fichier par fichier (`.rtz`) |

## Aperçu du projet

Le jeu est distribué en `.cia` et se compose de deux parties principales :
- **ExeFs** → `code.bin` (code exécutable, peut contenir des chaînes statiques à traduire)
- **RomFs** → assets du jeu, dont :
  - `.ctpk` : textures/assets visuels
  - `.rtz` : scènes (mini-exécutables contenant les dialogues/menus/textes)

Le pipeline général est : **extraire** la ROM → **analyser** le code (IDA) et/ou les `.rtz` → **traduire** les chaînes → **patcher** → **reconstruire** la ROM.

## Prérequis généraux

- Une image `.cia` ou `.3ds` déchiffrée du jeu (non fournie ici)
- [ctrtool](https://github.com/3DSGuy/Project_CTR/releases/tag/ctrtool-v1.2.1)
- [3dstool](https://github.com/dnasdw/3dstool)
- [makerom](https://github.com/3DSGuy/Project_CTR/releases/tag/makerom-v0.18.4)
- IDA Hex-Rays (recommandé) avec le plugin [3ds_ida](https://github.com/kynex7510/3ds_ida) pour l'analyse de `code.bin`

Voir [Guides/ROM_MANAGEMENT](Guides/ROM_MANAGEMENT) pour le détail des commandes.
