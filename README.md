# JellyfinStudio

**English** · [Français](README.fr.md)

Adjust [Anime4K](https://github.com/bloc97/Anime4K) while watching a video in the Jellyfin desktop player. Press **F8** to compare filters without restarting playback. Optionally show what you’re watching on Discord.

## Download

| Platform | Installer | Requirements |
| --- | --- | --- |
| Windows 10/11 x64 | [Windows installer](https://github.com/rbloxicraft/JellyfinStudio-Releases/releases/latest/download/JellyfinStudio-Windows-x64.exe) | [Jellyfin Media Player 1.12.0](https://github.com/jellyfin/jellyfin-desktop/releases/tag/v1.12.0), .NET Framework 4.8 |
| Linux | [Python package](https://github.com/rbloxicraft/JellyfinStudio-Releases/releases/latest/download/JellyfinStudio-Linux.pyz) | Python 3.9+, Tk and a player with mpv Lua support |

[SHA-256 checksums](https://github.com/rbloxicraft/JellyfinStudio-Releases/releases/latest/download/SHA256SUMS.txt) · [Release history](https://github.com/rbloxicraft/JellyfinStudio-Releases/releases) · [Source code](https://github.com/rbloxicraft/JellyfinStudio)

Both downloads include 39 shaders, six presets and a local poster index. The Windows installer is unsigned. The Jellyfin web client is unsupported.

## First playback

1. Open the desktop player once, then quit it.
2. **Windows** — Run the installer and select **Installer**. **Linux** — Install `python3-tk` on Debian/Ubuntu or `python3-tkinter` on Fedora. Run `python3 JellyfinStudio-Linux.pyz` without sudo and select your player profile.
3. On Linux, close any running player and start **Jellyfin + Anime4K** from the applications menu. This uses XWayland on Wayland desktops.
4. Play a video and press **F8**. Start with high-quality B and switch to the fast preset if playback stutters. Press **F8** or **Escape** in the panel to hide it. **JellyfinStudio** opens the settings directly on Linux.

| Windows | Linux |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/rbloxicraft/JellyfinStudio/main/docs/panel.png" width="370" alt="Windows panel"> | <img src="https://raw.githubusercontent.com/rbloxicraft/JellyfinStudio/main/docs/panel-linux.png" width="370" alt="Linux panel on Ubuntu"> |

Settings save automatically. To uninstall, close the player and panel, then run the same installer again.

## Discord and privacy

Sharing starts **off**. Full sharing uses the player session in memory to retrieve metadata. Discord receives display details and public artwork links. Your server address and token stay out of the Discord payload. Select **Masquer le titre et l’affiche** to share progress without the title or artwork.

If two activities appear, disable Jellyfin detection in Discord’s **Registered Games** settings.

## Compatibility and credits

Tested on Windows x64 and Ubuntu 24.04 with Jellyfin Media Player 1.12.0. Linux F8 was verified on X11 and Weston with XWayland. Native Wayland without XWayland, Flatpak and newer Jellyfin Desktop builds are unverified.

- Linux includes python-xlib 0.33 and six 1.17.0 with their licenses.

- Anime4K by bloc97 (MIT). Poster index derived from [Anime Offline Database](https://github.com/manami-project/anime-offline-database) (ODbL 1.0 and DbCL 1.0). Licenses and a readable index are bundled.
- Artwork via AniList, MetaHub, MyAnimeList and TVmaze. Icons from Google Material Design Icons and Dashboard Icons. Application ID from [Jellyfin RPC](https://github.com/JustRadical/jellyfin-rpc).

Independent project unaffiliated with Jellyfin or Discord.
