<p align="center"><img src="images/icon.png" width="112" alt="MadNotch icon"></p>

<h1 align="center">MadNotch</h1>

<p align="center"><b>An iPhone-style notch for Windows 10 and 11, built in Rust.</b><br>Now playing, synced lyrics, alarms, clock, and weather at the top of your screen.</p>

<p align="center">
  <a href="https://github.com/madriztra/MadNotch/releases/latest"><img src="https://img.shields.io/github/v/release/madriztra/MadNotch?color=101014&label=version" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-4a4e58" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/installer-1.6%20MB-4a4e58" alt="Installer size 1.6 MB">
</p>

<p align="center">
  <a href="https://github.com/madriztra/MadNotch/releases/latest/download/MadNotch-Setup.exe"><b>Download for Windows</b></a>
  &nbsp;·&nbsp; <a href="#features">Features</a>
  &nbsp;·&nbsp; <a href="#privacy">Privacy</a>
  &nbsp;·&nbsp; <a href="https://github.com/madriztra/MadNotch-Source">Source</a>
  &nbsp;·&nbsp; <a href="README.id.md">Bahasa Indonesia</a>
</p>

![MadNotch, an iPhone-style notch for Windows with a music player, clock, and weather](images/social.png)

**MadNotch is a free notch app for Windows.** It sits at the top center of your screen in one transparent color. Hover over it and it opens into a small panel with your music, lyrics, alarms, and weather.

![The MadNotch notch showing a lyric line, weather, and the time](images/notch.png)

## Features

| | |
| --- | --- |
| **Now playing** | Shows the song, artist, and cover from Spotify, YouTube in your browser, and other apps that use Windows media controls. |
| **Player controls** | Play, pause, next, previous, and seek. You can also open several audio files from your computer and shuffle or repeat them. |
| **Volume** | Scroll over the notch to change the Windows volume. |
| **Synced lyrics** | Lyrics follow the song and slide up line by line in the notch. Click a line to jump to it. |
| **Alarms** | Daily alarms with names, on/off switches, and a 5-minute snooze. |
| **Weather and location** | Current weather and a 5-day forecast for your GPS location, or for a city you choose. |
| **Customize** | Color, opacity, corners, size, width, position, and animations. |
| **Tray icon** | Open the panel, hide the notch, change language, or quit. |
| **Automatic updates** | New versions install by themselves while the notch is idle. You can turn this off. |
| **Six languages** | English, Bahasa Indonesia, فارسی, Türkçe, Azərbaycanca, and Русский, in the app, tray menu, and installer. |

## Screenshots

<table>
  <tr>
    <td><img src="images/player.png" alt="MadNotch music player for Windows"></td>
    <td><img src="images/lyrics.png" alt="Synced song lyrics in MadNotch"></td>
  </tr>
  <tr>
    <td><img src="images/alarm.png" alt="Alarm list in MadNotch"></td>
    <td><img src="images/weather.png" alt="Weather forecast in MadNotch"></td>
  </tr>
  <tr>
    <td><img src="images/customize.png" alt="MadNotch customize settings"></td>
    <td><img src="images/indonesian.png" alt="MadNotch in Bahasa Indonesia"></td>
  </tr>
  <tr>
    <td><img src="images/russian.png" alt="MadNotch weather panel in Russian"></td>
    <td><img src="images/persian.png" alt="MadNotch music player in Persian"></td>
  </tr>
</table>

The song, lyrics, and alarms in these screenshots are samples.

## Install

1. Download **MadNotch-Setup.exe** from the [latest release](https://github.com/madriztra/MadNotch/releases/latest).
2. Open it, choose your language, and select **Install**. No administrator rights are needed.
3. Move your mouse to the top center of the screen.

![MadNotch installer for Windows](images/installer.png)

MadNotch is not code-signed yet, so Windows SmartScreen may show a warning. Compare the file's SHA-256 with the one on the release page before choosing **More info → Run anyway**.

**Requirements:** 64-bit Windows 10 or 11 and the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/), which Windows 11 includes.

### Updates

From version 1.1.0, MadNotch looks for a new release on GitHub shortly after it starts and every 6 hours. It checks the installer's SHA-256 before installing, then reopens by itself. To stop this, turn off **Customize → Automatic updates**.

Version 1.0.0 cannot update itself, so install 1.1.0 or later once by hand.

### Silent install

```powershell
Start-Process .\MadNotch-Setup.exe /S -Wait
```

### Remove

Open **Settings → Apps → Installed apps** in Windows and remove MadNotch.

## How to use

| Action | Result |
| --- | --- |
| Hover over or click the notch | Open the panel |
| Scroll over the notch | Change the Windows volume |
| Right-click the notch | Open **Customize** |
| Click the tray icon | Open the panel |
| Right-click the tray icon | Hide the notch, change language, or quit |

## Privacy

MadNotch has no account, ads, or server of its own. Settings and alarms stay on your computer. It contacts these services to work:

| Service | What is sent | Why |
| --- | --- | --- |
| [LRCLIB](https://lrclib.net) | Song title and artist | Find lyrics |
| [Open-Meteo](https://open-meteo.com) | Coordinates, or the city you type | Weather |
| [BigDataCloud](https://www.bigdatacloud.com) | Coordinates | Place name, or an estimate when GPS is off |
| [GitHub](https://github.com) | A request for the latest release, with no personal data added | Automatic updates |

To avoid using GPS, type a city in **Customize → City**.

## FAQ

**Is MadNotch free?**
Yes.

**Does it work with Spotify and YouTube?**
Yes. It reads the song from Windows media controls, which Spotify and the major browsers use.

**Why are there no lyrics for my song?**
Lyrics come from LRCLIB, a community database. Some songs are missing, and some have lyrics without timing.

**Can I quit it completely?**
Yes. Right-click the tray icon and choose **Quit MadNotch**.

**Is it open source?**
Yes, under the MIT license. The code is in [MadNotch-Source](https://github.com/madriztra/MadNotch-Source). This repository holds the releases, documentation, and issue tracker.

## Contributors

Thank you to the people who helped make MadNotch better:

<table>
  <tr>
    <td align="center"><a href="https://github.com/Vahid2585"><img src="https://github.com/Vahid2585.png?size=96" width="64" alt="Vahid2585"><br><b>Vahid2585</b></a></td>
    <td>Persian, Turkish, and Azerbaijani, multi-file playback, shuffle, repeat, mouse wheel volume, and the build workflow</td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/Voinorovskii"><img src="https://github.com/Voinorovskii.png?size=96" width="64" alt="Voinorovskii"><br><b>Voinorovskii</b></a></td>
    <td>Proposed Russian language support</td>
  </tr>
</table>

## Feedback

Found a problem or have an idea? [Open an issue](https://github.com/madriztra/MadNotch/issues/new). If you like MadNotch, a star helps other people find it.

---

© 2026 madriztra. MadNotch is not affiliated with Apple, Spotify, or Google.
