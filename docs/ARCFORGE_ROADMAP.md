# ArcForge Roadmap

ArcForge is an unofficial, community-maintained customization of ApkStart by RoutineMiku. It is maintained by @Loki_Lancer and is not affiliated with or endorsed by Marvel, Disney, WhatsApp, Google, or the upstream developer.

## Project goal

Build a polished Android app runner for Windows (and retain Linux support where practical), with an English-first experience and a compatibility-focused app library. The first major compatibility target is WhatsApp, followed by other apps selected by the project maintainer.

## Current foundation

- Electron desktop application.
- Self-contained QEMU-based Android runtime.
- APK installation and per-app desktop windows/shortcuts.
- Existing multi-language interface and English manual.

## Planned phases

### Phase 1 — ArcForge identity and build foundation
- [x] Rebrand package metadata and desktop product name.
- [x] Update the main window title and visible brand.
- [x] Update the project README and add this roadmap.
- [ ] Rename the GitHub repository to `ArcForge` or `arcforge` after checking the redirect and clone URL.
- [ ] Replace upstream-specific installer/store identity and signing configuration only when valid project-owned values are available.
- [ ] Build and launch a Windows test installer.

### Phase 2 — English-first polish
- [ ] Set English as the first-run default while preserving the language selector.
- [ ] Audit UI, diagnostics, logs and the built-in manual for untranslated user-facing text.
- [ ] Add ArcForge theme colors, original logo and installer artwork.
- [ ] Make project links and update metadata point to the ArcForge fork.

### Phase 3 — Compatibility lab
- [ ] Add a clear compatibility report for each installed app.
- [ ] Test APK install, launch, network, keyboard, windowing and app persistence.
- [ ] Add a repeatable test checklist and store results in the repository.
- [ ] Investigate required Android services and architecture support based on legitimate app requirements.

### Phase 4 — WhatsApp-first testing
- [ ] Check whether the current Android image meets WhatsApp's supported Android and service requirements.
- [ ] Test installation and normal account verification using the user's own account and device.
- [ ] Verify notifications, network connectivity, persistence and updates.
- [ ] Document known limitations honestly; do not bypass app security or device-integrity checks.

### Phase 5 — Stable release
- [ ] Run the upstream test suite and ArcForge-specific tests.
- [ ] Produce a signed or clearly unsigned test build with versioned release notes.
- [ ] Publish compatibility results and known issues before recommending it for daily use.

## Important compatibility note

An app runner cannot guarantee every Android app will work. Apps may require specific Google services, supported Android versions, hardware features, device certification or security checks. ArcForge will focus on compatibility and transparent diagnostics rather than circumventing those checks.

## License and attribution

This project is based on the MIT-licensed ApkStart project. Preserve the upstream license and copyright notice, and identify the upstream project in distributions. See [LICENSE](../LICENSE) and the [upstream repository](https://github.com/RoutineMiku/apkstart).
