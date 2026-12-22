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

[Notes de version](https://github.com/rbloxicraft/JellyfinStudio-Releases/releases/latest)

## Première lecture

1. Installez le lecteur de bureau, ouvrez-le une fois, puis quittez-le avant de lancer l’installateur. Le module ne fonctionne pas dans un navigateur.
2. **Windows** — La cible est [Jellyfin Media Player 1.12.0](https://github.com/jellyfin/jellyfin-desktop/releases/tag/v1.12.0) x64, avec .NET Framework 4.8. L’installateur n’est pas signé. Windows peut donc afficher un avertissement.
3. **Linux** — Utilisez Python 3.9 ou plus récent avec Tk. Le paquet s’appelle `python3-tk` sous Ubuntu et Debian, ou `python3-tkinter` sous Fedora. Choisissez le profil du lecteur dans l’installateur. Fermez les anciennes instances de Jellyfin puis ouvrez **Jellyfin + Anime4K** depuis le menu des applications. Sous Wayland, ce lanceur utilise XWayland.
4. Appuyez sur **F8** dans Jellyfin pour ouvrir le panneau. **F8** ou **Échap** dans le panneau le masque. Sous Linux, le raccourci **JellyfinStudio** ouvre directement les réglages.

| Windows | Linux |
| :---: | :---: |
| ![Panneau Windows](docs/panel.png) | ![Panneau Linux](docs/panel-linux.png) |

Le mode B haute qualité est utilisé sur une configuration vierge. Le mode rapide réduit la charge graphique. Les réglages sont enregistrés automatiquement. Les fichiers de configuration et shaders préexistants sont conservés. Pour désinstaller, quittez le lecteur et le panneau, puis relancez le même installateur.

## Discord facultatif

Le partage est **désactivé par défaut**. Activez-le dans le panneau pour afficher le titre, la saison, l’épisode, l’affiche et la progression selon les métadonnées disponibles. L’option **Masquer le titre et l’affiche** conserve la progression. Si Discord affiche aussi « Joue à Jellyfin », désactivez la détection du lecteur dans **Paramètres utilisateur → Jeux enregistrés**.

Quand vous activez le partage complet, le module utilise la session du lecteur en mémoire pour consulter les métadonnées sur votre serveur. Discord reçoit les informations à afficher et des liens publics d’illustration. Le module ne lui transmet ni l’adresse ni le jeton du serveur. Aucun compte n’est fourni avec ces fichiers.

## Compatibilité et crédits

Tests sous Windows x64 et Ubuntu 24.04 avec Jellyfin Media Player 1.12.0. Sur Jellyfin Desktop Flatpak (version Flathub `4793f9c6`), la lecture d’une vidéo de test, le changement de profil en direct et F8 en plein écran ont été vérifiés sous X11.

### Couleurs sous Linux

**Préserver les couleurs** est activé par défaut. Les variantes des filtres Anime4K limitent les corrections à la luminosité pour éviter les dominantes de couleur. Désactivez cette option pour comparer avec les fichiers d’origine.

Si les couleurs fluctuent encore, cliquez sur **Sans CNN**. Ce profil utilise trois filtres Anime4K sans réseau neuronal, dont un agrandissement DoG ×2 lorsque la taille de sortie le permet. Il remplace la chaîne en cours. Cliquez sur **Rétablir B HQ** pour revenir au profil par défaut.

### Jellyfin Desktop Flatpak

Ouvrez une fois le lecteur, quittez-le, puis exécutez l’installateur sur l’hôte. Choisissez le profil Flatpak proposé par défaut et lancez **Jellyfin + Anime4K**. Ce raccourci demande X11 pour cette session uniquement. Avec l’icône d’origine sous Wayland natif, ouvrez aussi **JellyfinStudio** pour charger les filtres. Utilisez le panneau pour choisir un profil, les raccourcis Ctrl + chiffre ne fonctionnent pas avec ce lecteur.

L’installateur ajoute un canal local mpv dans un dossier privé du profil Flatpak. Il s’arrête si un autre canal est déjà configuré. La désinstallation retire le réglage ajouté. Aucun service au démarrage ni dérogation Flatpak permanente n’est ajouté.

F8 et Échap ont aussi été testés sous Weston avec XWayland. Sous niri, le panneau demande le premier plan sans modifier la configuration du bureau. Ce comportement reste à vérifier sous niri.

**Correctif local déjà installé** — Conservez votre installation fonctionnelle ou suivez son guide de retour arrière avant d’installer cette version. Évitez de lancer deux modules de connexion mpv.

### Crédits

- Linux inclut python-xlib 0.33 et six 1.17.0 avec leurs licences.
- [Anime4K](https://github.com/bloc97/Anime4K) de bloc97, licence MIT.
- Index local dérivé d’[Anime Offline Database](https://github.com/manami-project/anime-offline-database), ODbL 1.0 et DbCL 1.0. Les licences et l’index lisible sont fournis avec le module.
- Illustrations distantes selon disponibilité via AniList, MetaHub, MyAnimeList et TVmaze. Badges Google Material Design Icons et logo Dashboard Icons. Identifiant d’application de [Jellyfin RPC](https://github.com/JustRadical/jellyfin-rpc).

Ce projet n’est affilié ni à Jellyfin ni à Discord.