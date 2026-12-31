# scoop-bucket

Scoop bucket with portable Windows applications.

## Installation

```powershell
scoop bucket add ruslan-rv-ua https://github.com/ruslan-rv-ua/scoop-bucket
```

## Available Apps

### [AudioCaptor](https://github.com/ruslan-rv-ua/AudioCaptor)

A portable system audio recorder for Windows. Captures microphone and system audio simultaneously into a single WAV file.

**Key features:**
- Records microphone and system audio (loopback) in real-time
- Real-time mixing with volume control per source
- Global hotkey with short/long press detection (start, pause, stop)
- Sound notifications for recording state changes
- Full keyboard navigation and screen reader support
- Portable single executable — all data stored next to the app

```powershell
scoop install audiocaptor
```

---

### [BrowserSelector](https://github.com/ruslan-rv-ua/BrowserSelector)

A lightweight portable Windows app that intercepts link clicks and asks you which browser to open them with. Set it as your default browser and take full control over how URLs are handled.

**Key features:**
- Presents a menu every time a link is clicked — choose any browser or shell command
- Configurable auto-open timer (1–10 sec) that falls back to your preferred browser automatically
- Any shell command can be added as an option (e.g. copy to clipboard, open in incognito, pipe to a script)
- Full keyboard navigation (arrows, numbers 1–9, Enter, Escape)
- Screen reader support (NVDA, Windows Narrator)
- Interface available in 9 languages, auto-detected from system locale
- Portable single executable + JSON config file

```powershell
scoop install browserselector
```

---

### [QuickSnippets](https://github.com/ruslan-rv-ua/quick-snippets)

A portable text snippet launcher — press a global hotkey from any application, search by title, and copy the snippet to the clipboard in seconds. No cloud, no telemetry, no installer.

**Key features:**
- Global hotkey **Ctrl+Alt+Space** opens the window from anywhere
- Fuzzy search filters snippets as you type
- Sensitive snippets can be encrypted locally with AES-256-GCM (keys never leave your device)
- Fully keyboard-driven; mouse is optional
- Screen reader support (NVDA, JAWS, Windows Narrator)
- Light and dark themes, auto-switched based on system preference
- Portable — the entire app lives in one folder; database and settings sit next to the executable
- System tray icon for quick access; auto-hides when you switch away

```powershell
scoop install quick-snippets
```

---

### [Axygen Shot](https://github.com/ruslan-rv-ua/axygen-shot)

A portable Windows CLI screenshot tool designed for blind developers. Captures
a single window to PNG, copies to clipboard, with audio feedback.

**Key features:**
- Single-window capture via PrintWindow/BitBlt
- Watch mode with global hotkey and system tray icon
- Dual binaries: `shot.exe` (CLI) + `shot-watch.exe` (tray daemon)
- Audio feedback via Windows system sounds
- Full screen reader support

```powershell
scoop install axygen-shot
```

---

### [Marka](https://github.com/ruslan-rv-ua/marka)

A fast, accessible Markdown file viewer for Windows. Opens `.md` files with clean rendering, adjustable typography, and full screen reader support.

**Key features:**
- Opens Markdown files via command line, file dialog, or drag & drop
- Adjustable font size and padding (Ctrl+±, Ctrl+[/])
- Light/dark theme toggle (Ctrl+T), follows system preference
- Full NVDA/Narrator accessibility — all elements labeled, code blocks navigable
- Portable — single executable with settings.json next to it

```powershell
scoop install marka
```

---

### [PathMaster](https://github.com/ruslan-rv-ua/pathmaster)

A portable editor and diagnostics tool for the Windows `PATH` environment variable. Reads, edits and repairs both the user and machine `PATH`, and was built for a screen-reader user first rather than adapted for one afterwards.

