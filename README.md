# JellyfinStudio

**English** · [Français](README.fr.md)

Adjust [Anime4K](https://github.com/bloc97/Anime4K) while watching a video in the Jellyfin desktop player. Press **F8** to compare filters without restarting playback. Optionally show what you’re watching on Discord.

## Download

| Platform | Installer | Requirements |
| --- | --- | --- |
| Windows 10/11 x64 | [Windows installer](https://github.com/rbloxicraft/JellyfinStudio-Releases/releases/latest/download/JellyfinStudio-Windows-x64.exe) | [Jellyfin Media Player 1.12.0](https://github.com/jellyfin/jellyfin-desktop/releases/tag/v1.12.0), .NET Framework 4.8 |
| Linux | [Python package](https://github.com/rbloxicraft/JellyfinStudio-Releases/releases/latest/download/JellyfinStudio-Linux.pyz) | Python 3.9+, Tk and a player with mpv Lua support |

[SHA-256 checksums](https://github.com/rbloxicraft/JellyfinStudio-Releases/releases/latest/download/SHA256SUMS.txt) · [Release history](https://github.com/rbloxicraft/JellyfinStudio-Releases/releases)

Both downloads include 39 shaders, six presets and a local poster index. The Windows installer is unsigned. The Jellyfin web client is unsupported.

## First playback

1. Open the desktop player once, then quit it.
2. **Windows** — Run the installer and select **Installer**. **Linux** — Install `python3-tk` on Debian/Ubuntu or `python3-tkinter` on Fedora. Run `python3 JellyfinStudio-Linux.pyz` without sudo and select your player profile.
3. For Flatpak, run the installer on the host. On Linux, close any running player and start **Jellyfin + Anime4K** from the applications menu. This uses XWayland on Wayland desktops.
4. Play a video and press **F8**. Start with high-quality B and switch to the fast preset if playback stutters. Press **F8** or **Escape** in the panel to hide it. **JellyfinStudio** opens the settings directly on Linux.

| Windows | Linux |
| :---: | :---: |
| <img src="docs/panel.png" width="370" alt="Windows panel"> | <img src="docs/panel-linux.png" width="370" alt="Linux panel on Ubuntu"> |

Settings save automatically. To uninstall, close the player and panel, then run the same installer again.

## Discord and privacy

Sharing starts **off**. Full sharing uses the player session in memory to retrieve metadata. Discord receives display details and public artwork links. Your server address and token stay out of the Discord payload. Select **Masquer le titre et l’affiche** to share progress without the title or artwork.

If two activities appear, disable Jellyfin detection in Discord’s **Registered Games** settings.

## Compatibility and credits

Tested on Windows x64 and Ubuntu 24.04 with Jellyfin Media Player 1.12.0. Linux F8 was verified on X11 and Weston with XWayland. Jellyfin Desktop Flatpak (`org.jellyfin.JellyfinDesktop`, Flathub build `4793f9c6`) was tested with X11, a synthetic video, live preset changes and fullscreen F8.

### Color stability on Linux

**Préserver les couleurs** is enabled by default. The bundled Anime4K variants limit corrections to brightness to avoid color casts. Turn this option off to compare with the original files.

If colors still fluctuate, click **Sans CNN**. This preset replaces the current chain with three non-neural Anime4K filters, including DoG 2× upscaling when the output size allows it. **Rétablir B HQ** returns to the default preset.

### Jellyfin Desktop Flatpak

Run the installer on the host after opening Jellyfin once and closing it. Select the default Flatpak profile and launch **Jellyfin + Anime4K**. The launcher requests X11 for that session only. For native Wayland playback, start **JellyfinStudio** separately to load the filters. Use the panel instead of Ctrl+number shortcuts.

The installer adds a local mpv socket in a private directory for this profile. It preserves any existing IPC configuration by stopping the installation on conflict. Uninstalling removes the added setting. No login service or permanent Flatpak override is installed.

- Linux includes python-xlib 0.33 and six 1.17.0 with their licenses.

F8 and Escape were also tested under Weston with XWayland. On niri, the panel requests focus without changing desktop configuration. This remains unverified on niri.

**Already using a local patch?** Keep the working installation or follow the patch’s rollback instructions first. Avoid running two mpv bridges.

### Credits

- Anime4K by bloc97 (MIT). Poster index derived from [Anime Offline Database](https://github.com/manami-project/anime-offline-database) (ODbL 1.0 and DbCL 1.0). Licenses and a readable index are bundled.
- Artwork via AniList, MetaHub, MyAnimeList and TVmaze. Icons from Google Material Design Icons and Dashboard Icons. Application ID from [Jellyfin RPC](https://github.com/JustRadical/jellyfin-rpc).

Independent project unaffiliated with Jellyfin or Discord.
