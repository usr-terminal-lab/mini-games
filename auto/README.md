# Mini Games Auto

Mini Games Auto — built on the Mini Games **1.0.9** page, shipped as one HTML file, an Android APK and a Debian package.

## Screenshot

The real page from this repository's latest release, opened at phone width. The `AUTO` switch sits in the header.

![Home screen with the AUTO switch](docs/screenshots/01-home.png)

## What it is

The same 13 lightweight browser mini games, plus an **AUTO** switch in the corner.

Turn it on and the page plays by itself:

- **Guess the Number** — binary search, it narrows the range every guess until it wins
- **Rock Paper Scissors** — picks a hand, throws it, repeats
- **Spin Wheel / Dice** — presses the action button on its own
- **Tic-Tac-Toe** — takes the next free cell and answers the result dialog
- **Reaction Test** — watches the pad and taps the moment it turns green
- **Whack-a-Mole, Balloon Pop, Catch Fruit, Breakout, Dodge Asteroids** — taps across the canvas at random
- **Puzzle, Pong Duel, Mini Piano** — presses the game buttons

The switch is remembered between sessions (`localStorage` key `mgauto`). No network, no tracking.

## Play online

https://usr-terminal-lab.github.io/mini-games-auto/

## Download

| File | What it is |
|---|---|
| `mini-games-auto-v1.0.0.html` | the whole app in one file, works offline |
| `mini-games-auto-1.0.0.apk` | Android WebView app (package `minigames-auto`, versionName `mini-games-auto-1.0.0`, versionCode 1) |
| `mini-games-auto-1.0.0-source.zip` | Android source of that app (manifest, res, java, assets, build notes) |
| `minigames-auto_1.0.0-1_all.deb` | Debian package, launcher `minigames-auto`, installs next to `minigames` |
| `*.dsc`, `*.orig.tar.gz`, `*.debian.tar.xz`, `*.changes`, `*.buildinfo` | Debian source package, buildable with `dpkg-buildpackage -us -uc` |

## Debian

```bash
sudo apt-get install -y ./minigames-auto_1.0.0-1_all.deb

```

The launcher only starts the real Google Chrome (`google-chrome-stable` or `google-chrome`) with
`--app`; Chromium and other builds are not used. If Chrome is missing it prints the install command
and exits with status 1, and the HTML can always be opened by hand.

## Build from source

The Debian source package needs `debhelper`; unpack `*.dsc` with `dpkg-source -x` and run
`dpkg-buildpackage -us -uc`. The Android source zip has `BUILD.md` with the exact aapt2 / javac /
d8 / zipalign / apksigner steps.

## Version

1.0.0 — first release of this build, page base Mini Games 1.0.9.

## Repo

https://github.com/usr-terminal-lab/mini-games-auto