**Key features:**
- Both `PATH`s in one place — yours and the machine's, each a plain list to read, reorder and correct; nothing reaches the registry until you apply it
- Tells you what is broken: folders that do not exist, relative paths, entries wrapped in quotes, duplicates across both `PATH`s, empty entries, and a combined `PATH` longer than `cmd.exe` can use
- Nothing is irreversible — full undo and redo, and a copy of a `PATH` is saved before that `PATH` is changed
- Accessibility first, as universal design rather than a mode: every action has a keyboard route and a home in the menus, every message is shown as well as spoken, and the app sets no colours of its own, so High Contrast simply applies. Tested with NVDA
- Interface in English and Ukrainian, set in Settings or followed from Windows
- Portable — one executable, everything it writes lives in a `data` folder beside it and survives updates

```powershell
scoop install pathmaster
```

---

### [Tapir](https://github.com/ruslan-rv-ua/tapir)

An accessible internet radio player and recorder for Windows. Listens to a station, records it, and splits the recording into tracks with artist and title tags taken from the station's own now-playing data.

**Key features:**
- Records ICY / Icecast / SHOUTcast streams in MP3 and AAC; automatic track splitting with tags, plus an optional continuous file of the whole broadcast
- Wishlist announces the tracks you are waiting for; ignorelist keeps ads and unwanted songs out of your files
- Station browser over the Radio Browser directory, scheduler for one-off and weekly recordings, profiles for different sets of stations
- Global hotkeys and a tray menu, so it works while you do something else
- Built for NVDA, JAWS and Narrator; interface and help in English and Ukrainian
- Portable — one executable; `data` and `recordings` live beside it and survive updates

```powershell
scoop install tapir
```

---

### [revisor](https://github.com/ruslan-rv-ua/revisor)

Snapshots of chosen folders, and what changed between two of them. Take a snapshot before you install, update or run a program and another one after it, and revisor lists the files that program created, changed or deleted. Built for the keyboard and screen readers first.

**Key features:**
- Profiles name the folders to watch and the exclusions to leave out; a new profile starts with 63 default exclusions for caches, logs and temporary files
- A snapshot records every file, folder and link with its dates, attributes, size, NTFS file ID and the version of `.exe` and `.dll` files, without reading file contents
- Compare the current snapshot with the previous one or any other, or take a new snapshot and compare it in one command (`Ctrl+F5`)
- The difference as a list with a summary above it — filters by type and text, sorting by any column, details before and after, and Show in File Explorer
- Accessibility first: native Windows controls, every command in the menus with an access key, shortcuts that work in any keyboard layout, and status messages a screen reader reads without moving the focus. Tested with NVDA
- Interface in English and Ukrainian, followed from Windows or set in Settings
- Portable — one executable; everything it saves lives in a `data` folder beside it and survives updates

```powershell
scoop install revisor
```

---

### [FlyClip](https://github.com/ruslan-rv-ua/FlyClip)

Plain-text clipboard sync between Windows and Android over your local network, without a separate Android app. On the phone it works as a plugin for the [SandFly](https://github.com/aaron-gh/SandFly) screen reader.

**Key features:**
- Three phone commands to bind to gestures or keys: Send to PC, Get from PC, and Paste from PC
- First pairing over Wi-Fi with a 4-digit code or a QR code: the phone gets a plugin that is already set up
- No background service on the phone: the plugin loads only when you use it
- Lives in the system tray; its settings page opens only on your own PC and is built for NVDA, JAWS and Narrator
- Interface in English and Ukrainian
- Portable — one executable; everything it saves lives in a `data` folder beside it and survives updates

Traffic on the local network is not encrypted yet, so use it only on a trusted home network.

```powershell
scoop install flyclip
```

---

### [GlanceView](https://github.com/ruslan-rv-ua/GlanceView)

A fast, minimal image viewer for Windows. Opens a photo in fullscreen at once and zooms in while you hold the mouse button.

**Key features:**
- Press-and-hold zoom: hold the left mouse button to enlarge the photo at the cursor, move to look around, release to see the whole photo again
- Opens a file or a folder and moves through the images with the wheel or the keyboard
- No splash screen, panels or toolbars; `Esc` closes it at once
- JPEG, PNG, BMP, GIF, TIFF and ICO; WebP and AVIF with the Windows codec for them
- Portable — one executable of less than 500 KB; optional settings live in `config\glanceview.ini` and survive updates

```powershell
scoop install glanceview
```

---

## Update all apps

```powershell
scoop update *
```
