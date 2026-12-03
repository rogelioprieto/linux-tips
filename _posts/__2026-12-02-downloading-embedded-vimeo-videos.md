---
layout: post
title: Downloading Embedded Vimeo Videos
categories: github virtualbox
---

## Problem

An embedded Vimeo video on a login-protected webpage (`mysite.com`) did not provide a download button. Direct attempts to access or download the video failed because Vimeo enforces domain-level embedding privacy (requiring an authorized `Referer` header) and browser session cookies from Snap Chromium on Ubuntu 24.04 failed AES-CBC decryption. Additionally, pasting direct player URLs from chat interfaces risked URL path stripping.

## Solution

Extract the `vimeo_id` from the webpage's source code and use `yt-dlp` alongside `ffmpeg` in the terminal. By passing the `--referer` flag set to the host domain (`https://mysite.com`), Vimeo authorizes the request without needing browser cookies. Using `printf` dynamically constructs the full Vimeo player URL in the shell so the video ID is preserved intact.

## Step by Step

1. **Install `yt-dlp` and `ffmpeg` on Ubuntu 24.04**
   Open a terminal (`Ctrl + Alt + T`) and install both tools via `apt` (or `pipx` for the latest `yt-dlp` release):
   ```bash
   sudo apt update && sudo apt install -y yt-dlp ffmpeg
   ```
   *(Optional via `pipx`)*:
   ```bash
   sudo apt install -y pipx && pipx install yt-dlp && pipx ensurepath
   ```

2. **Find the `vimeo_id` in the webpage source**
   Inspect the page source or developer tools (`F12`) and search for `vimeo_id` to locate the numeric identifier (for example, `"vimeo_id":"1248005075"`).

3. **Run `yt-dlp` with the `--referer` header**
   Execute the command using `printf` to build the player URL with your `vimeo_id`:
   ```bash
   yt-dlp --referer "https://mysite.com" $(printf "https://player.%s/video/%s" "vimeo.com" "1248005075")
   ```

4. **Verify and reuse for additional videos**
   - `yt-dlp` automatically downloads the video and audio streams and merges them into an `.mp4` file using `ffmpeg`.
   - To download other videos from the same site, replace `"1248005075"` with each subsequent `vimeo_id`.

## Sources:

_NOTE:_ AI solution provided by Gemini AI.

- **yt-dlp GitHub Repository:** `https://github.com/yt-dlp/yt-dlp`
- **yt-dlp Releases Page:** `https://github.com/yt-dlp/yt-dlp/releases`
- **FFmpeg Official Website:** `https://ffmpeg.org/`
- **Vimeo Player Embed Endpoint Format:** `https://player.vimeo.com/video/<VIDEO_ID>`
