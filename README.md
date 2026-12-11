<div align="center">

<img src="images/logo.png" width="96" alt="ScreenShard logo">

# ScreenShard

**Screenshots, screen recording and image tools — a native app for Windows and Linux.**

**English** · [Українська](README.uk.md)

[**Download for Windows**](https://github.com/Nox-Soft/ScreenShard-Releases/releases) · [**Download for Linux**](https://github.com/Nox-Soft/ScreenShard-Releases/releases) · [Android companion app](#phone-gallery)

[Website](https://screenshard.nox-soft.studio) · [Report an issue](https://github.com/Nox-Soft/ScreenShard-Releases/issues)

</div>

<p align="center"><img src="images/hero.png" width="860" alt="ScreenShard: capture panel, area selection and annotation toolbar"></p>

---

## Contents

- [What it is](#what-it-is)
- [Highlights](#highlights)
- [Features in detail](#features-in-detail)
- [Install](#install)
- [First run](#first-run)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Phone gallery](#phone-gallery)
- [Where your files go](#where-your-files-go)
- [Updates](#updates)
- [Uninstall](#uninstall)
- [Privacy](#privacy)
- [Good to know](#good-to-know)
- [Release channels](#release-channels)
- [Issues and suggestions](#issues-and-suggestions)

## What it is

ScreenShard is a free app that lives in your system tray and helps you capture the screen, record video, and annotate or process
images in seconds. The current version is a **native C++ / Qt application**: no browser engine inside, a fast start and low memory use.
Everything — text recognition, background removal, enhancement — runs **on your computer**.

## Highlights

**Capture** an area, a window, a screen or all screens, a free-form shape, or a long scrolling page that the app scrolls and stitches for you.

**Annotate right on the shot** with pen, marker, line, arrow, shapes, text, blur, numbered steps, notes and a magic wand.

**Recognise text (OCR)** straight on the selection, copy any fragment, translate it, or search the web by the image.

<p align="center">
  <img src="images/ocr.png" width="420" alt="Text recognised on the selection">
  <img src="images/redact.png" width="420" alt="Sensitive data found and masked">
</p>

**Protect your data:** find emails, phone numbers, card numbers, IBANs and keys and mask them with one click. QR codes get action buttons.

**Work with what you captured:**

| | |
|---|---|
| Edit | Layered editor, background removal and replacement, image enhancer, mockup frames, watermark |
| Analyse | Compare two screenshots, screenshot to table (Excel / CSV), colour picker with a palette, redaction |
| Record | Screen, area, window, camera, or screen with camera; microphone and system sound; MP4, WebM, GIF; pause |
| Convert | Images, video and audio between formats; audio tools; video trimming |
| Organise | Photo and video galleries with search by name or recognised text, recognition history, step-by-step guides (Markdown, PDF, ZIP) |

<p align="center">
  <img src="images/table.png" width="420" alt="Screenshot to table">
  <img src="images/compare.png" width="420" alt="Comparing two screenshots">
</p>
<p align="center"><img src="images/mockup.png" width="420" alt="Mockup frames"></p>

**See it on your phone** — browse your screenshots and videos on Android over your local network (see [Phone gallery](#phone-gallery)).

**Make it yours:** dark, light or system theme, accent colour, hotkeys with conflict checks, formats, quality and save folders; the interface is in Ukrainian and English.

All screenshots, recordings and text are stored **on your computer only**.

## Features in detail

### Capture

| Mode | What it does |
|---|---|
| Area | Drag a rectangle. Remembers the last area; `Alt+Shift+R` repeats it. |
| Window | Highlights the window under the cursor and captures it (needs KDE Wayland for the window list and thumbnails). |
| Screen | Pick one screen or capture all screens. |
| Long (scrolling) | Stitches frames into one tall image, either from frames you scroll yourself or by automatic scrolling. A stitching review lets you inspect frames and cut or restore strips. |
| Free-form | Select any shape with a polyline. |

- **Photo / video** is a separate switch in the panel; video offers area, window, screen, camera and screen with camera.
- **Delay timer, magnifier with coordinates** and a **pre-warmed overlay** so the panel opens without waiting.
- **Selection controls:** hold `Shift` for a square, `Alt` to draw from the centre; click the size badge to type an exact width and height or lock an aspect ratio; arrow keys nudge by one pixel (`Shift` resizes); a padlock freezes the area.
- **Panel position:** eight anchor points chosen on a screen preview; the panel turns vertical on the left and right edges. It can hide while you work with the area, either fully or behind the nearest edge with a flag.
- **Quick screenshot** (select, then straight to the clipboard), remembering the last tool and last area, and a silent mode.

### Annotating on the selection

Pen, marker, line, arrow, rectangle, circle, triangle, heart, text, blur, numbering, notes and a magic wand (cut out, delete, deselect; adjustable tolerance).
Pen, marker and shapes have a width panel; closed shapes can be an outline or filled. Undo and redo, object selection and editing.
Saved PNGs keep their annotation objects, so an old capture can be opened and edited again.
Actions on the selection: save, save as, copy, pin above all windows, open in a tool, send to an AI service (ChatGPT, Gemini, Claude) and print.
The behaviour of `Enter` is configurable.

### Text recognition, redaction, QR codes

- **Recognition on the selection:** each line appears over the original in place; select any fragment with the mouse and copy it, or copy everything. Ukrainian and English.
- **Keyboard-layout fix** (`ghbdsn` becomes `привіт`) and **translation** with a source/target menu and automatic source detection.
- **Redaction:** emails, phone numbers, cards, IBANs and keys are found in the background and masked with one click.
- **QR codes** inside the selection get Open and Copy buttons.
- **Search by photo** through Google Lens, Bing or TinEye, with its own history.
- **Eyedropper** with a magnifier, a name for every shade, and a palette of dominant colours.

### Editor

A layered editor with locking, renaming and drag-to-reorder of layers, undo and redo, zoom, import from the clipboard and file, copy and save.
It opens PNGs saved with editable annotations. PNG, JPG, WebP and PDF output.

### Background tools

Automatic AI background removal, a manual eraser and restore brush, a magic wand and **colour replacement** with a tolerance (click selects by colour, `Shift` adds, `Alt` subtracts),
and a new background: transparent, solid colour or an image you can scale and position. Background-removal models (IS-Net, U²-Netp, BiRefNet) are downloaded on demand, checked by SHA-256 and can be deleted again.

### Image enhancer

Upscaling with a choice of algorithm plus an optional AI 4× upscale; exposure, contrast, gamma, saturation, hue, temperature, tint, sharpness, denoise and more, with a before/after view.

### Mockup frames

Window frames (browser, macOS, Windows, Linux, light and dark), device frames (phone, tablet, laptop), solid, gradient, auto-gradient or blurred-screenshot backgrounds,
padding, corner radius, shadow, glow, 3D tilt and rotation, and aspect-ratio presets.

### Compare images

Per-pixel comparison of two images in three styles — highlight over a dimmed original, a heatmap by strength of change, or a mask — with a before/after shutter and an overlay.
Changed areas are counted, framed and navigable one by one; sliders for the threshold and minimum area ignore font-smoothing noise; B can be fitted to A; copy or save the result.

### Screenshot to table

Local recognition in Ukrainian and English turns a screenshot into an editable table: draggable row and column lines (add, move or remove them, or restore the automatic ones),
uncertain cells are underlined and highlighted on the original, and the table can be copied for Excel or exported to XLSX, CSV and TSV.
An optional **Formulas** mode reads fractions, roots and powers; its model (about 179 MB) is downloaded once, on request. Images can be pasted from the clipboard.

### Recording

Screen, area, window, camera, and screen with camera (corner placement, size, mirroring, circle or rounded shape); microphone and system sound with mute;
MP4, WebM and GIF; pause and resume into one file; a processing window while the file is saved.

### Converter, audio and video

- **Converter:** images (JPG, PNG, WebP, BMP, TIFF, ICO, TGA) and video (MP4, WebM, GIF, MOV, AVI, MKV) with resolution, trimming, speed, rotation and flipping, grayscale, volume, compression level and a watermark; drag the watermark right on the preview.
- **Audio tools:** opens audio or video, waveform and playback; format, bitrate, stereo, volume, normalisation, speed and trimming.
- **Video trimming** and an **AI studio** (Gemini, with your own API key).

### Watermark

A text or logo watermark applied on save, on copy, or both; single (drag it in a live preview), tiled or diagonal; opacity, size and colour.

### Galleries and histories

Photo and video galleries with live search by file name or recognised text, filters, sorting, notes, rename, copy image or path, open in folder, pin, multi-select and bulk delete, jump to a tool; paste images from the clipboard and drag files in.
Recognition and photo-search histories are separate windows. Text indexing of the screenshots folder is on by default and can be switched off.

### Step-by-step guides

Collect screenshots, video and Markdown notes as ordered steps, edit side by side with a guide preview, and export to PDF, Markdown or ZIP.

### Interface

Tabbed windows (`Ctrl+Tab`, `Ctrl+Shift+Tab`, `Ctrl+W`), light, dark and system themes with an automatic repaint, custom accent and tool colours, panel opacity, window opacity, the optional "shards" background effect, a tray menu with an update badge, and a welcome window that explains the move from the Electron version.

## Install

Open the [releases page](https://github.com/Nox-Soft/ScreenShard-Releases/releases) and take the newest `ScreenShard X.Y.Z (Qt)` release
that has a file for your system. Native releases are marked *pre-release* while the new version is being verified on more desktops.

| System | File | Notes |
|---|---|---|
| **Windows** (x64) | `ScreenShard-Qt-<version>-Setup.exe` | A normal installer, no administrator rights needed. |
| **Linux** (x64) | `ScreenShard-Qt-<version>-x86_64.AppImage` | Runs without installation: `chmod +x ScreenShard-Qt-*.AppImage`, then `./ScreenShard-Qt-*.AppImage`. |
| **macOS** | `ScreenShard-<version>-mac-x64.dmg` / `.zip` from a `-mac` release | The previous Electron build (beta, Intel; Apple Silicon through Rosetta). See [Release channels](#release-channels). |

Next to each file there may be a `.sha512` checksum (base64) if you want to verify a download. Other files on a release page
(`migration.json`, `app.asar`, `latest.yml`, module archives and so on) are used only by the automatic updater — you do not need them.

### Windows

- Installs to `%LOCALAPPDATA%\Programs\ScreenShard Qt` for the current user, adds a Start-menu shortcut and an entry in **Apps**.
- Windows or your antivirus may warn about an **unknown publisher**: the files are not signed with a developer certificate. That is expected for a free app.
- On first start Windows may ask about network access: allow **private networks** so your phone can reach the gallery.

### Linux

- Built on Ubuntu 22.04: runs on systems with **glibc 2.35 or newer**.
- **KDE Plasma (Wayland)** is verified most deeply. Global shortcuts work on KDE and on GNOME 48+ through the system shortcuts portal. On other desktops,
  bind a command with the full path to the AppImage in your system keyboard settings (without options it opens the panel; add one of the options below for other actions).
- Window list, desktop thumbnails and single-window capture need KDE Wayland.
- The AppImage updates itself in place.

Command-line options: `--background` (tray only), `--fullscreen`, `--window`, `--repeat`, `--gallery`, `--editor`, `--settings`, `--stitch`,
`--tool <id>`, `--open <file>`, `--cancel`, `--quit`.

## First run

1. After installing, ScreenShard **minimises to the system tray** — look for its icon near the clock. There is no separate main window.
2. Press **`Print`** to open the capture panel, or click the tray icon.
3. Choose a mode (area, window, screen, long page, free-form) and select what you need.
4. Then save, copy, pin to screen, annotate, or send the capture to a tool.

Right-click the tray icon for galleries, tools and settings. The program stays in the tray after its windows are closed — this is what keeps
global shortcuts working.

<p align="center"><img src="images/panel.png" width="560" alt="The capture panel"></p>

## Keyboard shortcuts

| Action | Keys |
|---|---|
| Open capture panel | `Print` |
| Capture area | `Alt+Shift+S` |
| Capture window | `Alt+Shift+W` |
| Capture whole screen | `Alt+Shift+F` |
| Repeat the last area | `Alt+Shift+R` |
| Long scrolling capture | `Alt+Shift+L` |
| Record video | `Alt+Shift+V` |
| On-screen annotations | `Alt+Shift+N` |
| Screenshot gallery | `Alt+Shift+G` |
| Video gallery | `Alt+Shift+M` |
| Recognised-text history | `Alt+Shift+H` |
| Photo-search history | `Alt+Shift+J` |
| Settings | `Alt+Shift+O` |
| Editor | `Alt+Shift+E` |
| Converter | `Alt+Shift+C` |
| Background tools | `Alt+Shift+B` |
| Audio | `Alt+Shift+A` |
| Image enhancer | `Alt+Shift+I` |
| Mockup frames | `Alt+Shift+K` |
| Compare images | `Alt+Shift+D` |
| Colour picker | `Alt+Shift+P` |

Every shortcut can be changed in **Settings**. One combination can belong to only one action: Settings refuses a taken one and names the action that holds it.

## Phone gallery

Your screenshots and videos on an Android phone, over your local network — no store, no account.

1. On the computer open the gallery and press the **phone** button: a QR code appears.
2. Scan it with the phone's camera (same Wi-Fi) and install the app from the page that opens.
3. The phone asks for access; **approve it on the computer**.

On the phone you can browse photos and videos, play video with seeking, mark favourites, read recognised text, save files, select and delete several photos,
and send photos or videos back to the computer. The app uses the same colours as ScreenShard on the computer, and new screenshots appear on the phone by themselves.

<p align="center"><img src="images/mobile.png" width="360" alt="Mobile gallery window with a QR code"></p>

- Needs **Android 8.0 or newer**. The phone and computer must share a Wi-Fi network unless you turn on the remote tunnel.
- The app is installed **from your computer**, and updates from it too; the phone checks its SHA-256 and that it is signed with the same key, then installs it over the old one without losing data. The computer also checks once a day for a newer phone app.
- **Access from any network** is optional and **off by default**: it needs `cloudflared` (about 40 MB, downloaded on request, no registration) or your own ngrok account. Anything you open through a tunnel passes through that service.
- Devices can be disconnected at any time, and mobile access can be switched off in the same window. Traffic on the local network is plain HTTP, so approve only your own devices and turn mobile access off on public networks.
- The Android app is also published as `ScreenShard-Mobile-<version>.apk` in `mobile-vX.Y.Z` releases, but installing it from the computer's page is the intended route.

## Where your files go

By default the app creates its own folders inside your standard user folders:

| What | Where |
|---|---|
| Screenshots | `Pictures/ScreenShard` |
| Video | `Videos/ScreenShard` |
| Audio | `Music/ScreenShard` |
| Recognised text, exported tables | `Documents/ScreenShard` |
| Photo-search history | `Pictures/ScreenShardSearch` |

Folder names follow your system language (for example `Pictures` is `Картинки` on a Ukrainian Linux desktop). Any of these folders can be changed in **Settings**.
Screenshot names look like `ScreenShard_10-12-2026_13-34-02.png`. Settings are stored per user (on Linux in `~/.config/ScreenShard/ScreenShard-Qt.ini`).

Coming from the Electron version (`2.2.0` or newer)? Your settings are imported once on the first start of the native version, without overwriting anything you already changed there.

## Updates

ScreenShard checks for a new version by itself — shortly after start and then every half hour. When one is found you get an update icon in the tray, a menu item
(*Update available vX*) and a notification; the update window opens when you click either, downloads the update, verifies it and restarts the app.
**About** also shows whether an update was found, with a button to check, update or restart. If you prefer, you can always download the newer file from the releases page.

Updates are found only while the app is running, so **ScreenShard starts with your system by default** (quietly, in the tray). Turn it off in **Settings**; your choice is kept.

## Uninstall

- **Windows:** **Start → Settings → Apps → ScreenShard → Uninstall**, or run `Uninstall ScreenShard.exe` from the install folder. It removes the app, its shortcut and its autostart entry.
- **Linux:** delete the AppImage. Turn autostart off in **Settings** first (it is on by default), otherwise the entry stays in your session.
- **macOS:** move `ScreenShard.app` to the Trash.

**Your saved screenshots, videos and text stay where they are** — delete those separately if you want to.

## Privacy

- Screenshots, recordings, recognised text and tables are **kept on your computer only**. The app does not upload them on its own.
- The native version has **no telemetry**. (The "Anonymous statistics" switch in Settings currently sends nothing.)
- The internet is used only for:
  - **checking for and downloading updates** from GitHub, and once a day a newer phone app;
  - **image search** — the selected image really is sent to Google Lens, Bing or TinEye, only when you start a search;
  - **translation** of recognised text — the text is sent to Google Translate, only when you press Translate;
  - **AI hand-off** (ChatGPT, Gemini, Claude) and the AI studio — only on your action; the AI studio uses your own Gemini key;
  - **downloading background-removal models and formula models** at your request (HTTPS, checked against a SHA-256 hash), after which they work offline;
  - the **phone gallery**: it listens on your local network and serves content only to devices you approved on the computer; the optional remote tunnel sends that traffic through the tunnel service.

The earlier Electron versions (`2.x`) had anonymous usage statistics on by default (switchable in Settings → General); see their release notes.

## Good to know

- **The native version is still being verified on real desktops** — live capture, recording, camera, scrolling capture and global shortcuts. Tell us if something breaks; the previous version is always available on the releases page.
- **Selection is limited to one monitor.** On several monitors with different scaling the portal fallback can be slightly inexact; the native KWin path captures each screen separately.
- **Long scrolling screenshots, free-form transparent selection and stitching** need live verification on your system.
- **Some things need internet:** image search, translation and the AI hand-off, and downloading models (background removal, formulas). Screenshots, recording, the editor, converter, mockups, text recognition and the galleries work offline.
- The software is provided "as is", without warranty. Licensed under MIT.

## Release channels

Both product lines are published here.

| Tag | What | Marked |
|---|---|---|
| `vX.Y.Z-qt` | **ScreenShard (native, Qt)** for Windows and Linux — the current version | pre-release |
| `mobile-vX.Y.Z` | Android companion app | pre-release |
| `vX.Y.Z` | Electron version for Windows (up to `2.2.0`) | *Latest* |
| `vX.Y.Z-linux`, `vX.Y.Z-mac` | Electron builds for Linux and macOS (beta) | pre-release |

Electron `2.2.0` is a transition release: when the native version is published and your system supports it, its update window offers to switch,
downloads and verifies it, imports your settings, and restores the old version automatically if the new one does not start.
On Linux this applies to the AppImage on KDE Plasma; DEB/RPM installs get a link to download the native version manually.

## Issues and suggestions

Open an issue at [ScreenShard-Releases/issues](https://github.com/Nox-Soft/ScreenShard-Releases/issues). Please include your app version (shown in **About**),
your system (Windows / Linux and the desktop you use / macOS) and, if you can, steps to reproduce.

The full list of changes for each version is in the `CHANGELOG-<version>.md` file on that release's page (in both languages).
