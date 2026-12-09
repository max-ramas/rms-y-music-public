# Changelog

All notable changes to RMS Y Music are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

0.1.0 is the first published release, on update.rms-ds.com since 2026-12-07.

## [Unreleased]

## [0.4.3] - 2026-12-09

### Changed

- When the window is closed the app now lives only in the menu bar: the Dock icon goes away, and the window (with the icon) comes back from the menu bar item. Before, the icon stayed in the Dock but clicking it did nothing.

## [0.4.2] - 2026-12-09

### Fixed

- After sleep or a few network drops the player could stop for good until restarted. Now it keeps the current track, retries while the network comes back, and takes a fresh stream link after waking.

## [0.4.1] - 2026-12-08

### Added

- The account is shown at the bottom of the sidebar: name, login and Plus subscription, with «Сменить аккаунт…» and «Выйти…».

### Fixed

- Signing in again no longer returns to the previous account by itself: the sign-in page keeps no cookies.

## [0.4.0] - 2026-12-08

### Added

- English interface. It follows the system language; «Язык / Language» in the app menu, the menu-bar menu and About switches it without a restart. Station and genre names come from the service in the same language.

## [0.3.0] - 2026-12-08

### Added

- Optionally shows the title of a new track on screen for a few seconds: under the notch, at the bottom or in a corner, as a card with the cover or as plain white outlined text like subtitles, with «song over artist» or «artist / song». Off by default; set in the «Управление» menu or the menu-bar menu.

### Fixed

- An artist listed twice by the service is shown once.

## [0.2.1] - 2026-12-07

### Added

- A new version is shown in the sidebar of the main window, above «О программе»; a click opens the update window.

## [0.2.0] - 2026-12-07

### Added

- Podcasts and audiobooks have their own section with the current catalogue and search. A book or an episode list is never shuffled.
- Playback speed for books and podcasts is in the player, the bottom panel and the menu-bar menu, with steps from 0.75 to 2.
- «Продолжить здесь»: the app offers the track you stopped on another device, from the same second.
- «Коллекция»: liked tracks, saved albums, books and podcasts, artists, playlists and disliked tracks in one section. Albums and artists can be saved with a heart on their page.
- Lyrics follow the song: the current line is highlighted and a click on a line seeks to it.
- Shuffle and repeat (list, one track) when playing from a list. The wave is not affected.
- Track lists show covers. Like and download appear under the pointer; the right-click menu adds to a playlist and opens the album or artist.
- A «Управление» menu with keys: ⌘P play and pause, ⌘→ and ⌘← next and previous, ⌘L like, ⌘↑ and ⌘↓ volume.
- Deleting a playlist or a download asks for confirmation.

### Changed

- The sidebar is shorter: artist search moved into «Поиск», and your library into «Коллекция».
- The liked list opens at once from a copy on disk and is refreshed in the background.
- History days read «Сегодня», «Вчера» or a date.
- The menu-bar menu is a mini player: cover, scrolling title and artist, previous, play, next and like.
- The add-to-playlist list highlights the row under the pointer.

### Fixed

- Lyrics did not load for any track: the request was not signed.
- A book chapter lost its speed control after the app was restarted.
- The speed menu showed 1.25× as 1.2×.
- History opens again: it uses the current listening-history request.
- The chart no longer lists the replacement copy of a track as a second entry.

## [0.1.1] - 2026-12-07

### Changed

- About has a check for updates, and its «Поддержать автора» block is centered.

### Fixed

- «Показать окно» in the menu-bar menu opens the main window again after it was closed or minimized.

## [0.1.0] - 2026-12-07

### Added

- «Моя волна»: play, pause, next, like, dislike, cover, title and artist. Media keys, Now Playing and a menu-bar menu.
- Sign in to your own Yandex Music account. The token is stored in Keychain.
- Search for tracks and albums, Liked, Disliked and your own playlists. Likes and dislikes are written to the library.
- Track lyrics, «Моя волна» settings (mood, character, language) and a wave from the current track. Upcoming tracks are shown on the wave screen.
- Sound quality: low, normal, high, lossless. The open stream plays; a protected one is skipped.
- A 10-band equalizer and presets.
- Resume at the same second after quit. The window remembers its size and position.
- Catalog: home (chart, new albums, podcasts, audiobooks, kids), stations, artists, history by day.
- Previous on the wave is a local ring of the last 30 tracks. It is kept between launches. A dislike does not enter the ring.
- Your own playlists, not cut off at 500 tracks: create, rename, delete, add, remove and reorder. The upcoming queue can be edited too.
- Download of the open stream into Application Support. A podcast or audiobook remembers its position and speed.
- Clips (an open video or a preview) and a concert card with a link to Afisha.
- A click on the cover opens the album. A click on the artist opens the artist.
- Updates from update.rms-ds.com: automatic check (can be turned off) and install on request. The release signature, checksum and Developer ID are verified.
- The menu-bar menu has «Проверить обновления…» and «О программе». Both open their own windows, even when the main window is closed.
- About: version, RMS Digital Services, email, site, copy version. At the bottom of the sidebar, a «Поддержать автора» block (Boosty and ko-fi.com), separate from About.

### Changed

- The visible name is RMS Y Music. «Моя волна» stays the station name. Earlier bundle names are gone.
- Volume is the speaker icon in the bottom-right corner. The icon follows the level: muted, no waves, one, two or three waves.
- Download and add-to-playlist are icons of the same weight above the speaker, not a wide bar in the button row.
- Changing wave settings does not cut off the current track: only the upcoming ones are replaced.
- Changing quality reloads the stream from the current position and does not send rotor feedback.

### Fixed

- The wave settings menu no longer flickers when the playback position updates.
- The heart and the thumb are filled when the track is already in the library, even if the wave did not send the mark.
- A click on a list row on macOS starts the track.
- An unavailable track says so, instead of doing nothing.
- The build is signed with Developer ID and a stable identifier, so Keychain does not ask for the token password on every build.

[Unreleased]: #
[0.4.2]: https://update.rms-ds.com/v1/rms-y-music/0.4.2/notes
[0.4.1]: https://update.rms-ds.com/v1/rms-y-music/0.4.1/notes
[0.4.0]: https://update.rms-ds.com/v1/rms-y-music/0.4.0/notes
[0.3.0]: https://update.rms-ds.com/v1/rms-y-music/0.3.0/notes
[0.2.1]: https://update.rms-ds.com/v1/rms-y-music/0.2.1/notes
[0.2.0]: https://update.rms-ds.com/v1/rms-y-music/0.2.0/notes
[0.1.1]: https://update.rms-ds.com/v1/rms-y-music/0.1.1/notes
[0.1.0]: https://update.rms-ds.com/v1/rms-y-music/0.1.0/notes
