<div align="center">
  <img src="icons/pup-toolbar-v2-128.png" alt="SnipPup icon" width="96" />

  <h1>SnipPup — Save Research Notes</h1>

  <p>A friendly, draggable Chrome companion for saving webpage passages as local research notes.</p>

  <p>
    <a href="https://chromewebstore.google.com/detail/naeemicfiiojdbkolicmphhbkipkcakj?utm_source=item-share-cb"><strong>Install from Chrome Web Store</strong></a>
    ·
    <a href="#how-it-works">How It Works</a>
    ·
    <a href="#privacy--permissions">Privacy</a>
    ·
    <a href="#local-development">Local Development</a>
  </p>
</div>

---

## Overview

**SnipPup — Save Research Notes** (Manifest V3, v0.2.0) places a small animated pup on your webpages so you can quickly capture highlighted passages with their source title, URL, and timestamp—all stored locally in your Chrome profile, with optional syncing to a `.txt` file on your device.

- **Chrome Web Store:** [SnipPup — Save Research Notes](https://chromewebstore.google.com/detail/naeemicfiiojdbkolicmphhbkipkcakj?utm_source=item-share-cb)
- **Privacy Policy:** [PRIVACY.md](https://github.com/Nebula-03/research-helper-pup-support/blob/main/PRIVACY.md)
- **Support & Bug Reports:** [GitHub Issues](https://github.com/Nebula-03/research-helper-pup-support/issues) *(issues are public—please do not include private notes or personal information)*

---

## Features

- **One-Shortcut Capture:** Highlight text on any webpage and press `Ctrl+Shift+Y` (`Command+Shift+Y` on Mac) to save it along with the page title, URL, and timestamp.
- **Built-in Notebook:** Open **⋯ → See notes** on the pup to search across notes and sources, copy saved passages, open original source links, or delete entries.
- **Optional Local `.txt` Sync:** From the notebook, choose **Connect a local .txt file** to mirror your notebook to a readable text file on your computer (via the File System Access API), with reconnect and unlink controls.
- **Interactive Companion:**
  - Appears automatically on webpages and can be dragged anywhere on the screen.
  - Reacts with a happy animation and woof when you hover to pet it, greets you on first use, and confirms saved notes with a sound and `Saved in notes 🐾` indicator.
  - **Mute pup** / **Unmute pup** in the `⋯` menu silences sounds and pauses tail wagging (saved in your Chrome profile).
- **Opt-In Consent Gate:** On first visit, the pup explains how saving works and lets you choose **Start saving notes** or **Not now** (re-enable anytime via **⋯ → Enable note saving**).

---

## How It Works

1. **Install** the extension from the [Chrome Web Store](https://chromewebstore.google.com/detail/naeemicfiiojdbkolicmphhbkipkcakj?utm_source=item-share-cb) (or build from source below).
2. **Enable note saving** on the welcome prompt by clicking **Start saving notes**.
3. **Select text** on a webpage and press **`Ctrl+Shift+Y`** (Mac: **`Command+Shift+Y`**).
4. **View & manage notes** by clicking **`⋯` → `See notes`** next to the pup.

> **Tips:**
> - You can customize the keyboard shortcut at `chrome://extensions/shortcuts`.
> - Chrome-restricted pages (such as `chrome://*` settings pages and the Chrome Web Store) cannot be captured by extensions.
> - If you link a local `.txt` file, Chrome may occasionally require you to click **Reconnect and update** in the file settings tab (`notes/index.html`) after restarting the browser. Your Chrome notebook remains saved regardless.

---

## Privacy & Permissions

- **Local-First Storage:** Notes and preferences (`researchHelperNotes`, consent choice, and mute setting) are stored in `chrome.storage.local` inside your Chrome profile and are never sent to the developer or any external server.
- **No Link Checking or Tracking:** The extension does not inspect links or collect browsing history. It only reads your selected text, page title, page URL, and current timestamp when you trigger the save shortcut.
- **Why `<all_urls>` is requested:** Broad site access allows the pup to appear automatically on webpages and capture your selected passage when you press the shortcut.
- **Why `storage` is requested:** Saves your local notebook, consent choice, and mute preference. If you optionally connect a `.txt` file, the file handle is stored locally in IndexedDB and written only when you save or delete notes.

---

## Local Development

### Prerequisites

- [Node.js](https://nodejs.org/) (with `npm`)
- Google Chrome (or a Chromium-based browser supporting Manifest V3)

### Setup & Build

```bash
git clone https://github.com/Nebula-03/research-helper-pup.git
cd research-helper-pup
npm install
npm run build
```

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run build` | Bundles TypeScript and copies assets into `dist/` (with source maps) |
| `npm run build:release` | Production build into `dist/` without source maps |
| `npm run watch` | Rebuilds `dist/` automatically on file changes |
| `npm run typecheck` | Runs `tsc --noEmit` to verify TypeScript types |

### Load Unpacked in Chrome

1. Open `chrome://extensions` in Chrome.
2. Enable **Developer mode** (top right).
3. Click **Load unpacked** and select the generated `dist/` folder.

> See [PRE-PUBLISH.md](PRE-PUBLISH.md) for the release checklist and packaging notes.

---

## Project Structure

```text
research-helper-pup/
├── icons/                   # Extension icons (16, 48, 128px PNGs & source SVG)
├── src/
│   ├── assets/              # Audio clips for greeting, petting, and note-saved feedback
│   ├── content/
│   │   ├── puppy.ts         # Draggable pup UI, consent modal, notebook & capture handler
│   │   └── puppy.css        # Pup, menu, notebook & animation styles
│   ├── notes/
│   │   ├── index.html       # Local .txt file connection settings page
│   │   ├── index.ts         # File System Access API picker, reconnect & unlink logic
│   │   └── notes.css        # Settings page styling
│   ├── shared/
│   │   ├── messages.ts      # Typed runtime message contracts & ResearchNote interface
│   │   └── notes-file.ts    # IndexedDB handle storage & .txt formatting/writing
│   └── background.ts        # Service worker: storage CRUD, shortcut command & file sync
├── store-assets/            # Chrome Web Store promotional & screenshot assets
├── build.mjs                # esbuild bundler & static asset copier
├── manifest.json            # Chrome Extension Manifest V3 configuration
├── package.json
├── tsconfig.json
├── PRE-PUBLISH.md           # Pre-release & verification checklist
├── SOUND-CREDITS.md         # Audio asset attributions and licenses
└── STORE-LISTING.md         # Chrome Web Store listing draft
```

---

## Credits

Audio asset licenses and attributions are documented in [SOUND-CREDITS.md](SOUND-CREDITS.md).
