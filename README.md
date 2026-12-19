# Modules

A quiet browser for Mac, Windows, iPhone, iPad and Android, with its own
small apps (weather, mail, notes, calendar, clock and more) in a dock.
More on the website: [modules-khaki.vercel.app](https://modules-khaki.vercel.app).

This repository holds only the finished apps. Download them from
[**Releases**](https://github.com/shrijo/modules-releases/releases/latest).

| Platform | File | Needs |
| --- | --- | --- |
| Mac | `Modules-macos.dmg` | macOS 12 or newer |
| Windows | `Modules-windows.zip` | Windows 10 or 11 |
| Android | `Modules-android.apk` | Android 7 or newer |
| iPhone, iPad | TestFlight, or `Modules-ios-unsigned.ipa` | iOS or iPadOS 15 or newer |

Each release says how to install its files. In short:

- **Mac:** drag Modules into Applications. The app isn't notarised, so the
  first time macOS stops it: go to *System Settings → Privacy & Security*
  and click *Open Anyway*.
- **Windows:** unzip it into a folder of your own, not Program Files, and
  run `modules.exe`.
- **Android:** open the `.apk` on the phone and allow installing from that
  source.
- **iPhone and iPad:** through TestFlight, or sign the `.ipa` with your
  Apple ID using a sideloading tool such as Sideloadly or AltStore.

## Updates

Once installed, Modules keeps itself up to date from this repository: on a
Mac when you quit it, on Windows when you close it, and on Android after
asking. Settings → Updates says which version you have, checks now, and
turns automatic updates off. On iPhone and iPad, updates come through
TestFlight.

Every release carries `update.json` and `appcast.xml`, which list each
file with its size and checksum, and their signatures. Modules installs a
download only if it is signed with the release key and matches its
checksum. Anything else is ignored.
