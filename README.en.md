# J@IPTV

[Castellano](README.md) · **English** · [Català](README.ca.md)

IPTV player for **Android** (phone, tablet, Android TV and Fire TV) and **Windows**.
The app **does not include any content**: each user enters the details of their own playlist (Xtream Codes or M3U).

## Download

👉 **[Latest version](../../releases/latest)**

- **Android**: the `.apk` file (works on phones, tablets and TVs).
- **Windows**: the `-Windows.exe` file.

## Installing on Android

1. Download the `.apk` on your phone or tablet and open it.
2. The first time, Android will ask you to allow installing apps from your browser (or file manager): turn it on and go back.
3. If a **Play Protect** warning appears ("unknown app"), tap **More details → Install anyway**.
   It appears because the app is not on Google Play, not because there is anything wrong with it.

**Android TV and Fire TV**: install an app for downloading files (for example *Downloader*), allow it to install apps
and enter the link to the latest version. **Android 7.0 or later** is required (on Fire TV, Fire OS 6 or later).

## Installing on Windows

1. First install **[VLC 64-bit](https://www.videolan.org/vlc/)** (free): it is what plays the video.
2. Download the `-Windows.exe` file and open it. It does not need administrator rights.
3. If Windows shows the **SmartScreen** warning, click **More info → Run anyway**
   (it appears because the installer is not signed).

## Updates

The app checks by itself, at most once a day, whether there is a new version. If there is, it shows what's new and you can
**Update**, leave it for **Later** or **Skip this version**. **Nothing is lost** when updating (playlists, favorites,
settings, PIN…). You can also check manually in *Settings → Diagnostics and version → Check for updates*.

## What it does

- **Playlists**: Xtream Codes or M3U/M3U8; they are saved on the device, so the app opens instantly and updates itself every day.
- **Live TV** with groups, logos, current programme, search, **Favorites** in your own order, **Recent**,
  sorting and hiding groups and channels, preview in landscape, channel list over the video, previous channel,
  channel number, audio and subtitles, and automatic reconnection.
- Hour-by-hour **TV guide** for all channels, with programme search and a time-slot filter.
- **Movies and Series** with posters, details, Favorites, Recent, **Continue watching** and next episode.
- **Parental control** with a PIN to lock groups, channels, movies or series.
- Works with touch, the **TV remote**, mouse and keyboard (on Windows).
- In **Spanish, English and Catalan**.

## Privacy

- Your playlist details (server, username and password), favorites and settings **are stored only on the device**.
  The app has no ads, no accounts of its own and sends no statistics.
- The app only connects to your playlist's server and, to find out whether there are new versions, downloads the
  `version.json` file from this repository. That check **does not send any personal data** (GitHub, like any website, sees the IP address).
- The parental control PIN is not stored: only a hash used to check it.
