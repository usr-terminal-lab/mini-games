# Mini Games Custom

Mini Games Custom — built on the Mini Games **1.0.9** page, shipped as one HTML file, an Android APK and a Debian package.

## Screenshots

Both shots are the real page from this repository's latest release, opened at phone width.

| Home | Achievements |
|---|---|
| ![Home screen](docs/screenshots/01-home.png) | ![Achievement panel](docs/screenshots/02-achievements.png) |

## What it is

The same 13 lightweight browser mini games, plus a **custom game workshop**.

- Tap **+ Custom** (or the **+** card on the grid)
- Type a name, paste a complete HTML document — the whole game, CSS and JS included
- Press **Preview** to play it immediately in the game frame
- Press **Save** and it becomes a ★ card on the grid, next to the built-in games

Saved games can be edited, deleted, **exported to JSON** and **imported** back, so a game can be
written on one device and moved to another. Everything lives in `localStorage` under the key
`mgcustom`; nothing is uploaded anywhere. The frame is same-origin and isolated from the grid page.

## Play online

https://usr-terminal-lab.github.io/mini-games-custom/

## Download

| File | What it is |
|---|---|
| `mini-games-custom-v1.0.0.html` | the whole app in one file, works offline |
| `mini-games-custom-1.0.0.apk` | Android WebView app (package `minigames-custom`, versionName `mini-games-custom-1.0.0`, versionCode 1) |
| `mini-games-custom-1.0.0-source.zip` | Android source of that app (manifest, res, java, assets, build notes) |
| `minigames-custom_1.0.0-1_all.deb` | Debian package, launcher `minigames-custom`, installs next to `minigames` |
| `*.dsc`, `*.orig.tar.gz`, `*.debian.tar.xz`, `*.changes`, `*.buildinfo` | Debian source package, buildable with `dpkg-buildpackage -us -uc` |

## Debian

```bash
sudo apt-get install -y ./minigames-custom_1.0.0-1_all.deb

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

https://github.com/usr-terminal-lab/mini-games-custom
