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
    A[User Input: Batch URLs in PyQt6 GUI] --> B[parse_youtube_url]
    B -->|Single Video| C1[--no-playlist]
    B -->|Standard Playlist PL...| C2[--yes-playlist --playlist-end N]
    B -->|Auto-Mix RD...| C3[Rewrite to /watch?v=seed&list=RD...]

    C1 & C2 & C3 --> D[Flag Assembler]
    D --> E{Extraction Options}
    E -->|Format| F1[MP3 V0 / M4A / FLAC / MP4 1080p / MKV]
    E -->|Hygiene & Speed| F2[-N 4 Chunks + -P temp:/tmp/ytgrab]
    E -->|Anti-403 & State| F3[Request Pacing + archive.txt + Cookies]

    F1 & F2 & F3 --> G[QProcess: Async yt-dlp Subprocess]
    G --> H[FFmpeg Post-Processing & Cover Art Muxing in /tmp/ytgrab]
    H --> I[Move Final Media to Output Directory]
    I --> J[Sweep Residual Scratch Files & Update Progress Bars]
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
