<p align="center">
  <img src="https://raw.githubusercontent.com/jimmytherat33/ome-pilot/main/banner.png" alt="OmePilot — tools for ome.tv" width="100%">
</p>

<h1 align="center">OmePilot</h1>

<p align="center">
  <img src="https://raw.githubusercontent.com/jimmytherat33/ome-pilot/main/thumbnail.png" width="90" alt="OmePilot logo">
</p>

<p align="center">
  <a href="https://github.com/jimmytherat33/ome-pilot"><img alt="version" src="https://img.shields.io/badge/version-9.0.0-ff5e00"></a>
  <a href="https://opensource.org/license/mit"><img alt="license" src="https://img.shields.io/badge/license-MIT-blue"></a>
  <img alt="platform" src="https://img.shields.io/badge/platform-ome.tv-111111">
</p>

<p align="center">
  <a href="https://github.com/jimmytherat33/ome-pilot/stargazers"><img alt="stars" src="https://img.shields.io/github/stars/jimmytherat33/ome-pilot?style=for-the-badge&labelColor=0d1117"></a>
  <a href="https://github.com/jimmytherat33/ome-pilot/forks"><img alt="forks" src="https://img.shields.io/github/forks/jimmytherat33/ome-pilot?style=for-the-badge&labelColor=0d1117"></a>
  <a href="https://github.com/jimmytherat33/ome-pilot/watchers"><img alt="watchers" src="https://img.shields.io/github/watchers/jimmytherat33/ome-pilot?style=for-the-badge&labelColor=0d1117"></a>
  <a href="https://github.com/jimmytherat33/ome-pilot/issues"><img alt="issues" src="https://img.shields.io/github/issues/jimmytherat33/ome-pilot?style=for-the-badge&labelColor=0d1117"></a>
</p>

<p align="center"><b>Tools for Omegle TV.</b> Hands-free skipping, a live face/gender HUD, country blocklists, a face gallery, and automatic per-partner video recording — all client-side in your browser.</p>

---

## ✨ What it does

| | |
|---|---|
| ✌️ **Peace-sign auto-skip** | Detects a raised peace sign and moves to the next partner automatically. |
| 👤 **Face & gender auto-skip** | Remote face detection with an optional “skip males only” mode. |
| 📷 **Frozen / black camera skip** | Drops partners whose video never starts. |
| 🌍 **Country blocklist** | Auto-skips partners from countries you don’t want to see. |
| 👋 **Auto-hi + auto-pause** | Greets new partners and pauses while they reply. |
| 🔢 **Skip counter** | See how many skips you’ve made this session. |
| 🖼️ **Face-save gallery** | Captures and stores partner faces locally (IndexedDB). |
| 🎥 **Per-partner video recording** | Records each encounter and cuts a clip the moment you skip. |
| ▶️ **Fullscreen clip player** | Browse and watch your recorded clips in-app. |
| 🧩 **WebM duration fix** | Clips seek and display correctly in every player. |
| 🎛️ **Custom panel, dark theme, hotkeys** | Movable/resizable UI that stays out of the way. |

Everything runs **locally**. Nothing is uploaded, and no account or API key is required.

---

## 📥 Install

### Option A — Userscript (recommended)

1. Install a userscript manager — [Tampermonkey](https://www.tampermonkey.net/) or [Violentmonkey](https://violentmonkey.github.io/).
2. Open the install link:

   **https://github.com/jimmytherat33/ome-pilot/raw/main/omepilot.user.js**

3. Confirm **Install**, then reload `ome.tv`.

The script updates itself from this repository (`@downloadURL` / `@updateURL`).

### Option B — Browser extension (Chrome / Edge)

1. Download `omepilot-extension.zip` from [Releases](https://github.com/jimmytherat33/ome-pilot/releases/latest) and unzip it.
2. Open `chrome://extensions` (or `edge://extensions`) and enable **Developer mode**.
3. Click **Load unpacked** and select the unzipped folder.
4. Reload `ome.tv`.

> The extension bundles its dependencies (`hands.js`, `face-api.js`, `jszip`), so no userscript manager is needed.

---

## ⌨️ Hotkeys

Defaults — all configurable in the panel:

| Key | Action |
| --- | --- |
| `D` | Skip to the next partner |
| `S` | Stop / disconnect |
| `X` | Pause auto-features |

---

## 🖼️ Screenshots

**Recorded clips gallery** — every encounter clipped automatically, with real thumbnails.

<p align="center">
  <img src="https://raw.githubusercontent.com/jimmytherat33/ome-pilot/main/clips-gallery.png" alt="OmePilot clips gallery" width="90%">
</p>

---

## 🧩 Extras

### 🚩 Country overlay fix

On some window widths the country-filter popup opens off-screen. The included standalone script centers it and makes it scrollable — install it alongside OmePilot in the same userscript manager.

<p align="center">
  <img src="https://raw.githubusercontent.com/jimmytherat33/ome-pilot/main/flag-fix.png" alt="Country overlay fix" width="80%">
</p>

---

## 📁 Project layout

```
omepilot.user.js            # Userscript build
extension/
  manifest.json             # Chrome / Edge MV3 manifest
  omepilot.js               # Content script (same logic)
  vendor/                   # Bundled hands.js, face-api.js, jszip
extras/
  overlay-flag-fix.user.js  # Standalone country-popup fix
version.json                # Latest version metadata
```

---

## 📝 Notes

- Recording uses the browser’s `MediaRecorder`; clips stay on your machine.
- Face/gender detection prefers a single high-confidence face, which avoids false positives on large or high-resolution streams (notably Chromium/Edge).
- The country blocklist matches the country label shown under the partner’s stream.

---

## 📄 License

[MIT](LICENSE) © 2026 sosonics20-commits

---

> OmePilot is an unofficial third-party tool and is not affiliated with ome.tv.
