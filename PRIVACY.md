# Checkpoint Privacy Policy

Last updated: December 3, 2026

## Who is responsible

- Controller: Daniseg4 (GitHub)
- Contact: https://github.com/Daniseg4/checkpoint/issues

Checkpoint is a free Windows application that automatically backs up your game saves. It is designed to work **entirely on your computer**.

## In short

- There are no accounts, no ads, no telemetry and no analytics.
- Your data is not sent to us or to third parties.
- The only internet connections are optional and are described below.

## What data the application handles (all local)

| Data | What it is for | Where it is stored |
|---|---|---|
| List of games detected or added by you | Knowing what to back up | `%APPDATA%\Checkpoint` |
| Copies of your saves (.zip files and `meta.json`) | Being able to restore earlier versions | The backup folder you choose (by default `OneDrive\Checkpoint` or `Documents\Checkpoint`) |
| Application settings | Remembering your preferences | `%APPDATA%\Checkpoint` |
| Activity history (backups, restores, notices) | Showing you what happened | `%APPDATA%\Checkpoint` |
| Learned save folders and your answers to the app's questions | Not asking you the same thing again | `%APPDATA%\Checkpoint` |
| Temporary backup files | Backing up with the game open | `%LOCALAPPDATA%\Checkpoint` (moved or deleted when finished) |
| Covers and backgrounds of your games (cached copies) | Displaying the Library | `%LOCALAPPDATA%\Checkpoint\art` |
| Playtime and last played (sessions seen by the app; Steam's local data and the time saved by Switch emulators are also read, without modifying them) | Showing hours and last session in the Library | `%APPDATA%\Checkpoint` |
| Playtime measured by Checkpoint for ports, non-store games and emulator games (start and end of each session, and the game's name). Steam games do not write it: their time is Steam's | So your hours travel with your backups to the cloud and to another PC | `tiempo-de-juego.json` inside each game's folder in your backup folder (and `%APPDATA%\Checkpoint\state.db`) |
| Your SteamGridDB key, if you add it | Requesting covers from SteamGridDB on your behalf | `%APPDATA%\Checkpoint`, encrypted with Windows data protection (only your user on this computer can decrypt it) |
| Achievement lists for your games, which achievements you have and when, their rarity and the last check | Showing achievements on each game's page and in the "Achievements" tab, and notifying you only of new ones | `%APPDATA%\Checkpoint\state.db` |
| Achievement icons (cached copies) | Drawing each achievement | `%LOCALAPPDATA%\Checkpoint\art\achievements` |
| Achievements you mark by hand ("I have it") and those you unmark, with their date | Remembering them and having them travel with your backups to another PC | `%APPDATA%\Checkpoint\state.db` and `logros-manuales.json` inside each game's folder in your backup folder |
| Fingerprints of your ROMs (a number computed from the file, with its size and date) | Not reading the whole ROM again if it has not changed | `%APPDATA%\Checkpoint\state.db` |
| Your Steam Web API, RetroAchievements (with your username) and OpenXBL keys, if you add them | Requesting your achievements from each service on your behalf | `%APPDATA%\Checkpoint`, encrypted with Windows data protection. The application never shows them again: it only indicates whether a key is saved |

Checkpoint does not send this data outside your computer. Saves may contain personal data (for example, a profile name inside a game); they stay on your computer and in the folder you choose.

## Network connections

Checkpoint only connects to the internet in these cases, and all of them can be turned off in Settings:

1. **Game database** ("Use PCGamingWiki/Ludusavi database" switch, on by default). It downloads the public Ludusavi/PCGamingWiki database from `raw.githubusercontent.com` (GitHub) on first launch; afterwards it checks again at most once a week and only downloads it again if it has changed. Without it the application keeps working.
2. **Update check** ("Check for updates automatically" switch, on by default). At most once every 24 hours, never while you play, it fetches a small file with the latest version number from GitHub Releases (`github.com`). If there is a new one, it notifies you; the installer is only downloaded if you click "Install and restart".

3. **Library covers** ("Download missing covers" switch, in Settings → Covers, on by default). If a game has no cover on your computer, Checkpoint downloads it from Steam's public CDN (`cdn.cloudflare.steamstatic.com`), requesting the image by the game's Steam application number. Covers that Steam already keeps on your computer are used offline. Nothing is ever downloaded while you play. They are stored in `%LOCALAPPDATA%\Checkpoint\art`.
   - **libretro-thumbnails** (same "Download missing covers" switch; no key). For console games — those from an emulator or a PC port such as Ship of Harkinian or ReLink — that have no cover on Steam, Checkpoint uses libretro's public thumbnail set (the one from RetroArch). It first downloads, once per console and at most every 7 days, the list of images for that console (`thumbnails.libretro.com` or, if that server does not offer it, the mirror of the same set on GitHub: `api.github.com` and `raw.githubusercontent.com`, only the `libretro-thumbnails` repositories). The game's name is looked up in that list **on your computer**; then only the chosen image is requested, so **the only thing that travels is the game's name** (the file name of its cover). HTTPS only, images of at most 5 MB and only if the server says they are images. If no source has the cover, the game's page offers "Choose cover" so you can set your own.
   - **titledb** (same "Download missing covers" switch; no key). For Switch games from an emulator (yuzu, Eden, Ryujinx…) that have no cover, Checkpoint uses titledb (`github.com/blawar/titledb`, MIT license), a public eShop database maintained by the community. Only if there is a Switch game without a cover, it downloads a regional file (`US.en.json` or, if it does not exist, `GB.en.json`; about 90 MB) from `raw.githubusercontent.com` (only the `blawar/titledb` path). It reads it without storing it whole and keeps, **on your computer**, a small index (title id → name and images). It only queries it again if a game appears that is not in that index and at least 7 days have passed; the query is conditional, so if the file has not changed it is not downloaded again. Then it requests that game's cover (the square icon) and background (the banner) from the eShop image CDN (`img-eshop.cdn.nintendo.net`). **Only public data is downloaded: nothing about your games or your saves is sent**, only the public URLs of those images. HTTPS only, images of at most 5 MB and only if the server says they are images; never while you play. The images belong to their owners and are only shown as covers in your Library.
4. **SteamGridDB** (only if you add your own API key in Settings → Covers; without a key there is no connection with SteamGridDB at all). For games that are not on Steam, or whose art is not on its CDN, Checkpoint requests covers from SteamGridDB's official API (`www.steamgriddb.com`) and downloads the image from its image server (`*.steamgriddb.com`). Your key (only to the API, never to the image server) and the Steam number or the name of the game being searched travel in those requests. When you save the key, a single request is made to check that it is valid. The key is stored encrypted and you can delete it whenever you want. SteamGridDB handles that data according to its own privacy policy.

5. **Save paths from PCGamingWiki** (same "Use PCGamingWiki/Ludusavi database" switch). Only for games that are not in the game database (those shown as "learning"), Checkpoint queries PCGamingWiki's public API (`www.pcgamingwiki.com`) to find out where that game stores its saves. Each query carries only the game's Steam number or its name; never paths from your computer or your full game list. At most one request every 2 seconds, never while you play, and the result is remembered on your computer (7 days, or 1 day if nothing was found). The paths found only add candidate folders, which go through the same save filter; nothing is ever deleted or overwritten.

6. **Achievements** ("Look up achievements online" switch, in Settings → Achievements, on by default). If you turn it off, achievements do not use the network at all: only the lists already on your computer are shown. Keys you save in the meantime are not checked until you turn it back on. Rules common to all achievement connections:
   - **Never with a game open.** It is queried when you close a game from that service and at most once every 6 hours; also when you click "Check now".
   - HTTPS only and only the servers in this list. If a server tries to redirect to another site, the request is discarded.
   - Own pace: at most one request per second to each service, and a long pause if the service asks to wait.
   - Each key only travels to the service that issued it. It is never written to the application log or to error messages.
   - The three keys are **optional** and you get them yourself from each service. Checkpoint includes no keys of its own and never asks you for passwords.

   Connections, and what travels in each:
   - **Steam Web API (`api.steampowered.com`).** Without a key: only the game's Steam number (AppID), to find out what percentage of players have each achievement. With your Steam Web API key, additionally: your key, to download the official achievement list for games whose Steam data is not on your computer (for example, a copy from another store); and, only for Steam games, the identifier of the Steam account on this PC, to read your unlocks. When you save the key, a request is made to check that it is valid.
   - **Steam images (`cdn.akamai.steamstatic.com`, `cdn.fastly.steamstatic.com`).** Achievement icons, requested by their public address. No data of yours travels.
   - **RetroAchievements (`retroachievements.org`).** Only if you add your RetroAchievements username and web key. Your username and key travel, the console number (to download the list of recognized games for that console) and the game's number on RetroAchievements (to read its list and your progress). Your ROM's fingerprint is computed on your computer and compared on your computer with that list: **neither the ROM nor its fingerprint is sent**. When you save the account, a request is made to check it. RetroAchievements handles that data according to its own privacy policy.
   - **RetroAchievements images (`media.retroachievements.org`).** Achievement icons. No data of yours travels.
   - **OpenXBL (`xbl.io`).** Only if you add your OpenXBL key, an independent service that provides access to Xbox data. Your key travels (in a header, never in the address), your Xbox identifier (the service itself returns it from the key) and the game's number on Xbox. Checkpoint limits itself to 100 requests per hour. OpenXBL handles that data according to its own privacy policy.
   - **Xbox images (`images-eds-ssl.xboxlive.com`, `store-images.s-microsoft.com`).** Xbox achievement icons. No data of yours travels.
   - **PCGamingWiki (`www.pcgamingwiki.com`).** Only with "Look up achievements online" and "Use PCGamingWiki/Ludusavi database" turned on. For a non-Steam game whose Steam number is neither on your computer nor in the game database, its page is looked up by the game's **name** to read that number. At most once every 7 days per game.

   Achievements are only read: Checkpoint never unlocks or writes any achievement on any service.

All these connections use HTTPS only. No other feature uses the network.

Your full game list is not sent in these connections: everything is requested game by game, by its number or by its name. The only data of yours that travels is that of the achievement connections described above (your keys, your RetroAchievements username and your Steam or Xbox account identifier), only to the corresponding service and only if you have added the key. Only what any HTTP request carries travels: your IP address, the date and time and the application identifier (`User-Agent: Checkpoint/<version> (+https://github.com/Daniseg4/checkpoint)`). The responding service (GitHub, Steam, SteamGridDB, libretro, Nintendo's eShop CDN, PCGamingWiki, RetroAchievements, OpenXBL or Microsoft) may log that data according to its own privacy policy.

## Files on your computer that are read without modifying them

For achievements, Checkpoint reads these files **in read-only mode**: it never changes them, never deletes them and never sends them to the internet. It also does not touch the games' processes or memory.

| File | What for | How to turn it off |
|---|---|---|
| Achievement data that Steam keeps on your PC (`Steam\appcache\stats`) and the most recently used Steam account (`Steam\config\loginusers.vdf`) | Official achievement list and your unlocks, offline | It has no switch of its own: it is read on your PC and does not leave it. "Change source" on the game page chooses which list is shown |
| Local achievement files that already exist on the PC: in a non-Steam game's folder, the file with its Steam number (`steam_appid.txt`), the achievement list (`steam_settings\achievements.json`) and its icons, and the unlocks that some copies store in the game folder or in `%APPDATA%` | Associating the game with its official Steam list and marking the achievements you get in those copies. Icons are copied to Checkpoint's icon cache; unlocks also travel with the backup of the game's saves | "Read local achievement files" switch |
| RetroArch game lists (`playlists\*.lpl`) and the ROMs of your emulator games, to compute their fingerprint (compressed files are not read) | Recognizing the game on RetroAchievements | Do not add the RetroAchievements account or turn off "Look up achievements online" |
| RetroArch, PCSX2 and DuckStation configuration: **only the RetroAchievements username** | Suggesting your username when adding the account | It is only a suggestion: you can delete it or type another. The tokens and passwords that emulators store are **never read** |
| Xbox games configuration (`MicrosoftGame.config`): the game's number | Associating the game with its Xbox list | It is read when the game is detected, like the rest of its configuration. Without an OpenXBL key it does not leave the PC |
| GOG Galaxy database (`%ProgramData%\GOG.com\Galaxy\storage\galaxy-2.0.db`), experimental | Trying to read GOG achievements. It is copied to a temporary Checkpoint folder and that copy is opened read-only; the original is never opened and the copy is deleted when finished | "GOG (experimental)" switch, off by default |

For playtime, also **in read-only mode**:

| What | What for |
|---|---|
| Time saved by the Switch emulators themselves: `play_time\*.bin` of yuzu, Eden, suyu, sudachi, citron and torzu, and `games\<game>\gui\metadata.json` of Ryujinx | Showing the hours of each Switch game separately |
| While an emulator is open, the **title of its own windows** (for example "Ryujinx … Super Mario Odyssey …"), every 5 seconds, with Windows window functions (`EnumWindows` and `GetWindowTextW`) | Knowing which game the emulator has open so its time can be counted. Only the emulator's windows, only while it runs; the process is not opened and its memory is not read. The title is not stored or sent anywhere: it is only compared with the names of your games |

Other switches in Settings → Achievements: "Notify when an achievement is unlocked" (Windows notifications on your PC, no network) and "Show hidden achievements".

## TV mode

TV mode (opened with `checkpoint.exe --tv`, for example from Apollo) **sends nothing to the internet and stores no new data about you**. It only reads Windows' display mode (resolution, refresh rate and TV size) to adjust the interface size, and, if you allow it in Settings → TV mode, temporarily lowers the PC resolution while you play. That change is not saved in Windows: when you close the game or leave TV mode, the previous resolution is restored. Sounds are generated on your computer. The options in Settings → TV mode are stored in your `settings.json`, like the rest.

While TV mode is open and no game is running, its window stays always on top and, if another application takes focus away, it takes it back. For that, Checkpoint only looks at which kind of window is in the foreground and whether it is its own (it does not open or read any other program). It never takes it from the Start menu, Task Manager, Windows notices or permission windows (UAC).

**Xbox button and Game Bar.** The option "Stop the Xbox button from opening the Game Bar while I use TV mode" is off by default. If you turn it on, when entering TV mode Checkpoint changes a single value in your Windows user registry: `HKCU\Software\Microsoft\GameBar\UseNexusForGameBarEnabled` (it sets it to 0). Before changing it, it stores in its local database the value it had (or that it did not exist). When leaving TV mode, when closing Checkpoint or, if it was closed abruptly, the next time it starts, it leaves it exactly as it was (or deletes it if it did not exist). It never touches other values or the machine registry (HKLM).

## Third-party cloud folders

If you choose as backup folder a folder synced by OneDrive, Google Drive, Dropbox or another service, that sync is done by that service's client, not by Checkpoint. Those companies will handle the files under their own terms. Checkpoint does not access your accounts or your credentials.

## Passwords and credentials

Checkpoint never asks you for passwords for Steam, Epic, Xbox, GOG, RetroAchievements or any store or service. The optional API keys (SteamGridDB, Steam Web API, RetroAchievements and OpenXBL) are obtained by you from each service, are stored encrypted and you can delete them whenever you want in Settings.

## Your rights

Since all the data is on your computer, you control it:

- **Access and portability:** you can open the folders listed above or use "Export" to get all your backups in a .zip.
- **Rectification and erasure:** you can delete backups, games or the history from the application, or delete the folders directly. In Settings → Achievements you can delete your keys, and on each game's page you can unmark any achievement marked by hand. To delete everything: uninstall Checkpoint and delete `%APPDATA%\Checkpoint`, `%LOCALAPPDATA%\Checkpoint` and your backup folder (including the `logros-manuales.json` and `tiempo-de-juego.json` files).
- **Objection and restriction:** turn off the optional connections in Settings.
- Since we do not process your data on our servers, we hold no data of yours to consult or delete. If you have questions, write to the contact given above. You can also lodge a complaint with your data protection authority (in Spain, the AEPD: www.aepd.es).

## Minors

Checkpoint collects no data from anyone, including minors. If a minor uses it, everything stays on their own computer.

## Changes to this policy

If anything relevant changes (for example, a new network connection), we will update this document and the date above. New connections will be optional and can be turned off.
