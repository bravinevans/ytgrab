# ytgrab

A lightweight desktop app for downloading YouTube videos, playlists, and auto-generated mixes with `yt-dlp`. Built with Python and PyQt6 for Arch and Arch-based Linux distros.

![ytgrab screenshot](assets/screenshot.png?v=2)

## What It Does
- **Batch queue:** Paste one link or twenty (one per line). `ytgrab` works through them in order and tracks both overall queue progress and individual track percentages.
- **Smart link handling:** Automatically tells standard playlists, single videos, and `RD` YouTube Mixes apart. For `RD` mixes, it rewrites the broken `/playlist?list=RD...` URL into the `/watch?v=...&list=RD...` format YouTube actually serves.
- **Clean audio extraction:** Downloads only the audio stream when you pick MP3, M4A, or FLAC—no leftover `.webp` thumbnails cluttering your music folders unless you explicitly turn cover art on.
- **Fewer 403 blocks:** Spaces out requests during bulk pulls, keeps a local archive of finished tracks so interrupted runs pick up where they left off, and lets you pass cookies from Brave, Firefox, Chromium, Chrome, Vivaldi, or Edge.

## Architecture

```mermaid
flowchart TD
    A[User Input & Platform Selector] --> B[classify_url Router]
    B -->|YouTube| C1[Single / Playlist / RD Auto-Mix Rewrite]
    B -->|Social Video: IG / X / FB / TikTok / Reddit| C2[Auto-MP4 Preset + IG Auto-Cookies]
    B -->|Audio: SoundCloud / Bandcamp| C3[Auto-MP3 V0 Preset]

    C1 & C2 & C3 --> D[Flag Assembler]
    D --> E[-N 4 Parallel Chunks + -P temp:/tmp/ytgrab]
    E --> F[QProcess: Async yt-dlp + FFmpeg Muxing]
    F --> G[Atomic Move to Output Folder & Scratch Sweep]
```

## Installation

### Build and install with `makepkg` (Recommended)
Clone the repo and let `makepkg` pull the dependencies (`python-pyqt6`, `yt-dlp`, and `ffmpeg`) and register the desktop launcher:

```bash
git clone https://github.com/bravinevans/ytgrab.git
cd ytgrab
makepkg -si
```

Once installed, open **ytgrab** from your application menu or run `ytgrab` in any terminal.

### Run without installing
If you already have `python-pyqt6`, `yt-dlp`, and `ffmpeg` installed, you can run the script directly:

```bash
sudo pacman -S --needed python-pyqt6 yt-dlp ffmpeg
git clone https://github.com/bravinevans/ytgrab.git
cd ytgrab
python3 ytgrab.py
```

## Updating & Uninstalling
To update later, pull the latest commits and rebuild:

```bash
cd ytgrab
git pull
makepkg -si
```

Remove `ytgrab` anytime via `pacman`:

```bash
sudo pacman -Rns ytgrab
```

Download history is stored in `~/.local/share/ytgrab/archive.txt`. Delete that file if you want to re-download tracks you already grabbed earlier.

## Documentation & Engineering Report

A consolidated technical engineering, release, and optimization report covering system architecture, execution pipeline, incident resolutions, and post-release evaluations is available directly in the repository:

- **[ytgrab_Engineering_and_Release_Report.docx](./ytgrab_Engineering_and_Release_Report.docx)** — Full architectural breakdown, root-cause incident log, and v1.0.0+ optimization review.

## Multi-Platform & Smart Format Behavior

- **Platform Selector & Auto-Detect:** Defaults to **YouTube** while automatically detecting links from **Instagram**, **X / Twitter**, **Facebook**, **TikTok**, **Reddit**, **SoundCloud**, **Bandcamp**, **Twitch**, and **Vimeo**.
- **Smart Format Auto-Switch:** Selecting or pasting video-first social links automatically switches output to **MP4 (1080p Video)**, while audio platforms (**SoundCloud**, **Bandcamp**) and **YouTube** default to **MP3 (Best V0 Audio)**.
- **Scratch Isolation & Speed:** Downloads run with `-N 4` parallel fragments and `-P temp:/tmp/ytgrab` so temporary thumbnails and `.part` files never clutter your destination folder.
