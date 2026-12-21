# JellyfinStudio

[English](README.md) · **Français**

Réglez Anime4K pendant la lecture et affichez votre film ou votre série sur Discord. JellyfinStudio est un module indépendant pour le lecteur de bureau Jellyfin avec mpv.

Appuyez sur **F8** pendant la lecture pour comparer les filtres sans relancer la vidéo.

## Télécharger

| Système | Fichier | Lancement |
| --- | --- | --- |
| Windows 10/11 x64 | **[Télécharger pour Windows](https://github.com/rbloxicraft/JellyfinStudio-Releases/releases/latest/download/JellyfinStudio-Windows-x64.exe)** | Double-cliquez sur le fichier puis choisissez **Installer**. |
| Linux | **[Télécharger pour Linux](https://github.com/rbloxicraft/JellyfinStudio-Releases/releases/latest/download/JellyfinStudio-Linux.pyz)** | Dans le dossier du téléchargement, lancez `python3 JellyfinStudio-Linux.pyz` sans sudo. |

Environ 3 Mo par fichier. Les 39 shaders Anime4K, les six profils et le catalogue local des affiches sont inclus. Aucune compilation nécessaire. [Vérifier les empreintes SHA-256](https://github.com/rbloxicraft/JellyfinStudio-Releases/releases/latest/download/SHA256SUMS.txt).

[Code source](https://github.com/rbloxicraft/JellyfinStudio) · [Notes de version](https://github.com/rbloxicraft/JellyfinStudio-Releases/releases/latest)

## Première lecture

1. Installez le lecteur de bureau, ouvrez-le une fois, puis quittez-le avant de lancer l’installateur. Le module ne fonctionne pas dans un navigateur.
2. **Windows** — La cible est [Jellyfin Media Player 1.12.0](https://github.com/jellyfin/jellyfin-desktop/releases/tag/v1.12.0) x64, avec .NET Framework 4.8. L’installateur n’est pas signé. Windows peut donc afficher un avertissement.
3. **Linux** — Utilisez Python 3.9 ou plus récent avec Tk. Le paquet s’appelle `python3-tk` sous Ubuntu et Debian, ou `python3-tkinter` sous Fedora. Choisissez le profil du lecteur dans l’installateur. Fermez les anciennes instances de Jellyfin puis ouvrez **Jellyfin + Anime4K** depuis le menu des applications. Sous Wayland, ce lanceur utilise XWayland.
4. Appuyez sur **F8** dans Jellyfin pour ouvrir le panneau. **F8** ou **Échap** dans le panneau le masque. Sous Linux, le raccourci **JellyfinStudio** ouvre directement les réglages.

| Windows | Linux |
| :---: | :---: |
| ![Panneau Windows](https://raw.githubusercontent.com/rbloxicraft/JellyfinStudio/main/docs/panel.png) | ![Panneau Linux](https://raw.githubusercontent.com/rbloxicraft/JellyfinStudio/main/docs/panel-linux.png) |

Le mode B haute qualité est utilisé sur une configuration vierge. Le mode rapide réduit la charge graphique. Les réglages sont enregistrés automatiquement. Les fichiers de configuration et shaders préexistants sont conservés. Pour désinstaller, quittez le lecteur et le panneau, puis relancez le même installateur.

## Discord facultatif

Le partage est **désactivé par défaut**. Activez-le dans le panneau pour afficher le titre, la saison, l’épisode, l’affiche et la progression selon les métadonnées disponibles. L’option **Masquer le titre et l’affiche** conserve la progression. Si Discord affiche aussi « Joue à Jellyfin », désactivez la détection du lecteur dans **Paramètres utilisateur → Jeux enregistrés**.

Quand vous activez le partage complet, le module utilise la session du lecteur en mémoire pour consulter les métadonnées sur votre serveur. Discord reçoit les informations à afficher et des liens publics d’illustration. Le module ne lui transmet ni l’adresse ni le jeton du serveur. Aucun compte n’est fourni avec ces fichiers.

## Compatibilité et crédits

Tests sur Windows x64 et sur Ubuntu 24.04 avec Jellyfin Media Player 1.12.0 sous X11 et XWayland. F8 nécessite X11 ou XWayland sous Linux. Le fonctionnement dépend de la prise en charge des scripts Lua par le lecteur. Les variantes Flatpak et les versions récentes de Jellyfin Desktop n’ont pas toutes été validées.

- Linux inclut python-xlib 0.33 et six 1.17.0 avec leurs licences.
- [Anime4K](https://github.com/bloc97/Anime4K) de bloc97, licence MIT.
- Index local dérivé d’[Anime Offline Database](https://github.com/manami-project/anime-offline-database), ODbL 1.0 et DbCL 1.0. Les licences et l’index lisible sont fournis avec le module.
- Illustrations distantes selon disponibilité via AniList, MetaHub, MyAnimeList et TVmaze. Badges Google Material Design Icons et logo Dashboard Icons. Identifiant d’application de [Jellyfin RPC](https://github.com/JustRadical/jellyfin-rpc).

Ce projet n’est affilié ni à Jellyfin ni à Discord.