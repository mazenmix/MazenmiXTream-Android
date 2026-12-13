# MX TV v3.9.5

<p align="center">
  <a href="https://github.com/mazenmix/MazenmiXTream-Android/releases/download/MazenmiXTream-v1.1.6/MXTV.3.9.5.apk">
    <img src="https://img.shields.io/badge/Download-MX_TV_v3.9.5-8A2BE2?style=for-the-badge&logo=android&logoColor=white" alt="Download MX TV v3.9.5 APK">
  </a>
</p>

<p align="center">
  IPTV player for Android phones, tablets, Android TV, and Google TV.
</p>

## What’s new in v3.9.5

- **Direct launch on every supported device.** MX TV opens straight to the main screen without displaying the logo intro.
- **Xtream Codes opens first.** Playlist Manager defaults to the Xtream Codes tab. M3U and M3U8 playlists are available in the M3U tab.
- **Responsive interface.** The layout adapts to phones, tablets, and TVs, with touch controls on mobile and D-pad navigation on TV.

## Features

### Playlists and browsing

- Manage multiple Xtream Codes and M3U/M3U8 playlists.
- Browse live TV, movies, series, seasons, and episodes from your own provider.
- Search by title, browse categories, and save favorites.
- View Xtream account details and current-program information when the provider supplies it.
- Load large catalogs incrementally and cache catalog data locally for subsequent visits.

### Playback and controls

- Native Android Media3 playback for HLS, MPEG-TS, and progressive video.
- Landscape TV layout with separate panes for categories, channels, and live preview.
- Select a channel to preview it, then select it again to open fullscreen.
- Fullscreen controls for play/pause, seeking, aspect ratio, favorites, volume, and screen lock.
- Touch gestures for volume, brightness, seeking, and live channel switching.
- TV remote support for D-pad navigation and Channel Up/Down.

### Subtitles and parental controls

- Embedded subtitle tracks and external VTT or SRT subtitles.
- Arabic and English subtitle language preferences.
- Optional OpenSubtitles lookup using your own API key.
- Adult-content filter enabled by default, with an optional four-digit parental PIN.

## Installation

1. Download **MXTV.3.9.5.apk** using the button above.
2. Open the APK on your Android device and follow the installation prompts.
3. Open **MX TV**, then add your provider details in **Playlist Manager**.

**Coming from MazenmiXTream v1.1.6?** Android installs MX TV v3.9.5 as a separate app. Keep a backup of your playlist details so you can add them to MX TV.

## Build from source

Check out the source revision for the version you want to build. The project requires Node.js 18+ and Java 17+.

```bash
npm install
npm run build
```

The build writes the APK to `dist/app.apk`.

## Privacy and content

Playlist credentials, settings, favorites, and parental controls are stored locally on your Android device. MX TV includes no advertising or analytics SDK.

MX TV is a media player. Channels, playlists, subscriptions, and streaming accounts are supplied by the user through an authorized service.
