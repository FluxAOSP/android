<p align="center">
  <img src="branding/hero.svg" alt="FluxAOSP — Familiar Android. A Flux touch." width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-16%20QPR2-A54438?style=flat-square&logo=android&logoColor=white" alt="Android 16 QPR2">
  <img src="https://img.shields.io/badge/Base-Lunaris%20AOSP-C56B59?style=flat-square" alt="Lunaris AOSP base">
  <img src="https://img.shields.io/badge/Target-OnePlus%2012%20%7C%20waffle-A54438?style=flat-square" alt="OnePlus 12">
  <img src="https://img.shields.io/badge/Status-In%20development-B87665?style=flat-square" alt="In development">
</p>

<p align="center">
  <a href="#vision">Vision</a> · <a href="#flux-apps">Flux apps</a> · <a href="#development">Development</a> · <a href="#credits">Credits</a>
</p>

## Vision

FluxAOSP is an independent Android ROM project based on Lunaris AOSP. Our goal is a familiar, customizable Android experience with the cohesive look and feel of the Flux app family.

<table>
  <tr>
    <td width="33%" valign="top"><strong>Expressive</strong><br><sub>Material 3 Expressive design, dynamic colors, connected cards and consistent motion.</sub></td>
    <td width="33%" valign="top"><strong>Connected</strong><br><sub>A coordinated suite of everyday Flux apps, designed to work together.</sub></td>
    <td width="33%" valign="top"><strong>Familiar</strong><br><sub>The Lunaris foundation, with deliberate Flux-specific additions rather than unnecessary changes.</sub></td>
  </tr>
</table>

## Flux apps

The initial integration is planned around the existing signed standalone apps. Individual app projects and their releases remain available separately.

<table>
<tr><td width="33%"><a href="https://github.com/jackson177/FluxPhone"><strong>Flux Phone</strong></a><br><sub>Calls and contacts</sub></td><td width="33%"><a href="https://github.com/jackson177/FluxClock"><strong>Flux Clock</strong></a><br><sub>Alarms and timers</sub></td><td width="33%"><a href="https://github.com/jackson177/FluxCalendar"><strong>Flux Calendar</strong></a><br><sub>Schedule and events</sub></td></tr>
<tr><td><a href="https://github.com/jackson177/FluxCalculator"><strong>Flux Calculator</strong></a><br><sub>Calculations and conversion</sub></td><td><a href="https://github.com/jackson177/FluxWeather"><strong>Flux Weather</strong></a><br><sub>Weather and forecasts</sub></td><td><a href="https://github.com/jackson177/FluxNotes"><strong>Flux Notes</strong></a><br><sub>Notes and checklists</sub></td></tr>
<tr><td><a href="https://github.com/jackson177/FluxFiles"><strong>Flux Files</strong></a><br><sub>Manage local files</sub></td><td><a href="https://github.com/jackson177/FluxGallery"><strong>Flux Gallery</strong></a><br><sub>Photos and memories</sub></td><td><a href="https://github.com/jackson177/FluxBrowser"><strong>Flux Browser</strong></a><br><sub>Browse the web</sub></td></tr>
<tr><td><a href="https://github.com/jackson177/FluxDocs"><strong>Flux Docs</strong></a><br><sub>Scan and read documents</sub></td><td><a href="https://github.com/jackson177/FluxBudget"><strong>Flux Budget</strong></a><br><sub>Manage finances</sub></td><td><a href="https://github.com/jackson177/FluxPlay"><strong>Flux Play</strong></a><br><sub>Games and playtime</sub></td></tr>
</table>

## Development

**Status: pre-alpha source preparation.** The initial manifest is ready for source checkout validation; there is no flashable ROM yet.

| Milestone | State |
|---|---|
| Project identity and repositories | Complete |
| Lunaris-compatible source manifest | Initial manifest validated |
| Waffle device, kernel and vendor configuration | Pending |
| Flux preinstalled apps and default roles | APK audit underway |
| Device smoke testing, secure signing and OTA | Planned |

The build will use upstream-compatible revisions, with Flux changes maintained in separate repositories. The primary device target is the OnePlus 12 (waffle). The initial baseline is Lunaris Android 16 QPR2, subject to validation against the device trees.

- [ROM manifests](https://github.com/FluxAOSP/android)
- [Flux vendor integration](https://github.com/FluxAOSP/vendor_flux)

**Do not flash development artifacts.** Firmware compatibility, device boot, encryption, calling, camera and update behavior must be verified before any public ROM release.

## Credits

FluxAOSP is an independent project. It is not an official Lunaris release.

- [Lunaris AOSP](https://github.com/Lunaris-AOSP) — ROM foundation
- [LineageOS](https://github.com/LineageOS) — Android device and platform foundations
- [Android Open Source Project](https://source.android.com/) — Android
- [Flux apps by jackson177](https://github.com/jackson177) — application ecosystem

Upstream source licenses and notices remain applicable to their respective components. Attribution for device-specific work will be added once the device source is selected.

<p align="center"><img src="branding/logo.svg" width="48" alt="FluxAOSP logo"><br><sub>Built around the Flux experience.</sub></p>

## Source initialization

The manifest is based on [Lunaris 16.2 at commit 17f1ba1](https://github.com/Lunaris-AOSP/android/commit/17f1ba1e95c95afab6a2b2482b3f917b9ecc2c91). The original upstream project definitions and revisions are preserved, with an explicit GitHub remote and a separate `snippets/flux.xml` for the Flux additions. The manifest set passes XML parsing and a unique checkout-path check. It has **not** been fully synced or compiled yet; its branch-based upstream projects must be resolved and pinned from the first coherent verified checkout.

On a suitable x86_64 Linux host with [AOSP prerequisites](https://source.android.com/docs/setup/start/requirements) and sufficient storage:

```sh
mkdir -p ~/fluxaosp && cd ~/fluxaosp
repo init -u https://github.com/FluxAOSP/android -b main --git-lfs
repo sync -c -j4 --fail-fast
```

This is a generic source baseline. Do not start a waffle build until the correct device, common, kernel, vendor and firmware configuration has been reviewed. ROM output, signed update packages, and OTA infrastructure are not ready.
