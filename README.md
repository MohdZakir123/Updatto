# Updatto

An Android app that checks all your apps for updates in one place: GitHub Releases, F-Droid, IzzyOnDroid, custom repositories, direct APK links and Google Play.

Made by Zakiruddin. Versions before 1.5.0 were called UniDroid.

## Download

Get the latest APK from [Releases](https://github.com/MohdZakir123/Updatto/releases/latest). Android 8.0 or newer. After that, the app shows its own updates in Settings.

## Is it the real one?

Every official build is signed with the same key. Android refuses to install a build with a different key over it. SHA-256 of the signing certificate:

```
5934f99a9a5f1f5bcbfc71508657b796734849ad0a235db562d4e07cf853c56c
```

Check it with `apksigner verify --print-certs Updatto.apk`.

## Good to know

- Google Play apps are updated by the Play Store. Updatto only opens the right page.
- Full app sizes need the Usage access permission. It is optional.

The changes in every version are listed in [CHANGELOG.md](CHANGELOG.md) and on each release.

GitHub, Google Play and other names and logos belong to their owners. This app is not made or endorsed by them.
