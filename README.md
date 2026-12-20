# Nocturne — Downloads

Nocturne is a streaming catalog app for **movies, TV shows and anime**, with a
Netflix-style interface, live data from TMDB and AniList, and playback through
the Vidy player.

This repository only hosts the ready-to-install downloads. No source code,
API keys or tokens are published here.

---

## Download & install

### Android (APK)

**Requirements:** Android 7.0 (API 24) or newer, phone or tablet.

1. On your Android device, tap the button below to download **`Nocturne-Android.apk`**.
2. Open the downloaded file. If asked, allow your browser or Files app to
   **install unknown apps** (Settings → Apps → Special access → Install unknown apps).
3. Tap **Install**, then **Open**. No additional libraries, Python or setup are needed.

[![Download Android APK](https://img.shields.io/badge/Download-Nocturne--Android.apk-E50914?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Haider328462/nocturne-downloads/releases/latest/download/Nocturne-Android.apk)

Direct link: <https://github.com/Haider328462/nocturne-downloads/releases/latest/download/Nocturne-Android.apk>

### Windows (64-bit installer)

**Requirements:** Windows 10 or 11, 64-bit.

1. On your Windows PC, click the button below to download **`Nocturne-Setup-2.0.0.exe`**.
2. Run the downloaded file. If Windows SmartScreen shows a warning because the
   app is not code-signed, click **More info → Run anyway**. No administrator
   rights are needed — the installer installs for your user account only.
3. Follow the installer: it installs Nocturne for your user account under
   `%LOCALAPPDATA%\Programs\Nocturne`, creates **Desktop** and **Start Menu**
   shortcuts, and adds an uninstaller in **Settings → Apps**.
4. Launch **Nocturne** from the shortcut. Everything it needs (including the
   local TMDB/AniList proxy and the Vidy player) is bundled — no Python required.

[![Download Windows Installer](https://img.shields.io/badge/Download-Nocturne--Setup--2.0.0.exe-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Haider328462/nocturne-downloads/releases/latest/download/Nocturne-Setup-2.0.0.exe)

Direct link: <https://github.com/Haider328462/nocturne-downloads/releases/latest/download/Nocturne-Setup-2.0.0.exe>

#### Portable option (no installation)

Prefer not to install anything? Download the portable zip, unzip it anywhere
and double-click `Nocturne.exe`:

[![Download Windows Portable](https://img.shields.io/badge/Download-Nocturne--Windows--x64.zip-6e7681?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Haider328462/nocturne-downloads/releases/latest/download/Nocturne-Windows-x64.zip)

Direct link: <https://github.com/Haider328462/nocturne-downloads/releases/latest/download/Nocturne-Windows-x64.zip>

---

## Also on Linux

Nocturne also has a native Linux desktop build (Python + pywebview). Ask the
maintainer for access to the private source repository to install it with
`./install.sh`.

## Notes

- **Internet connection required** to load the live catalog, artwork and video.
- **Unsigned builds:** the APK is self-signed and the Windows installer is not
  code-signed, so Android may show "unknown source" prompts and Windows
  SmartScreen may show "Windows protected your PC". Both are normal for
  independently distributed apps — use the prompts above to continue.
- **Updates:** re-download the latest files from the
  [Releases](https://github.com/Haider328462/nocturne-downloads/releases) page.
  On Windows, running a newer installer upgrades the existing installation
  in place; on Android, installing the newer APK updates the app and keeps
  your data.
- **Uninstall:** on Windows use **Settings → Apps → Nocturne → Uninstall**
  (or `Uninstall Nocturne` in the Start Menu folder); on Android simply
  uninstall the app from Settings or your launcher.

## Credits

This product uses the TMDB API and AniList but is not endorsed or certified by
TMDB or AniList. Playback is provided through the Vidy embed player.
