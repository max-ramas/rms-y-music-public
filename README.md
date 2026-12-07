<div align="center">

🇬🇧 <b>English</b> • 🇷🇺 <a href="README.ru.md">Русский</a>

<img src="docs/images/icon.png" width="96" height="96" alt="RMS Y Music icon">

# RMS Y Music

**A light native Yandex Music player for Mac: My Vibe («Моя волна»), the catalog, books and podcasts, without a browser shell.**

[![Release](https://img.shields.io/github/v/release/max-ramas/rms-y-music-public?color=blue)](https://github.com/max-ramas/rms-y-music-public/releases/latest)
![Platform](https://img.shields.io/badge/macOS-14%2B-lightgrey?logo=apple)
![Apple Silicon](https://img.shields.io/badge/Apple%20Silicon-native-lightgrey)
[![License](https://img.shields.io/badge/license-freeware-brightgreen)](LICENSE)

[Download](#download) • [Features](#features) • [Privacy](#privacy) • [Install](#install) • [Limits](#limits) • [License](#license) • [Support](#support-the-author)

</div>

---

> RMS Y Music is an **unofficial** client. It is not affiliated with Yandex and is not endorsed by them.
> You need your own Yandex Music account.

> This repository hosts **downloads, release notes and the license**. The source code is not published.

<p align="center">
  <img src="docs/images/wave-en.png" width="49%" alt="My Vibe: cover, controls and the upcoming tracks">
  <img src="docs/images/chart-en.png" width="49%" alt="The chart with the player bar at the bottom">
</p>

## Download

<div align="center">

[![Download for macOS](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20Download%20for%20macOS-DMG-2ea44f?style=for-the-badge&logo=apple&logoColor=white)](https://update.rms-ds.com/get/rms-y-music/dmg)

Free · Apple Silicon · macOS 14+ · about 3 MB · signed and notarized · [all releases](https://github.com/max-ramas/rms-y-music-public/releases)

</div>

The interface is in English and Russian.

## Why

The official app is heavy. This is one small Swift player: the wave can play for hours, the window behaves like an ordinary macOS app, and everything you use daily is one click away.

| | Official client 5.130.1 | RMS Y Music 0.3.0 |
|---|---|---|
| Size on disk | 327 MB | 6 MB |
| Memory while playing | about 650 MB | about 80 MB |
| CPU while playing | about 44% of one core | about 3% of one core |
| Processes | 7 | 1 |

<sub>Measured on 8 December 2026 on an M2 Pro, 16 GB, macOS 27.3, with My Vibe playing and the main window open. Memory is the sum over all processes of the app, CPU is the average over 1–2 minutes. The official client also does things this one does not, such as the animated wave screen. Your numbers may differ.</sub>

## Features

### Playing

- My Vibe with mood, character and language settings, a wave from the current track, and an editable list of what comes next.
- Like and dislike; they go into your library.
- Shuffle and repeat (list or one track) when playing from a list.
- Lyrics that follow the song: the current line is highlighted, a click on a line seeks to it.
- «Продолжить здесь»: pick up the track you stopped on another device, from the same second.
- After you quit, the app resumes the same track at the same second.

### Books and podcasts

- Their own section with picks and search.
- Speed from 0.75× to 2×, and each chapter or episode remembers its position.
- A book or a list of episodes is never shuffled.

### Library and catalog

- «Коллекция»: liked tracks, saved albums, books, podcasts and artists, your playlists and the saved ones, disliked tracks.
- Your playlists: create, rename, delete, add, remove and reorder.
- Search for tracks, albums and artists; stations and genres; chart and new albums; history by day; clips and concerts.
- Covers in lists; like, download and a right-click menu on any track.
- Downloads for offline listening inside the app.

### Sound

- Quality from low to lossless. Only open streams play: when there is no open lossless file, the best mp3 plays.
- A 10-band equalizer with presets.

### On the Mac

- A mini player in the menu bar.
- The signed-in account at the bottom of the sidebar, with switching and sign out.
- English and Russian interface: follows the system language, or choose it in the app menu, the menu-bar menu or About.
- Optionally, the title of a new track on screen: under the notch, at the bottom or in a corner, as a card or as outlined text like subtitles. Off by default.
- Media keys and Now Playing. In the app: ⌘P play and pause, ⌘→ and ⌘← next and previous, ⌘L like, ⌘↑ and ⌘↓ volume.
- Updates install from the app; the release signature, checksum and Developer ID are verified first.

## Privacy

> **RMS does not collect your data.** The app has no telemetry, no analytics and no registration with us, and we do not number installations.

- The account token is kept in your Mac’s Keychain.
- Downloads, the playback position, settings and a copy of your liked list (so that it opens at once) stay on your Mac. Signing out erases the playback memory and that copy; downloaded files stay.
- The app talks to **Yandex** services\*: sign-in, the music API, covers and streams, clips, and the sync service that tells it what you listened to on another device.
- The only request to RMS is the update check at `update.rms-ds.com`. It carries no identifiers (like any web request, it arrives from your IP address) and can be turned off.

## Install

1. Open the DMG and drag **RMS Y Music** to Applications.
2. Start it and sign in to your Yandex account.

## Limits

- What your account cannot play, the player does not unlock.
- Protected streams are neither played nor downloaded.
- Yandex may change its service at any time, and some part of the app may stop working until it is updated.
- Intel Macs are not supported.

## License

Free to use. The app and its materials are proprietary: do not modify, decompile, redistribute or reuse them. Full text: [LICENSE](LICENSE).

## Support the author

[![Boosty](https://img.shields.io/badge/Boosty-support-F15F2C)](https://boosty.to/rmsds/donate)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/maxramas)

Bugs and ideas: [Issues](https://github.com/max-ramas/rms-y-music-public/issues) or support@rms-ds.com.

---

\* These requests go from your Mac straight to Yandex under your own account; RMS takes no part in them.

<div align="center">
<sub>Built by <a href="https://ramzaeff.com">Maksim Ramzaev</a> · <a href="https://rms-ds.com">RMS Digital Services</a></sub>
</div>
