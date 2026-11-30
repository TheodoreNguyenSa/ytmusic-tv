# Nhạc YouTube TV

YouTube Music for Android TV / Google TV: remote-first, word-by-word karaoke lyrics, no sign-in.

Made by **Toan Nguyen IT Oz** — free apps for the Vietnamese community in Australia.

![Platform](https://img.shields.io/badge/platform-Android%20TV%20%7C%20Google%20TV-green)
![Language](https://img.shields.io/badge/UI-English-blue)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

## What is it?

A native YouTube Music app built for the TV: open it, press the remote, and listen. No mouse, no touch, no sign-in. Home shelves, search, a queue you can manage, and karaoke lyrics that highlight word by word as the song plays.

YouTube Music has no standalone Android TV app — on a TV you have to open it inside the YouTube app. This one opens straight to music, is audio-only so it stays light (~100 KB) on a 2 GB box, and works entirely with DPAD + OK + BACK + media keys.

## Features

- **Home** — shelves from YouTube Music (quick picks, charts, new releases…), real cover art, no sign-in
- **Search** — on-screen QWERTY keyboard, live results; press OK on a result to play it
- **Now Playing** — cover art, title/artist, progress bar, Shuffle / Previous / Play-Pause / Next / Repeat, Up Next and Karaoke buttons
- **Word-by-word karaoke** — lyrics via LRCLIB, current word highlighted as it is sung; fullscreen karaoke view
- **Queue (Up Next)** — the track playing is labelled; remove one track or clear the whole queue
- **Favorites, History, Local Playlists** — all on-device, no account. Long-press any track for the menu: Play Now, Play Next, Add to Queue, Add to Playlist, Add to Favorites, Remove
- **Auto Radio** — when the queue ends, a similar track starts automatically
- **Sleep Timer** — 15 / 30 / 60 minutes, then playback stops
- **Three themes** — Dark, Light, Navy
- **About** — Buy Me a Coffee and website QR codes
- **Auto-update** — checks GitHub once a day for a new version and asks before downloading; or check any time from Settings → Check for updates

## Install on your TV

The app is a standard Android TV APK. Pick the easiest method:

### Option A — Downloader (AFTVnews)
1. Install **Downloader** from the Play Store (Android TV / Google TV) or Amazon Appstore (Fire TV).
2. Open Downloader and enter code **6295011** (or the APK link from the latest release below).
3. Tap **Go** to download, then **Install** (allow "Install unknown apps" for Downloader if asked).

### Option B — Send Files to TV
1. Install **Send Files to TV** on your TV and on your phone.
2. Send the APK file from your phone to the TV, then open it with a file manager and tap **Install**.

### Option C — USB
1. Copy the APK onto a USB drive (FAT32).
2. Plug it into the TV, open a file manager, tap the APK and install.

Requires Android 5.0+ (Android TV / Google TV). The app appears as **Nhạc YouTube TV** in your apps. Interface is entirely in English.

## Download

Get the APK from the latest release on the [Releases](../../releases) page.

**Latest: v1.1.4** — `NhacYouTubeTV-ToanNguyen-v1.1.4.apk`, 103,048 bytes, SHA-256 `56cd8741792c3be7d3a1715ba6172a11002552bc282c3aa102a0a5ba3c3cb7b2`, versionCode 8. Installed and verified on a real Vodafone TV box (Android TV 9).

## Changelog

### v1.1.4
- Fixed search: the first result can now be selected — pressing UP from the second result reaches the first one (before, focus vanished and the list went dead)
- NEW: Auto-update — the app checks GitHub once a day for a new version and asks before downloading; or check any time from Settings → Check for updates

### v1.1.3
- Fixed the long-press track menu: DPAD DOWN no longer escapes into the list behind the menu on Queue, History, Favorites and Playlist Detail — all menu items are now reachable, and pressing DOWN past the last item stays in the menu
- Fixed the playlist-name dialog keyboard: DOWN from the keyboard now reaches DONE without typing an extra character
- Playlist picker lists existing playlists first

### v1.1.2
- Fixed a crash opening Favorites / Queue / History / Playlist Detail (invalid `View.generateViewId()` tag keys)
- Fixed fullscreen karaoke top line being clipped under the header
- Rows in Queue / History / Favorites / Playlists now take remote focus; default focus per screen; BACK follows a parent map instead of full visit history; "Karaoke" button no longer wraps

### v1.1.1
- Same five fixes as v1.1.2, but the build crashed on Favorites (bad tag keys) — superseded by v1.1.2, do not install

### v1.1.0
- First public release: Favorites, History, Local Playlists, long-press menu, Auto Radio, Sleep Timer, fullscreen karaoke, About screen with Buy Me a Coffee + website QRs
- Verified on a real TV: playback, auto-advance, karaoke timing, playlist create/rename/delete

### v1.0.2
- Fixed Now Playing: song + artist now show, long lyric lines fit, one DOWN reaches the controls
- Not published (superseded by v1.1.x)

### v1.0.1
- First version that plays music on a real TV (v1.0.0 could not play anything)

## Honest limits

- No Google sign-in yet, so no personal library, liked songs or synced playlists (coming in v2.0)
- Uses the unofficial InnerTube API — if Google changes it, the app can break until it is updated
- No offline downloads yet
- Some songs or channels may block playback on TV

## Links

- Website: https://toannguyenitoz.pp.ua/
- Buy Me a Coffee: https://www.buymeacoffee.com/toannguyeninoz
