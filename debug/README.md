# debug-mini-games

Debug build **1.0.4** of Mini Games, built on top of the stable **1.0.9** release.

This is a **game** debug panel, not a browser/device inspector. It shows what the game is doing, never the user agent, viewport, JS heap or storage.

What changed in 1.0.4 (pre-release): the capsule position is stored in a plain text file you can open and edit yourself — `Android/data/com.usrterminal.minigames.debug/files/panel-pos.txt` (written by a small JS bridge inside the app), with `localStorage` as the fallback in a browser; the copy button now shows which of the two is in use. The capsule is also clamped back into the screen on load, on rotate and on expand, so it can never end up off-screen; round end is detected on result screens (Nice!, Play again, 再来一局) so the panel no longer says 进行中 after the game is over; the event log no longer writes one line per countdown second; and a blocked clipboard is reported honestly instead of claiming success.
What changed in 1.0.3: the debug capsule can be dragged — hold the green bar and move it anywhere, and the position is kept in `localStorage`. A tap still opens and closes the panel.
What changed in 1.0.2: the whole single-file HTML is now the stable 1.0.9 build (the English Balloon Pop page says `points` instead of the Chinese unit), and the debug panel is kept — it is still the capsule in the bottom right corner, now labelled DEBUG 1.0.2 and reporting base 1.0.9.

The `minigames-debug` launcher opens the real Google Chrome (`google-chrome-stable` or `google-chrome`) in app mode. Chromium and other Chromium builds are deliberately not used: if Google Chrome is missing, the launcher prints the install command and exits instead of starting another browser.

## Screenshots

Both shots are the real page from this repository's latest release, opened at phone width.

| Home | Achievements |
|---|---|
| ![Home screen](docs/screenshots/01-home.png) | ![Achievement panel](docs/screenshots/02-achievements.png) |

## The DEBUG panel

Capsule at the bottom-right corner. Tap it to expand.

- `版本` — build id (`1.0.4-debug`) and the stable base it came from
- `游戏` — which game is open, or `(menu)`
- `状态` — `菜单 / 未开始`, `载入中`, `进行中`, `已结束`
- `游戏状态` — live text read from the running game: messages, guesses, score, timer, progress
- `事件日志` — `open`, `load`, `state` changes, `back`, `error`, with timestamps
- `复制日志` — copies version, game, game state and the log, for bug reports
- `清空` — clears the log

The panel is read-only: it never changes game state.

## Files

- `mini-games-debug-1.0.4.html` — the whole thing in one file, works offline
- `index.html` — same content, used as the Pages entry point
- `mini-games-debug-1.0.4.apk` — Android WebView shell (package `com.usrterminal.minigames.debug`, versionName `1.0.4-debug`, versionCode 12)
- `minigames-debug_1.0.4-1_all.deb` — Debian package, launcher `minigames-debug`, installs side by side with the stable `minigames` package
- `Packages` — flat apt index for the .deb above

## Play

https://usr-terminal-lab.github.io/debug-mini-games/

## Download

https://github.com/usr-terminal-lab/debug-mini-games/releases/latest

## Android APK

Install `mini-games-debug-1.0.4.apk`. Own package id (`com.usrterminal.minigames.debug`) and the same signing key as the stable app, so it installs without uninstalling the stable build.

## Debian / apt

```
sudo apt-get install -y ./minigames-debug_1.0.4-1_all.deb
```

Or as a flat apt source:

```
echo "deb [trusted=yes] https://usr-terminal-lab.github.io/debug-mini-games/ ./" | sudo tee /etc/apt/sources.list.d/minigames-debug.list
sudo apt-get update
sudo apt-get install -y minigames-debug
```

Menu entry "Mini Games (Debug)", or run `minigames-debug`. Files live in `/usr/share/minigames-debug/`.

Stable build: https://github.com/usr-terminal-lab/mini-games

License: GPL-3.0
