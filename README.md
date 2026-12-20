# mini-games

A single-file collection of 13 lightweight browser mini games — mobile-friendly, dependency-free.

## Screenshots

Taken in Chrome from the downloaded release file (address bar shows the local `file://` path, not Pages).

![Guess the Number with a custom -50 to 50 range](screenshot-guess-range.png)

![Rock Paper Scissors round](screenshot-rps.png)

## Play online

https://usr-terminal-lab.github.io/mini-games/

## Download the single file (offline)

https://github.com/usr-terminal-lab/mini-games/releases/latest

Save `mini-games-v1.0.9.html` and open it in any browser — no server, no install, works offline.
(GitHub Pages unavailable? Use this download instead.)

## Android APK (no Python needed)

https://github.com/usr-terminal-lab/mini-games/releases/download/v1.0.9/mini-games-v1.0.9.apk

Install it on an Android phone and tap the icon — the same 13 games run offline inside the app. No Python, no browser, no internet.
Allow "install from unknown sources" when the phone asks; the APK is self-signed.

## Linux (Debian / Ubuntu) — .deb package

https://github.com/usr-terminal-lab/mini-games/releases/download/v1.0.9/minigames_1.0.9-1_all.deb

```
sudo dpkg -i minigames_1.0.9-1_all.deb
minigames          # or launch "Mini Games" from your app menu
```

The package installs the HTML to `/usr/share/minigames/`, a `minigames` launcher in `/usr/bin`, a desktop entry and hicolor icons. The launcher opens the games in an app-style window (Chrome/Chromium `--app`, Firefox fallback, `xdg-open` last). Architecture-independent, works offline.

## Linux apt repository (flat, unsigned)

```
sudo sh -c 'echo "deb [trusted=yes] https://usr-terminal-lab.github.io/mini-games/ ./" > /etc/apt/sources.list.d/minigames.list'
sudo apt update
sudo apt install minigames
```

This is a self-hosted flat repository on GitHub Pages (`Packages` + `minigames_1.0.9-1_all.deb` in the repo root), so upgrades work with a normal `apt upgrade`. It is not part of the official Ubuntu archive and is not GPG-signed — hence `trusted=yes`.

## Debian / Ubuntu source package (3.0 quilt)

The release also ships a policy-compliant source package. Grab these three files into one directory:

```
minigames_1.0.9-1.dsc
minigames_1.0.9.orig.tar.gz
minigames_1.0.9-1.debian.tar.xz
```

Then:

```
sudo apt install dpkg-dev debhelper
dpkg-source -x minigames_1.0.9-1.dsc
cd minigames-1.0.9
dpkg-buildpackage -us -uc -b        # build the binary .deb
lintian ../minigames_1.0.9-1_amd64.changes
```

Uploading to a Launchpad PPA (needs your signed GPG key registered on Launchpad and `dput`):

```
sudo apt install dput
dput ppa:<your-launchpad-id>/minigames minigames_1.0.9-1_amd64.changes
```

Packaging highlights: `debian/` with debhelper-compat 13, `Section: web`, DEP-5 `debian/copyright`, hicolor icons installed by `dh_install`, man page `minigames(1)`, `Rules-Requires-Root: no`, and a lintian override for the single-file HTML upstream. Built on jammy; `lintian` reports 0 errors.

## How to play (new in 1.0.6, corrected in 1.0.7)

Every game now explains itself: each card on the home screen carries a one-line summary, and the four games that used to have no description (Guess the Number, Rock Paper Scissors, Dice, Sliding Puzzle) show full rules right inside the page, in English and Chinese. The collection page also shows its version (`v1.0.8`) next to the title.

The 1.0.7 fix: the sliding puzzle is a 3×3 board of eight colour tiles, not "1 to 15", its move counter sits above the board, and the timed spinner page got a how-to-play line of its own.

The 1.0.8 fix: three English pages — Whack-a-Mole, Balloon Pop and Reaction Test — never started, because an unescaped apostrophe (`Time's up`, `don't jump`) cut a single-quoted string short and the whole inline script failed with `SyntaxError: missing ) after argument list`, so the Start button had no listener. All three now escape the apostrophe, all 26 game scripts pass `node --check`, and the English pages were re-tested. The Chinese pages were never affected.

The 1.0.9 fix: the English Balloon Pop page printed its result with the Chinese unit — `Nice! 120 分` / `Time's up! 90 分`. Both branches now read `points`, so the English UI stays English; nothing else changed.

## Games

Guess the Number · Spin Wheel · Rock Paper Scissors · Sliding Puzzle · Whack-a-Mole · Balloon Pop · Breakout · Tic-Tac-Toe · Catch Fruit · Reaction Test · Dodge Asteroids · Pong Duel · Mini Piano

Bilingual UI (English / 中文), default language is English.

License: GPL-3.0
