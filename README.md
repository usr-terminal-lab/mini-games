# Mini Games

A single-file collection of **17 lightweight browser mini games** — mobile friendly, no build step, no dependency, works offline from one HTML file.

Version **v1.1.8** · bilingual (English / 中文) · Android APK · Debian package · GitHub Pages

## Screenshots

All shots are the real page from the v1.1.8 release, opened at phone width.

| Home — 17 games | Chinese Chess vs computer | Go (9×9) vs computer |
|---|---|---|
| ![Home screen with 17 games](docs/screenshots/01-home.png) | ![Chinese Chess against the computer](docs/screenshots/02-xiangqi.png) | ![Go 9x9 against the computer](docs/screenshots/03-go.png) |

| Achievements (20) | Settings — kid mode, phone mode, txt backup |
|---|---|
| ![Achievement panel](docs/screenshots/04-achievements.png) | ![Settings panel](docs/screenshots/05-settings.png) |

## Play online

https://usr-terminal-lab.github.io/mini-games/

## Download the single file (offline)

https://github.com/usr-terminal-lab/mini-games/releases/download/v1.1.8/mini-games-main-addon-v1.1.8.html

Save the file and open it in any browser — no server, no install, works offline.
(GitHub Pages shows the latest version only; the release link always works as a fallback.)

## Android APK

https://github.com/usr-terminal-lab/mini-games/releases/download/v1.1.8/mini-games-main-addon-v1.1.8.apk

Install it on an Android phone and tap the icon — the same games run offline inside the app. No Python, no browser, no internet. minSdk 21, targetSdk 34, self-signed, so allow "install from unknown sources" when the phone asks.

Add-on patches for the same version (smaller APKs, one feature each) are attached to the same release:

- `mini-games-main-patch.apk` — phone mode (bottom one-hand button bar, bigger controls)
- `mini-games-main-patch-allgames.apk` / `-allgames2.apk` — "played every game" achievement scanning
- `mini-games-main-patch-icon.apk` — the current green "mini Games" icon

## Linux (Debian / Ubuntu)

https://github.com/usr-terminal-lab/mini-games/releases/download/v1.1.8/minigames_1.1.8-3_all.deb

```
sudo dpkg -i minigames_1.1.8-3_all.deb
minigames          # or launch "Mini Games" from your app menu
```

The package installs the HTML to `/usr/share/minigames/`, a `minigames` launcher in `/usr/bin`, a desktop entry and hicolor icons. The launcher opens the games in an app-style window (Chrome/Chromium `--app`, Firefox fallback, `xdg-open` last). Architecture-independent, works offline.

## Linux apt repository (flat, unsigned)

```
sudo sh -c 'echo "deb [trusted=yes] https://usr-terminal-lab.github.io/mini-games/ ./" > /etc/apt/sources.list.d/minigames.list'
sudo apt update
sudo apt install minigames
```

A self-hosted flat repository on GitHub Pages (`Packages` + the `.deb` in the repo root), so upgrades work with a normal `apt upgrade`. It is not part of the official Ubuntu archive and is not GPG-signed — hence `trusted=yes`.

## Debian / Ubuntu source package (3.0 quilt)

Attached to the same release: `minigames_1.1.8-3.dsc`, `minigames_1.1.8.orig.tar.gz`, `minigames_1.1.8-3.debian.tar.xz`.

```
sudo apt install dpkg-dev debhelper
dpkg-source -x minigames_1.1.8-3.dsc
cd minigames-1.1.8
dpkg-buildpackage -us -uc -b
```

Packaging: debhelper-compat 13, `Section: web`, DEP-5 copyright, hicolor icons, man page `minigames(1)`, `Rules-Requires-Root: no`.

## Games (17)

Guess the Number · Spin Wheel · Rock Paper Scissors · Jigsaw Puzzle · Whack-a-Mole · Balloon Pop · Breakout · Tic-Tac-Toe · Catch Fruit · Reaction Test · Dodge Asteroids · Pong Duel · Mini Piano · **Chess** · **Chinese Chess** · **Gomoku** · **Go (9×9)**

The four board games (Chess, Chinese Chess, Gomoku, Go) all play against a built-in computer opponent.

## What's in the shell

- **Achievements** — 20 of them, with points and levels; unlocked state survives reloads.
- **Tasks and daily challenges** — daily refresh, best-score tracking.
- **Stats** — games played, best score per game, local leaderboard.
- **Themes** — several colour schemes, full-screen toggle, mute toggle, keyboard shortcuts.
- **Kid mode** — PIN protected (default `1234`), 30-minute daily reminder, hides clear-cache/import entries.
- **Phone mode** — bottom one-hand button bar with bigger controls.
- **Backup** — export/import to `txt`, native save into the phone's Download folder inside the APK.
- Bilingual UI, English by default, one tap to 中文.

Achievement unlock conditions are documented in a separate, frozen repo:
https://github.com/usr-terminal-lab/mini-games-achievement-triggers

## Version policy

- A new version number only when there is a real new feature.
- Bug fixes ship as extra assets on the **existing** release, not as a new version.
- Old releases and their files stay online forever — no dead links.

## Notes on 1.1.8

- Two-player over the same WiFi, from **Settings → Two-player link (WLAN VS)**. The APK can host (a small WebSocket server inside the app, port 8099); the other phone joins `ws://HOST-IP:8099`. A plain HTML page can only join — browsers cannot listen on a port.
- Online for now: guess-the-number race, tic-tac-toe, rock-paper-scissors. Every finished round lands in the VS record (games / wins).
- Fixed: the header badge was stuck on v1.1.5; chess AI captures no longer score for you, and taking your king no longer says you won.
- Android build is versionCode 33 with INTERNET / ACCESS_WIFI_STATE / NEARBY_WIFI_DEVICES; plain `http`/`ws` on the LAN is allowed for this build.

## Notes on 1.1.7

- Phone mode is a one-hand bottom bar. Running a full Ubuntu container (proot) inside the WebView APK is not possible, so the "phone mode" is UI-level, not a container.
- Chinese Chess / Chess: a captured piece now only scores for the side that captured it; when the computer takes your king you lose, as expected.

License: GPL-3.0
