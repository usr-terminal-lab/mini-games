# Mini Games User

Background user system for the Mini Games family. Version v1.0.0. Built on our own engine **Mini Games Engine-V1** (Kotlin + native views + Canvas, no WebView, no HTML assets).

- Package: `com.minigames.app.user.server`
- Shared Linux uid: `android:sharedUserId="com.minigames.user"`. When Mini Games main, auto, custom and debug are signed with the same key, all of them run under the same `u0_axxx` and read/write this app's save file.
- No launcher icon: it only shows up in the system app list and is called by the other Mini Games apps.
- Ships 4 games (Guess Number, Tic-Tac-Toe, Rock Paper Scissors, Reaction), native save data, 16 achievements, JSON backup export/import, Chinese/English switch, 2027 teaser and New Year dialog.

## Build

```
bash build_kotlin_apk.sh android-user /absolute/path/mini-games-user-v1.0.0.apk
```

Requires kotlinc 2.1.20, Android build-tools 14, android-34, JDK 17 and the Mini Games signing key.

## Artifacts

- `mini-games-user-v1.0.0.apk`
- `minigames-user_1.0.0-1_all.deb` (carries the APK and source for transfer; install the APK on an Android device)
- No HTML build
