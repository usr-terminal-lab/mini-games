# Mini Games Installer

One APK that carries the whole Mini Games family and installs it with one tap.

- Package: `com.usrterminal.minigames.installer`
- Contains 5 native APKs (Kotlin, Mini Games Engine-V1, no WebView): user system, main, auto, custom, debug
- All of them use `sharedUserId="com.minigames.user"` and the same signing key, so they share one Linux uid and one save file
- Tap "Install all", then confirm each system install dialog. Install the user system first; the other four keep their saves in it.

## Build

```
bash build_kotlin_apk.sh android-installer /absolute/path/mini-games-installer.apk
```

Requires kotlinc 2.1.20, Android build-tools 14, android-34, JDK 17 and the Mini Games signing key.
