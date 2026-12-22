# GameTracker

Track your Steam library, achievements and completion on your own PC. Windows only for now.

**Download:** open the [latest release](https://github.com/loji-braydon/gametracker-releases/releases/latest) and get the `GameTracker-Setup` file under Assets. Then follow the guide below.

---

## Setup Guide

About 5 minutes. For Windows 10 or 11 (64-bit).

## What you need

- A Windows PC
- A **Steam account** with Game details set to Public
- A free **Steam API key** (step 2). RAWG and SteamGridDB keys are optional.

## 1. Download and install

1. Open https://github.com/loji-braydon/gametracker-releases/releases/latest
2. Under **Assets**, download **GameTracker-Setup-x.y.z.exe** (the other files are used by the updater).
3. Run it. It installs just for you, with no admin password, and opens GameTracker when it finishes.

**"Windows protected your PC"?** The installer is not code-signed yet, so Windows is cautious about files from new publishers. Click **More info**, then **Run anyway**.

## 2. Get your Steam key

1. Sign in to Steam in your browser and go to https://steamcommunity.com/dev/apikey
2. Domain name: `localhost`
3. Tick the agreement, click Register, and copy the key.
4. Keep it private. Steam's terms say a key belongs to one person, so each user needs their own.

## 3. First run

A **Welcome** window asks for your Steam key. Paste it, click **Test key**, then **Save**. GameTracker checks the key with Steam before saving it. If you have not imported your library yet, the import window opens next.

## 4. Import your Steam library

1. In Steam: **Settings → Privacy** — set **Game details** to Public.
2. In GameTracker click **Steam** and enter your 17-digit Steam ID. Find it in your profile URL: `steamcommunity.com/profiles/7656119...`
3. Click Import Library.

If your profile URL shows a custom name instead of numbers, look yourself up at https://steamid.io to get the number.

## Your data and backups

Your library is stored in a database file on this computer:

`%APPDATA%\GameTracker\data` (paste that into the File Explorer address bar, or use **File → Open data folder**)

- `gametracker.db` is your library, wishlist, settings and achievement history.
- `backups` holds a copy of the database from each day you used the app. The last 7 are kept.
- `config.json` holds your keys, and `sources.json` holds any custom metadata sources you added.

You can also export a copy yourself: **Settings → Export library as JSON** (no keys included).

**Uninstalling keeps this folder**, so a reinstall brings everything back. To remove everything, uninstall the app and then delete the `GameTracker` folder in `%APPDATA%`.

## Updates

GameTracker checks for updates when it starts and every few hours. When one has downloaded it asks **Restart now** or **Later**. Your library is not affected, and an update you postpone also installs when you quit.

To check by hand: **Help → Check for updates…**. If something looks wrong, **Help → Show update log** shows what the updater did.

## Managing your keys and sources

- **Settings → API Keys → Manage keys** replaces the Steam key or adds the optional ones.
- **RAWG** adds search results for games that are not on Steam, such as console-only titles.
- **SteamGridDB** adds an artwork picker (banners and covers) on game pages.
- **Settings → Metadata sources** turns sources on or off, sets the order, and lets you choose which source wins for each field.
- Keys are saved in plain text in the data folder. Do not share or zip that folder.
- If Steam ever rejects your saved key (for example you revoked it), GameTracker shows the Welcome window again at startup.

## Moving from an older version

**From the Docker version:** in the installed app choose **File → Import database…** and pick `steam-proxy\data\gametracker.db` from your old folder. Your current library is backed up first and GameTracker restarts with the imported one.

**From the old browser-only version:** open the old one, go to Settings, click **Export library as JSON**. In the new app go to Settings, click **Import from JSON**, choose the file, and accept the prompt to apply your theme and settings.

## Troubleshooting

| Problem | Fix |
|---|---|
| Windows blocks the installer | Click **More info → Run anyway**. See step 1. |
| Opening GameTracker again does nothing | Only one copy runs at a time, so it brought the open one forward. Look for it in the taskbar or system tray, or end **GameTracker** in Task Manager and start it again. |
| The Welcome window says the key was rejected | The key was revoked or mistyped. Paste a new one. |
| Steam import says no games found | Profile and Game details must both be Public. Changes can take a few minutes to apply. |
| Achievements do not load | Check that Settings → API Keys says "saved and working", and that Game details are Public. |
| Search finds nothing for a console-only game | The Steam Store only lists Steam games. Add a RAWG key with Manage keys. |
| "Could not check for updates" | Check your internet connection, then use **Help → Show update log** and send the last few lines to whoever gave you the app. |
| A "can't load your library" page appears | Close GameTracker completely and open it again. If it keeps happening, your latest backup is in the data folder's `backups` folder. |
| You want a fresh start | Close GameTracker, then delete the `GameTracker` folder in `%APPDATA%` (copy `gametracker.db` somewhere first if you might want it back). |
