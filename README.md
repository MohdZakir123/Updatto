<p align="center"><img src="docs/icon.png" width="104" alt="Updatto icon"></p>

<h1 align="center">Updatto</h1>

<p align="center"><b>Every app update on your phone, in one place.</b><br>GitHub, F-Droid, IzzyOnDroid, direct APK links and Google Play.</p>

<p align="center"><img src="https://img.shields.io/github/v/release/MohdZakir123/Updatto?style=flat-square&label=version&color=7C6CF2" alt="Latest version"> <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 8.0 or newer"></p>

<p align="center"><a href="https://github.com/MohdZakir123/Updatto/releases/latest"><img src="https://img.shields.io/badge/Download-APK-7C6CF2?style=for-the-badge&logo=android&logoColor=white" alt="Download the APK"></a></p>

<p align="center">
  <img src="docs/updates.png" width="31%" alt="Updates screen with the app list">
  <img src="docs/sources.png" width="31%" alt="Sources screen">
  <img src="docs/settings.png" width="31%" alt="Settings screen">
</p>
<p align="center"><sub>Screens from version 1.7.0</sub></p>

## Why Updatto

- **One list, one button.** Check everything at once and install what is new.
- **Checks before it installs.** The signing key must match the app you already have. The SHA-256 is compared too when the source publishes one.
- **The right APK for your phone.** arm64, arm32 or x86, picked for you.
- **No account, no ads, no tracking.**

## Install

1. Download the APK from [Releases](https://github.com/MohdZakir123/Updatto/releases/latest). One file works on every phone with Android 8.0 or newer.
2. Open it and allow the install when Android asks.
3. Open Updatto and tap **Auto-Discover** in the Installed tab.

After that, Updatto shows its own updates too.

## Good to know

- Google Play apps are updated by the Play Store. Updatto only opens the right page.
- Full app sizes need the Usage access permission. It is optional.
- What changed in each version: [CHANGELOG.md](CHANGELOG.md)

<details>
<summary><b>Is my copy the real one?</b></summary>

Every official build is signed with the same key. Android refuses to install a build with a different key over it. SHA-256 of the signing certificate:

```
5934f99a9a5f1f5bcbfc71508657b796734849ad0a235db562d4e07cf853c56c
```

Check it with `apksigner verify --print-certs Updatto.apk`.

</details>

---

<p align="center">Made by <b>Zakiruddin</b></p>
<p align="center"><sub>GitHub, Google Play and other names and logos belong to their owners. This app is not made or endorsed by them.</sub></p>
