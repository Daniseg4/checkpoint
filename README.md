<p align="center">
  <a href="https://ko-fi.com/daniseg">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi" height="48">
  </a>
</p>

<p align="center">
  <em>Checkpoint is 100% free and always will be. If it ever saved your 80-hour playthrough, you can buy me a coffee ☕ (or two — this gets coded at night).</em>
</p>

<h1 align="center">Checkpoint</h1>

<p align="center"><strong>Never lose a save again.</strong></p>

<p align="center">
Checkpoint finds the games on your PC and backs up their saves by itself, while you play, to the cloud folder you choose.
</p>

<p align="center">
  <a href="https://github.com/Daniseg4/checkpoint/releases/latest"><strong>⬇️ Download for Windows</strong></a>
  &nbsp;·&nbsp; Free &nbsp;·&nbsp; No account &nbsp;·&nbsp; No telemetry &nbsp;·&nbsp; ~4.5 MB
</p>

<p align="center">
  <img src="screenshots/01-biblioteca.png" alt="Checkpoint Library with game covers" width="900">
</p>

---

## Why Checkpoint

- 🎮 **Finds your games on its own.** Steam, Epic, GOG, Xbox, PC ports, emulators and games without a store. It looks up where each one saves; for unknown games it learns the folder while you play and, if unsure, asks you once.
- 💾 **Backs up while you play.** Every time the game saves, Checkpoint makes a verified .zip copy, even with the game running. If nothing changed, no new copy is made.
- ☁️ **Your cloud, not ours.** Backups go to the folder you pick, for example your OneDrive, Google Drive or Dropbox folder, and that service's own client syncs it. Checkpoint has no servers and keeps nothing outside your PC and that folder.
- ⏪ **Go back in one click.** Keeps several versions per game (5 by default, up to 50); pin the important ones and restore any of them. Before restoring it always backs up what is there, so you can undo it too.
- 🔁 **Reinstall and your save comes back.** When you reinstall a game, or move to a new PC, Checkpoint notices and brings back your most recent save (it asks first, or does it automatically if you choose so).
- 🖼️ **A good-looking Library.** All your games with covers, search, platform filters, favourites and a Play button.
- ⏱️ **Your playtime, everywhere.** Steam hours, plus the time Checkpoint tracks for ports, emulators and non-store games, which travels with your backups through the cloud folder to your other PC.
- 🏆 **Achievements.** Official Steam and Xbox lists, and RetroAchievements for your emulated games, with a notification when you unlock one. The keys for each service are yours and optional.
- 📺 **TV mode.** A console-style interface for the couch: gamepad controls, launches from Apollo and Artemis, the Xbox button opens a bar for your current game (back to game, back up now, achievements, volume, close game), and you can shut down, restart or sleep the PC from the TV. Optionally it lowers the PC resolution while you play and restores it afterwards.
- 🌍 **In Spanish and English.**
- 🔒 **Private.** No account, no ads, no telemetry. Your keys are stored encrypted on your PC and only go to the service that issued them. Every internet connection is optional and can be turned off. Details in the [privacy policy](PRIVACY.md).

## ⚡ Built to stay out of your way

A backup tool should be invisible. Checkpoint is a native Rust core with a lightweight Tauri UI, and the installer is only ~4.5 MB.

| Situation | CPU | RAM |
|---|---|---|
| Idle in the system tray | ≈ 0.006 % | ≈ 19 MB |
| Window open on a game page with achievements | ≈ 0.014 % | ≈ 37 MB |
| After closing the window | ≈ 0.005 % | ≈ 10 MB |
| TV mode while you play (window minimized) | ≈ 0.04 % | — |

- 🪟 **The window is destroyed, not hidden.** Close it and its memory goes back to your system.
- 📡 **Zero network while you play.** Every download (covers, databases, achievements, updates) waits until the game closes.
- 😴 **Backups pause by themselves** when nothing changed, so there is no pointless work and no duplicate copies.

*Figures measured on a typical gaming PC over 60 s.*

## Screenshots

| | |
|---|---|
| ![Game page with its versions and achievements](screenshots/02-ficha-logros.png) | ![Achievements tab](screenshots/03-logros.png) |
| **Game page:** versions, restore and achievements | **Achievements:** recent, rarest and progress for each game |
| ![Settings](screenshots/04-ajustes.png) | ![TV mode: library](screenshots/05-tv-biblioteca.png) |
| **Settings:** backup folder, versions and restore | **TV mode:** your library on the big screen |
| ![TV mode: game page](screenshots/06-tv-ficha.png) | ![TV mode: Xbox button bar](screenshots/07-tv-boton-xbox.png) |
| **TV mode:** page with achievements and backups | **Xbox button:** the bar for your current game |
| ![TV mode: adjust borders](screenshots/08-tv-ajustar-bordes.png) | |
| **Adjust borders** so nothing is cut off on the TV | |

*Screenshots use sample data (Spanish interface).*

## Download

1. Download `Checkpoint_x.y.z_x64-setup.exe` from the [latest release](https://github.com/Daniseg4/checkpoint/releases/latest).
2. Run it. It installs for your user only, no administrator rights needed.
3. Updates arrive on their own: Checkpoint tells you and only installs when you click "Install and restart". They are signed, and Checkpoint checks the signature before installing.

> ⚠️ **Windows SmartScreen warning.** The installer is not code-signed yet, so Windows may say it "protected your PC". Click **More info → Run anyway**. Only download Checkpoint from this page.

**Requirements:** Windows 10 or 11, 64-bit (x64).

## FAQ

**Is it free?**
Yes, completely. No ads, no paid tier, no account.

**Does it upload my saves anywhere?**
No. It only copies them to the folder you choose. If that folder is your OneDrive, Google Drive or Dropbox folder, that service's client uploads them, like any other file of yours.

**Can it cause anti-cheat problems?**
Checkpoint never touches game files or processes: it only reads their save folders and checks which programs are running using documented Windows APIs. It does not inject code, read other processes' memory or modify executables. It only writes to a game's save folder when you restore a backup (or when automatic restore does it after a reinstall).

**What if a game is missing?**
Add it by hand in one click from the Library. If Checkpoint doesn't know where it saves, it learns the folder the first time you play.

**Where do I get help or report a bug?**
In this repository's [Issues](https://github.com/Daniseg4/checkpoint/issues).

## Donations

Checkpoint is 100% free and always will be. If it ever saved your 80-hour playthrough, you can buy me a coffee ☕ (or two — this gets coded at night).

<p align="center">
  <a href="https://ko-fi.com/daniseg">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi" height="48">
  </a>
</p>

## Credits and license

Checkpoint uses data and assets from [PCGamingWiki](https://www.pcgamingwiki.com/) and [Ludusavi](https://github.com/mtkennerly/ludusavi-manifest), Steam, [RetroAchievements](https://retroachievements.org), [Kenney](https://kenney.nl) sounds, [titledb](https://github.com/blawar/titledb) and [libretro-thumbnails](https://github.com/libretro-thumbnails/libretro-thumbnails). All third-party software and data licenses are in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

Checkpoint is freeware: see the [license](LICENSE.md). Steam, Xbox, Nintendo and all other store, platform and game names are trademarks of their owners; Checkpoint is not affiliated with them.
