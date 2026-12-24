# TubeALi

TubeALi is Ali Ab's personal Android fork of
[TubeHaus](https://github.com/biolend83/tubehaus) by biolend83, based on its
`android-app` branch (version 3.0.1). All credit for the original app goes to
its author; this fork is not affiliated with or endorsed by TubeHaus, YouTube,
or Google.

## What this fork changes

- Its own name, icon, and package id (`com.ali.tubeali`), so it installs beside
  the original app.
- No update offers for the original app inside TubeALi; playback-engine client
  updates from upstream still arrive.
- The wordmark stays left-to-right in the Arabic (RTL) interface.
- Word and phrase blocking completed everywhere: home, subscriptions, search
  (including channel and playlist results and search suggestions), related
  videos, Shorts shelves and the Shorts screen, and inside YouTube playlists.
  Matching ignores Arabic letter variants, diacritics, punctuation, and spacing,
  and entries can be separated with Arabic or English commas. Searching for a
  blocked word or phrase itself shows only "This content is not available".
- One central filter gate in every list, so hidden channels (including their
  playlists) and Shorts (with Hide Shorts on) cannot leak through a screen
  that forgot to filter.
- Arabic translation for the word-blocking setting.

Your own lists (Watch later, your playlists, history, downloads) stay exempt
from blocking, as in the original.

## Building

Needs JDK 21+ and the Android SDK.

```powershell
.\gradlew.bat :android:assembleRelease --console=plain
```

Without a release key the APK is signed with the debug key. To sign with your
own key, set `TUBEHAUS_KEYSTORE`, `TUBEHAUS_KEY_ALIAS`, and
`TUBEHAUS_KEYSTORE_PASSWORD` in the environment before building. Never commit
a keystore or its password.

## License

GPL-3.0, the same license as the upstream Android app. See [LICENSE](LICENSE).
The modified source in this repository is the complete source of the TubeALi
APK releases published here.
