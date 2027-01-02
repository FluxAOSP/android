<p align="center"><img src="branding/hero.svg" width="100%" alt="FluxAOSP — Familiar Android. A Flux touch."></p>
<p align="center">
  <img src="https://img.shields.io/badge/Android-16%20QPR2-A54438?style=flat-square&logo=android&logoColor=white" alt="Android 16 QPR2">
  <img src="https://img.shields.io/badge/Base-Lunaris%20AOSP-C56B59?style=flat-square" alt="Lunaris AOSP">
  <img src="https://img.shields.io/badge/Device-waffle-A54438?style=flat-square" alt="OnePlus 12">
  <img src="https://img.shields.io/badge/Status-In%20development-B87665?style=flat-square" alt="In development">
</p>
<p align="center"><a href="#vision">Vision</a> · <a href="#design-language">Design</a> · <a href="#flux-apps">Flux apps</a> · <a href="#development">Development</a> · <a href="#source-initialization">Build source</a> · <a href="#credits">Credits</a></p>

## Vision

FluxAOSP is an independent, Lunaris AOSP-based Android project. The goal is to deliver a familiar Android experience where the system and everyday apps share one consistent visual language, without giving up the customization and device capabilities of the upstream ROM.

The first release target is the **OnePlus 12 (waffle)**. FluxAOSP is still in pre-alpha source preparation; no public flashable build has been released.

<p align="center"><img src="branding/experience.svg" width="100%" alt="Expressive, connected and familiar design pillars"></p>

## Design language

Material 3 Expressive is the visual direction for FluxAOSP. The Sunset palette anchors the project identity; the Android UI itself is intended to respect wallpaper-derived dynamic colors.

| Direction | What it means in practice |
|---|---|
| **Expressive shapes** | Rounded, connected surfaces, asymmetric corner treatments and distinctive pills |
| **Consistent navigation** | Shared Flux patterns across applications, expressive transitions and meaningful haptics |
| **Dynamic color** | Wallpaper-based light and dark surfaces, with a cohesive hierarchy of accent colors |
| **Readable typography** | System fonts, comfortable spacing, larger key information and accessible contrast |
| **A familiar system** | Preserve Lunaris customization and launcher behavior; integrate Flux identity deliberately |

These are design goals for the ROM, not claims that the system UI is already implemented. The Flux app repositories provide the working design references.

## Flux apps

<p align="center"><img src="branding/ecosystem.svg" width="100%" alt="Twelve Flux applications grouped into four categories"></p>

The Flux ecosystem already exists as individually released Android apps. Our first ROM integration will use verified releases of those apps, preserving their established signing certificates so app updates can continue independently where Android permits.

<table>
  <tr>
    <td align="center" valign="top" width="33%"><a href="https://github.com/jackson177/FluxPhone"><img src="https://raw.githubusercontent.com/jackson177/FluxPhone/main/docs/icon.svg" width="58" height="58" alt="Flux Phone icon"><br><strong>Flux Phone</strong></a><br><sub>Calls, favorites and contacts</sub></td>
    <td align="center" valign="top" width="33%"><a href="https://github.com/jackson177/FluxClock"><img src="https://raw.githubusercontent.com/jackson177/FluxClock/main/docs/icon.svg" width="58" height="58" alt="Flux Clock icon"><br><strong>Flux Clock</strong></a><br><sub>Alarms, timers and world clocks</sub></td>
    <td align="center" valign="top" width="33%"><a href="https://github.com/jackson177/FluxCalendar"><img src="https://raw.githubusercontent.com/FluxAOSP/android/main/branding/calendar-icon.svg" width="58" height="58" alt="Flux Calendar icon"><br><strong>Flux Calendar</strong></a><br><sub>Schedule, events and reminders</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="33%"><a href="https://github.com/jackson177/FluxCalculator"><img src="https://raw.githubusercontent.com/jackson177/FluxCalculator/main/docs/icon.svg" width="58" height="58" alt="Flux Calculator icon"><br><strong>Flux Calculator</strong></a><br><sub>Calculate, convert and graph</sub></td>
    <td align="center" valign="top" width="33%"><a href="https://github.com/jackson177/FluxWeather"><img src="https://raw.githubusercontent.com/jackson177/FluxWeather/main/app/src/main/res/drawable-nodpi/weather_fg.png" width="58" height="58" alt="Flux Weather icon"><br><strong>Flux Weather</strong></a><br><sub>Daily and hourly forecasts</sub></td>
    <td align="center" valign="top" width="33%"><a href="https://github.com/jackson177/FluxNotes"><img src="https://raw.githubusercontent.com/jackson177/FluxNotes/main/docs/icon.svg" width="58" height="58" alt="Flux Notes icon"><br><strong>Flux Notes</strong></a><br><sub>Notes, lists and recordings</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="33%"><a href="https://github.com/jackson177/FluxFiles"><img src="https://raw.githubusercontent.com/jackson177/FluxFiles/main/docs/icon.svg" width="58" height="58" alt="Flux Files icon"><br><strong>Flux Files</strong></a><br><sub>Explore and organize files</sub></td>
    <td align="center" valign="top" width="33%"><a href="https://github.com/jackson177/FluxGallery"><img src="https://raw.githubusercontent.com/jackson177/FluxGallery/main/docs/icon.svg" width="58" height="58" alt="Flux Gallery icon"><br><strong>Flux Gallery</strong></a><br><sub>Photos, albums and editing</sub></td>
    <td align="center" valign="top" width="33%"><a href="https://github.com/jackson177/FluxBrowser"><img src="https://raw.githubusercontent.com/jackson177/FluxBrowser/main/docs/browser-icon.svg" width="58" height="58" alt="Flux Browser icon"><br><strong>Flux Browser</strong></a><br><sub>Tabs, bookmarks and Web</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="33%"><a href="https://github.com/jackson177/FluxDocs"><img src="https://raw.githubusercontent.com/jackson177/FluxDocs/main/docs/icon.svg" width="58" height="58" alt="Flux Docs icon"><br><strong>Flux Docs</strong></a><br><sub>Scanner, PDF and EPUB reading</sub></td>
    <td align="center" valign="top" width="33%"><a href="https://github.com/jackson177/FluxBudget"><img src="https://raw.githubusercontent.com/jackson177/FluxBudget/main/docs/icon.svg" width="58" height="58" alt="Flux Budget icon"><br><strong>Flux Budget</strong></a><br><sub>Wallets, bills and savings</sub></td>
    <td align="center" valign="top" width="33%"><a href="https://github.com/jackson177/FluxPlay"><img src="https://raw.githubusercontent.com/jackson177/FluxPlay/main/docs/icon.png" width="58" height="58" alt="Flux Play icon"><br><strong>Flux Play</strong></a><br><sub>Game library and playtime</sub></td>
  </tr>
