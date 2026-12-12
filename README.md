# Matra Banner

Turn any video, or a link to one, into an animated profile banner, server banner or avatar that's ready to upload to Discord. Pick the area, pick the moment, add text or a tint, and Matra Banner makes a looping GIF that fits Discord's 10 MB limit.

<img width="1320" height="860" alt="banner-1" src="https://github.com/user-attachments/assets/c26b941a-fa3b-474e-bc47-5b3f4917cee8" />

## Download

**Easiest:** install it from **[Matra Hub](https://github.com/xMatthewv/Matra-Hub)**, which also keeps it up to date.

**Or:** download **`Matra-Banner-Setup.exe`** from the [latest release](https://github.com/xMatthewv/Matra-Banner/releases/latest) and run it.

Windows 10 or 11 (64-bit). No ads, no tracking, nothing extra.

## Features

- **Open anything:** MP4, MOV, WebM, MKV, AVI and more, drag a file onto the window, or paste a link from YouTube, TikTok, X, Instagram, Reddit, Twitch and most other sites
- **Sized for Discord:** profile banner (680 × 240), server banner (960 × 540), avatar (256 × 256) or any custom size
- **Pick the area:** drag and resize a box over the video, with layout guides showing where Discord puts your avatar, server name or circle crop
- **Frame-exact timeline:** zoom right in to single frames, see thumbnails and hover previews, nudge one frame at a time, or set 2/3/4/6-second lengths in one click. The file contains exactly the frames between your handles.
- **Live preview:** shows exactly what you'll get, at the real frame rate, including a big full-size view and the boomerang loop
- **Make it yours:** text with fonts, outline and shadow; colour presets, brightness, contrast and saturation; a tint colour wheel; speed from 0.5× to 2×; boomerang loops
- **Always under the limit:** the real file size is worked out as you go, and Keep it under 10 MB lowers the smoothness, colours, then size only if it has to (never below Discord's minimum)
- **Smooth:** up to 50 fps for GIFs (the smoothest a GIF can play) and 60 fps for WebP
- **Easy to finish:** see it on a Discord-style profile card, then **Save** or **Copy** it and paste it straight into Discord
- **Recent files:** your last 12 creations are kept between sessions
- Undo and redo for every change, keyboard shortcuts (press **?**), and light and dark themes

<img width="1320" height="860" alt="banner-1" src="https://github.com/user-attachments/assets/e4354ff8-b80b-4eb4-afdb-e1838d451825" />


## How to use

1. Click **Open video**, drag a video onto the window, or click **From link** and paste a link.
2. Choose the **banner type** in the **Size** tab.
3. Drag the box over the part of the picture you want. Drag a corner to resize it, or scroll to zoom.
4. On the timeline, drag the purple **Start** and **End** handles, or use **Mark start** / **Mark end** (**I** / **O**) at the playhead. Scroll on the timeline to zoom in.
5. Optional: add **Text**, change the **Look** (colours and tint) or the **Motion** (smoothness, speed, boomerang).
6. Click **Make GIF**, check the preview, then **Save…** or **Copy**.

### Putting it on Discord

- **Profile banner:** User Settings → Profiles → Profile Banner → Change Banner *(animated banners need Nitro)*
- **Server banner:** Server Settings → Server Profile → Banner *(needs Boost Level 2)*
- **Avatar:** User Settings → Profiles → Change Avatar *(animated avatars need Nitro)*

> YouTube links need [Matra Video Downloader](https://github.com/xMatthewv/Matra) installed; Matra Banner uses its copy of Deno. Other sites work on their own.

## Keyboard shortcuts

| Key | Action |
|---|---|
| Space | Play / pause the selected part |
| I / O | Mark start / Mark end at the playhead |
| ← / → | Step one frame (Shift: one second) |
| + / − | Zoom the timeline |
| Z / Shift+Z | Zoom to the selection / show the whole video |
| P | Big preview |
| Ctrl+O / Ctrl+L | Open a video / open from a link |
| Ctrl+Enter / Ctrl+S | Make / save |
| Ctrl+Z / Ctrl+Y | Undo / redo |

## Build it yourself

1. Download or clone this repository.
2. Double-click **`install.bat`**. It installs Python if needed, the libraries, ffmpeg and gifsicle, builds the app, adds a Start menu shortcut and opens it. It takes 2–5 minutes the first time.

To make the installer for distribution, run **`build_release.bat`**. See [RELEASING.md](RELEASING.md).

## Uninstall

Uninstall it from Matra Hub or Windows Settings → Apps, or run **`uninstall.bat`** if you built it yourself. Files you saved are kept.

## Problems

Go to **Settings → About → Copy a problem report** and paste it into a [new issue](https://github.com/xMatthewv/Matra-Banner/issues/new). Errors are also saved in `%APPDATA%\MatraBanner\log.txt`.

## Credits

Made by **xMatthewv**: [TikTok](https://www.tiktok.com/@xmatthewv) · [YouTube](https://www.youtube.com/@xMatthewv)

Built with [FFmpeg](https://ffmpeg.org), [gifsicle](https://www.lcdf.org/gifsicle/), [yt-dlp](https://github.com/yt-dlp/yt-dlp), [pywebview](https://pywebview.flowrl.com) and [Flask](https://flask.palletsprojects.com). Their licences are in the [`licenses`](licenses) folder.

Only use videos you have the right to use. Matra Banner isn't affiliated with or endorsed by Discord.
