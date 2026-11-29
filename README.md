# ArcForge

**An Android app runner for Windows 10/11 (64-bit).** Install Android APKs and launch them as individual Windows-style app windows, with Desktop and Start Menu shortcuts.

[Interface translations](docs/I18N.md) · English / 简体中文 / Português (Brasil) / Русский / Tiếng Việt / Español / 日本語 / 한국어

<p align="center"><img src="docs/images/logo.png" alt="ArcForge logo" width="160" /></p>

[![CI](https://github.com/lokilancer/apkstart/actions/workflows/ci.yml/badge.svg)](https://github.com/lokilancer/apkstart/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/lokilancer/apkstart?include_prereleases&sort=semver)](https://github.com/lokilancer/apkstart/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6.svg)](#)

> **Set the interface to English:** Settings → Interface Language → English. The interface updates immediately. The built-in manual also has an English version.

ArcForge is an unofficial, community-maintained fork of [ApkStart](https://github.com/RoutineMiku/apkstart), customized by @Loki_Lancer. It is an early-stage, free and open-source project maintained in the developer's spare time. It has no advertisements; some features and app compatibility may still be imperfect.

## What it does

- **Install APKs by double-clicking:** Associate APK files with ArcForge, then double-click an APK in File Explorer to install it.
- **Create shortcuts for Android apps:** Extracts each app's icon and creates Windows shortcuts.
- **Launch apps in separate windows:** App windows use the Android app's title and icon. Window mode supports resizing and remembers each app's size; fullscreen preserves the app's aspect ratio.
- **Integrate with Windows search:** Creates Desktop and Start Menu shortcuts. Search for an app by name and launch it directly.
- **Share files with Windows:** The Windows folder `%USERPROFILE%\ArcForgeShared` synchronizes with `/sdcard/ArcForgeShared` in Android.
- **Manage its own Android runtime:** Downloads and manages Android Emulator, adb and Android system images. It does not require or control MuMu, LDPlayer, BlueStacks or WSA.
- **Keep the shell lightweight:** Android runtime components are deployed as needed and reused between launches.

![ArcForge main window](docs/images/app.png)

## Download and install

Download a release from [GitHub Releases](https://github.com/lokilancer/apkstart/releases) or [Gitee Releases](https://gitee.com/daily-miku/apkstart/releases) (often faster in mainland China).

| Package | Best for |
|---|---|
| Microsoft Store package (`.msix`) | Store installation and Store-managed updates; includes runtime |
| Full portable ZIP | Running without installation, with Android runtime included |
| Setup installer (`-Setup.exe`) | Installer, shortcuts and uninstall entry |
| Lightweight portable ZIP | Smaller download; runtime is downloaded on first launch |

Package names and sizes vary by release. See the release page for current files.

## How it works

1. Open ArcForge or install an APK.
2. ArcForge reads the APK's package name, icon, launcher activity, ABI and screen orientation.
3. If needed, ArcForge starts its Android runtime.
4. Android launches the app through its resolved launcher entry.
5. ArcForge presents the emulator window as an app window, with its title, icon and orientation.

The runtime uses Android Emulator and an Android 14 system image (API 34). Components are downloaded from their official sources when needed.

## Orientation and tablet layout

During installation, ArcForge reads `AndroidManifest.xml` to estimate an app's orientation and stores it for later launches. It uses a portrait display of 720 × 1280 or a landscape display of 1280 × 720. Sensor-based apps may be checked again after their first launch.

The rotation button remembers orientation for each app. Settings also offer forced portrait and forced landscape. The optional **Tablet layout** setting uses a logical density of 190 dpi (about 606 dp at 720 pixels wide), allowing supported apps to use tablet layouts. Turn it off for phone-style layouts.

## Updates

Choose Settings → Software Update → Check for Updates, or use the tray menu. ArcForge checks GitHub and Gitee, compares versions and tests download sources before selecting one. Downloads support parallel chunks and resume where available.

Installer builds download and run the setup package. Lightweight portable builds replace the program directory. Runtime data, installed apps and snapshots are stored separately and are preserved during updates.

Settings let you select a preferred source, disable public mirrors or configure a custom mirror prefix.

## Settings and diagnostics

Settings are organized into: General & Installation; Display & Windows; Controls & Input; Performance & Resources; Network & Downloads; Diagnostics & Repair; Integration & Files; and Updates & About.

Search works across all categories, and ArcForge remembers the last section you opened. Automatic diagnostics can check the runtime, adb connection, storage, settings, network and recent logs. Repair actions include restarting the runtime, removing stale lock files, cleaning orphaned emulator processes, invalidating broken snapshots and resetting Android networking.

Diagnostics treat failed probes as unknown rather than definite problems and avoid repeatedly reporting an unchanged issue.

## Runtime and compatibility

ArcForge manages its runtime under `%APPDATA%\apkstart\runtime`. Components include:

| Component | Purpose |
|---|---|
| Android platform-tools (adb) | Install and launch apps |
| Android Emulator | Virtual Android device and graphics translation |
| Android 14 Google Play x86_64 system image | Android OS, Google Play services and ARM translation support |
| Android Emulator Hypervisor Driver (optional) | Hardware acceleration; WHPX is also supported |

The Runtime page guides first-time setup and starts Android after deployment. Software emulation is available without hardware acceleration, but may be much slower.

**ARM compatibility:** Enable ARM compatibility mode for apps with ARM-only native libraries. The Android 14 image includes a newer translation layer. The developer reports testing an ARM64-only short-video app successfully, including video playback. Apps with strict emulator detection or requirements for real sensors/baseband may still fail.

**Split APKs:** `.apks` and `.xapk` packages are unpacked and installed with `install-multiple`.

**Networking:** Android uses QEMU user-mode NAT and the host's network connection. ArcForge does not create a Windows virtual network adapter.

**Hardware acceleration:** Use Windows Hypervisor Platform (WHPX) or Google's Android Emulator Hypervisor Driver (AEHD). Software emulation can run without acceleration, but performance may be poor.

## Build from source

Requirements: Node.js/npm and Windows 10/11 x64.

```powershell
npm install
npm start
npm run assoc:on       # Optional: register APK double-click installation
npm run pack           # Build lightweight portable package
node build/zip.js dist/ArcForge-win64-portable ArcForge-win64-portable.zip
```

To build a package with the full runtime:

```powershell
npm run runtime
npm run build:exe
```

Other package scripts include `npm run pack:full` and `npm run build:msix`. See `package.json` and build scripts for current targets.

## Project structure

```text
src/                   Application source
  main.js              Electron main process, windows, tray and IPC
  preload.js            Secure bridge
  ui/                  HTML, CSS and JavaScript interface
  core/                APK parsing, adb, runtime, shortcuts and file sync
engine/                Runtime component download cache
tools/platform-tools/   Portable adb location
test/                  Unit, integration and UI tests
build/                 Packaging scripts
scripts/               Command-line helpers
```

## Command line

```text
ArcForge.exe                         Open the main window
ArcForge.exe <path-to.apk>           Install an APK
ArcForge.exe --launch <package-name> Launch an installed app
```

## Tests

```powershell
npm test
npm run test:boot
npm run selftest
npm run test:i18n
npm run i18n:check
npm run test:ui
npm run test:ui:en
npm run test:i18n:ui
```

`npm run selftest` checks adb connectivity, Android version, freeform support and shared-folder synchronization. Add `--apk <app.apk>` to test installation, launch, foreground status and screenshot capture. Real app compatibility still requires manual testing on the target computer.

## Project notes

- ArcForge is not a hypervisor built from scratch. It uses Android Emulator, QEMU, AOSP and adb, focusing on a Windows-style app-launching experience.
- The shared folder uses bidirectional synchronization rather than a direct NTFS mount.
- Some underlying runtime diagnostics and raw logs may still appear in Chinese.
- Android system images, QEMU binaries and Google components are downloaded separately from their official sources and remain subject to their own licenses.

## Author

ArcForge is developed and maintained by **RoutineMiku**.

- [Original project](https://github.com/lokilancer/apkstart)
- [Gitee mirror](https://gitee.com/daily-miku/apkstart)

## Contributing

Issues and pull requests are welcome. Please run `npm test` before submitting changes. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE). The source package contains ArcForge's code and the Electron runtime. Android system images, QEMU binaries and Google components are downloaded on demand and follow their respective licenses.
