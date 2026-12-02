# ytgrab

A lightweight, native PyQt6 desktop app for Arch and Arch-based Linux distros that wraps `yt-dlp` and `ffmpeg` into a fast multi-platform media extractor.

![ytgrab interface](assets/screenshot-v2.png)

## What It Does

- **Multi-Platform Batch Queue:** Paste one link or twenty (one per line) across **YouTube**, **Instagram**, **X / Twitter**, **Facebook**, **TikTok**, **Reddit**, **SoundCloud**, **Bandcamp**, **Twitch**, and **Vimeo**. Tracks overall queue progress and per-item download percentages.
- **Platform Selector & Smart Format Auto-Switch:** Defaults to **YouTube** while auto-detecting non-YouTube domains. Selecting or pasting video-first social links automatically switches output to **MP4 (1080p Video)**, while audio platforms (**SoundCloud**, **Bandcamp**) and **YouTube** default to **MP3 (Best V0 Audio)**—without locking you out of manual format overrides.
- **Smart YouTube Link Handling:** Automatically separates single videos, standard playlists, and `RD` Auto-Mixes—rewriting broken `/playlist?list=RD...` URLs into the `/watch?v=...&list=RD...` endpoint YouTube serves.
- **Zero-Clutter Audio & Cover Art:** Runs with `-N 4` parallel fragments and `-P temp:/tmp/ytgrab`. Even when **Embed Cover Art** is enabled, thumbnails convert to `.jpg` inside `/tmp/ytgrab` and never leave `.webp` or `.part` files in your output folder.
- **Anti-403 Resilience & Auto-Cookies:** Applies randomized request pacing, automatically injects browser cookies on Instagram links to bypass login walls, supports Brave, Firefox, Chromium, Chrome, Vivaldi, and Edge cookies, and skips previously grabbed items via `~/.local/share/ytgrab/archive.txt`.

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
Clone the repository and let `makepkg` pull dependencies (`python-pyqt6`, `yt-dlp`, `ffmpeg`) and register the desktop launcher and icon:

```bash
git clone https://github.com/bravinevans/ytgrab.git
cd ytgrab
makepkg -si
```
Once installed, launch `ytgrab` from your application menu or run `ytgrab` in any terminal.

### Run without installing
```bash
sudo pacman -S --needed python-pyqt6 yt-dlp ffmpeg
git clone https://github.com/bravinevans/ytgrab.git
cd ytgrab
python3 ytgrab.py
```

## Updating & Uninstalling

Pull the latest commits and rebuild:
```bash
cd ytgrab
git pull
makepkg -si
```

Remove `ytgrab` anytime via `pacman`:
```bash
sudo pacman -Rns ytgrab
```
Download history is stored in `~/.local/share/ytgrab/archive.txt`. Delete that file if you want to re-download tracks grabbed earlier.

## Documentation & Engineering Report
[ytgrab_Engineering_and_Release_Report.docx](ytgrab_Engineering_and_Release_Report.docx) — Full architectural breakdown, multi-platform pipeline specification, root-cause incident log, and optimization review.