</table>

Optional large engine downloads for Flux Browser and Flux Docs will remain separate. FluxCallsBridge is an optional LSPosed module and will not be preinstalled as a normal system application.

### Integration principles

- Verify each APK's exact release, hash, signing certificate, package identity, ABI and compatibility with the source build system.
- Keep standalone applications as ordinary product apps initially instead of granting blanket system privileges.
- Retain essential upstream providers and communication apps until replacement roles, emergency calling and storage access have been tested.
- Keep individual app release histories, source projects and upstream third-party notices intact.

See [Flux vendor integration](https://github.com/FluxAOSP/vendor_flux) for release pins, tooling, and the compatibility audit.

## Platform foundation

| Component | Initial approach |
|---|---|
| ROM base | Lunaris AOSP Android 16 QPR2 (`16.2`) |
| Device | OnePlus 12 / waffle, Snapdragon 8 Gen 3 |
| Kernel and vendor | Lunaris-specific waffle/common/kernel/vendor commits located; pending build and firmware validation |
| System UI and launcher | Preserve upstream behavior, then apply Flux-specific identity |
| Preinstalled apps | Reuse existing production-signed Flux apps |
| Updates | Plan signed OTA infrastructure after a bootable baseline |
| Security | Preserve upstream security mechanisms; no test-key release or disabled verification claims |

The ROM is intended to remain a maintainable derivative. Upstream projects are referenced as a coherent manifest; only modified components need Flux-maintained forks. Each verified full checkout will get a resolved source snapshot so future updates can be reviewed deliberately.

## Development

<p align="center"><img src="branding/roadmap.svg" width="100%" alt="Development roadmap from identity to release"></p>

| Milestone | Status |
|---|---|
| Organization, logo and documentation | Complete |
| Initial Lunaris-compatible source manifest | XML and unique project paths validated |
| Flux APK import preparation | 11 of 12 passed; Gallery requires native packaging adjustment |
| Complete waffle device/common/kernel/vendor configuration | [15 source references pinned](docs/waffle-lunaris-source-review.md); 171 private camera inputs extracted and verified, licensing/signing/patch review pending |
| First bootable build | Pending |
| Hardware, battery, cameras, audio, calls and encryption tests | Pending |
| Signed install, upgrade, and OTA validation | Pending |

**No flashable ROM is available.** Do not flash development artifacts. Firmware compatibility (including anti-rollback), device startup, encryption and essential hardware must be verified first.

## Source initialization

The current manifest is based on the [Lunaris 16.2 snapshot at commit 17f1ba1](https://github.com/Lunaris-AOSP/android/commit/17f1ba1e95c95afab6a2b2482b3f917b9ecc2c91) with a separate Flux vendor snippet. See [upstream lineage](UPSTREAM.md) for details.

On an x86_64 Linux host with [AOSP prerequisites](https://source.android.com/docs/setup/start/requirements) and sufficient RAM/storage:

```sh
mkdir -p ~/fluxaosp && cd ~/fluxaosp
repo init -u https://github.com/FluxAOSP/android -b main --git-lfs
repo sync -c -j4 --fail-fast
```

The manifest is a generic source baseline, not a validated waffle build target. The maintainer's [Lunaris-specific waffle source candidate](docs/waffle-lunaris-source-review.md) is recorded separately with exact commits. Before compiling the device ROM:

1. Review compatible device, common, kernel and vendor trees.
2. Resolve and pin the actual synced project revisions.
3. Validate the signed app integration.
4. Compile an internal build and test on a supported device.

## Repositories

| Repository | Purpose |
|---|---|
| [FluxAOSP/android](https://github.com/FluxAOSP/android) | ROM manifests, project documentation and branding |
| [FluxAOSP/vendor_flux](https://github.com/FluxAOSP/vendor_flux) | Application integration, release pins and validation tooling |
| [Flux app ecosystem](https://github.com/jackson177) | Individual source projects and signed app releases |

## Credits

FluxAOSP is an independent project, not an official Lunaris release.

- [Lunaris AOSP](https://github.com/Lunaris-AOSP) — ROM foundation and customization.
- [LineageOS](https://github.com/LineageOS) — platform and device foundations.
- [Android Open Source Project](https://source.android.com/) — Android.
- [jackson177](https://github.com/jackson177) — Flux application ecosystem.

All respective upstream licenses, histories and notices apply. Device-specific credits and redistribution review will be added when the device source and components are selected.

<p align="center"><img src="branding/logo.svg" width="64" alt="FluxAOSP logo"><br><strong>Built around the Flux experience.</strong><br><sub>Familiar Android. A Flux touch.</sub></p>
