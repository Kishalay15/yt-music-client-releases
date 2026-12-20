<p align="center">
  <img src=".github/readme/banner.png" alt="MusicLoy: a light YouTube Music player for Linux, Windows and Android" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Kishalay15/yt-music-client-releases/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/Kishalay15/yt-music-client-releases?style=flat-square&label=latest&labelColor=0E0D13&color=FCE34A"></a>
  <img alt="Linux" src="https://img.shields.io/badge/linux-.deb%20%C2%B7%20AppImage-FF7A00?style=flat-square&labelColor=0E0D13">
  <img alt="Windows" src="https://img.shields.io/badge/windows-installer%20%C2%B7%20zip-FF7A00?style=flat-square&labelColor=0E0D13">
  <img alt="Android" src="https://img.shields.io/badge/android-8%2B-FF7A00?style=flat-square&labelColor=0E0D13">
</p>

<p align="center">
  <img src=".github/readme/dialog.png" alt="Songs start in about half a second. About 60 to 100 MB of memory while playing. Lyrics, radio, sleep timer, mini player." width="100%">
</p>

MusicLoy plays your YouTube Music library, playlists and radio without a browser
open. It's small on purpose: about 60 MB of memory while playing on Linux, and
under 100 MB on Windows and Android, so it can keep playing while you work or game.

Sign in with your own YouTube account and everything you've saved is there.

<p align="center">
  <img src=".github/readme/choose.png" alt="Get MusicLoy?" width="100%">
</p>

| Your computer | Download | Size |
|---|---|---|
| Ubuntu, Linux Mint, Debian | [music-client_amd64.deb](https://github.com/Kishalay15/yt-music-client-releases/releases/latest/download/music-client_amd64.deb) | 11 MB |
| Any other Linux | [music-client-x86_64.AppImage](https://github.com/Kishalay15/yt-music-client-releases/releases/latest/download/music-client-x86_64.AppImage) | 18 MB |
| Windows (installer) | [music-client-setup.exe](https://github.com/Kishalay15/yt-music-client-releases/releases/latest/download/music-client-setup.exe) | 43 MB |
| Windows (no install) | [music-client-windows.zip](https://github.com/Kishalay15/yt-music-client-releases/releases/latest/download/music-client-windows.zip) | 58 MB |
| Android phone | [music-client-android.apk](https://github.com/Kishalay15/yt-music-client-releases/releases/latest/download/music-client-android.apk) | 7.5 MB |

The links always point at the newest version. Once installed, MusicLoy
updates itself: it tells you when a new version is out and installs it when you
say so.

### What's inside

- Search with suggestions as you type, for songs, albums and artists
- Your playlists and saved albums, and artist pages with their whole discography
- Radio that keeps going after the queue runs out, plus shuffle and repeat
- Lyrics that follow the song, where they exist
- Sleep timer, and a mini player on desktop
- Play, pause and skip from your keyboard's media keys or the phone's lock screen
- On Android, songs you've played recently are kept (up to 200 MB) so they replay without data

### Installing

**Ubuntu, Linux Mint, Debian:** open the `.deb` and choose Install, or run
`sudo apt install ./music-client_amd64.deb`.

**Other Linux:** make the AppImage runnable with `chmod +x music-client-x86_64.AppImage`, then open it.

**Windows:** run the installer. Windows may say it "protected your PC" because the
app isn't signed by a big publisher yet: choose **More info**, then **Run anyway**.

**Android:** open the `.apk` on your phone. Android asks once to allow installs
from your browser or file manager; allow it, then choose Install.

### Checking a download

Every file has a matching `.sha256` beside it on the
[release page](https://github.com/Kishalay15/yt-music-client-releases/releases/latest).
To check one on Linux, put both in the same folder and run:

```sh
sha256sum -c music-client_amd64.deb.sha256
```

On Windows, compare the `.sha256` file's text with the output of
`Get-FileHash music-client-setup.exe` in PowerShell.

### Good to know

- MusicLoy isn't made by or connected to YouTube or Google.
- Your sign-in stays on your device. On desktop it's encrypted and the key lives in your system's password store.
- Older versions are listed under [Releases](https://github.com/Kishalay15/yt-music-client-releases/releases).

<p align="center">
  <img src=".github/readme/heart.png" alt="" width="36">
</p>
