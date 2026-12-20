<div align="center">

<img src="docs/icons/logo.png" alt="PurePCM Logo" width="84" height="84">

# PurePCM

### Hi-res audio, your way. Bit-perfect playback, studio-grade EQ, and a community built right in.

[![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)](https://github.com/PurePCM/PurePCM/releases/latest)
[![Latest Release](https://img.shields.io/github/v/release/PurePCM/PurePCM?label=release&color=8A5CF6)](https://github.com/PurePCM/PurePCM/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/PurePCM/PurePCM/total?color=22C55E)](https://github.com/PurePCM/PurePCM/releases)
[![Audio](https://img.shields.io/badge/audio-FLAC%20%7C%20WAV%20%7C%2024--bit-0EA5E9)](#features)
[![Addons](https://img.shields.io/badge/addons-open%20protocol-06B6D4)](docs/addon-protocol.md)
[![Issues](https://img.shields.io/github/issues/PurePCM/PurePCM?color=EF4444)](https://github.com/PurePCM/PurePCM/issues)
[![License](https://img.shields.io/badge/license-proprietary-lightgrey)](LICENSE)

[Download](https://github.com/PurePCM/PurePCM/releases/latest) · [Preview](#preview) · [Screenshots](#screenshots) · [Features](#features) · [Community](#built-in-community) · [Addons](#addons) · [Report a Bug](https://github.com/PurePCM/PurePCM/issues/new/choose)

</div>

<p align="center">
  <sub>This repository hosts official APK releases, documentation, and feedback. The app's source code is currently private.</sub>
</p>

---

## <img src="docs/icons/video.svg" width="26" height="26" align="absmiddle">&nbsp; Preview

<p align="center">
  <a href="https://github.com/PurePCM/PurePCM/blob/main/docs/media/purepcm-promo.mp4">
    <img src="docs/media/purepcm-promo.gif" alt="PurePCM Intro Promo (click to watch with sound)" width="100%">
  </a>
</p>

<p align="center">
  <sub>Click the preview above to watch the full HD video with sound (<a href="https://github.com/PurePCM/PurePCM/blob/main/docs/media/purepcm-promo.mp4">purepcm-promo.mp4</a>).</sub>
</p>

---

## <img src="docs/icons/screenshots.svg" width="26" height="26" align="absmiddle">&nbsp; Screenshots

<p align="center">
  <img src="docs/images/screenshots.png" alt="PurePCM Screenshots: Home, Community, Now Playing, Audio Outputs, and Equalizer" width="100%">
</p>

<p align="center">
  <sub>Home · Community · Now Playing · Audio Outputs · Equalizer</sub>
</p>

---

## <img src="docs/icons/features.svg" width="26" height="26" align="absmiddle">&nbsp; Features

Most music apps squeeze your audio through a one-size-fits-all pipeline. **PurePCM** is built for people who actually *listen*: it respects your files, talks directly to your DAC, lets you shape the sound, and keeps a living community of music lovers one tap away.

<table>
  <tr>
    <td width="50%" valign="top">
      <p><img src="docs/icons/audio.svg" width="32" height="32"></p>
      <h4>Hi-Res Audio Engine</h4>
      <p>Lossless playback for FLAC, WAV and more up to hi-res sample rates and bit depths. Choose per-category audio drivers (including AAudio and USB Exclusive DAC output) with smart remembered profiles for Speaker, Wired, Bluetooth and USB DACs, instant seeking, and live signal info right on the player.</p>
    </td>
    <td width="50%" valign="top">
      <p><img src="docs/icons/eq.svg" width="32" height="32"></p>
      <h4>Studio-Grade Equalizer</h4>
      <p>Switch between a 10-band Graphic EQ and Parametric EQ with a live 20 Hz to 20 kHz frequency-response graph, Preamp Gain, Auto-Preamp anti-clipping, instant A/B comparison, and quick preset switching without leaving the track you are playing.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><img src="docs/icons/player.svg" width="32" height="32"></p>
      <h4>Player Experience</h4>
      <p>A full-screen waveform seekbar, album-art-aware dynamic colors that adapt the whole interface to your cover, lock screen and notification controls, a persistent mini player, sleep timer, multi-source quality switching, and deep appearance customization.</p>
    </td>
    <td width="50%" valign="top">
      <p><img src="docs/icons/library.svg" width="32" height="32"></p>
      <h4>Your Library</h4>
      <p>One-tap Favorites, custom playlists, offline downloads and stream caching for flights and commutes, fast cross-addon search with saved recent queries, and clean Home shelves for albums, artists, playlists and fresh lossless releases.</p>
    </td>
  </tr>
</table>

---

## <img src="docs/icons/community.svg" width="26" height="26" align="absmiddle">&nbsp; Built-in Community

PurePCM is more than a player. It is a hangout spot for audiophiles built right into the app, with nothing extra to install or sign up for.

- **Chat rooms & threads:** Talk headphones, IEMs, DACs, favorite masters, and new lossless releases.
- **Share music in chat:** Drop any track straight into a conversation so anyone can play it with one tap.
- **Listening parties:** Hang out and listen together in sync with friends.
- **Reactions, announcements & replies:** Stay in the loop and keep conversations flowing.
- **Roles & badges:** Stand out with custom colored roles and collectible badges.
- **Invites:** Bring fellow music lovers in with invite codes.
- **Community search:** Find people, rooms, and past conversations fast.
- **Push notifications:** Get pinged when friends share something good.

---

## <img src="docs/icons/addons.svg" width="26" height="26" align="absmiddle">&nbsp; Addons

PurePCM is a player first. **Music sources are addons**, small plugins you install by pasting a link:

1. Open **Home -> Plugins -> Add Plugin**
2. Paste the addon's `manifest.json` link
3. Its catalogs, search, metadata, and audio streams appear immediately

- Mix and match **multiple addons** at once, and PurePCM selects the best-quality source for your output device.
- Private addons can use **access tokens** stored securely on your device and sent only to that addon.
- If one addon goes offline, the rest keep working normally.

Want to build your own? You can even host one with static files. Read the [**Addon Developer Guide**](docs/addon-protocol.md), or check the [**Installing Addons guide**](docs/installing-addons.md) if you are just getting started.

---

## <img src="docs/icons/download.svg" width="26" height="26" align="absmiddle">&nbsp; Download & Install

1. Open the [**latest release**](https://github.com/PurePCM/PurePCM/releases/latest).
2. Download the `.apk` asset (for example `PurePCM-v1.0.0.apk`).
3. Open it on your Android device and allow *"Install unknown apps"* if prompted.

<details>
<summary>Verify your download (optional)</summary>

Each release includes a SHA-256 checksum in the release notes. To verify your file:

```bash
shasum -a 256 PurePCM-v1.0.0.apk
```
</details>

---

## <img src="docs/icons/support.svg" width="26" height="26" align="absmiddle">&nbsp; Support & Feedback

- Found a bug? [Open an issue](https://github.com/PurePCM/PurePCM/issues/new/choose)
- Have an idea or built an addon? Start a [discussion](https://github.com/PurePCM/PurePCM/discussions)
- See what changed in the [Changelog](CHANGELOG.md)

---

<div align="center">

<sub>Built for people who love music. © 2026 PurePCM. All rights reserved. See <a href="LICENSE">LICENSE</a>.</sub>

</div>
