# Lite Bot

> **Front-end prototype (v1)** for **`hermes-lite`** — a performance-optimized, pre-Hermes v1 backend.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Status: v1 Prototype](https://img.shields.io/badge/Status-v1%20Front--End%20Prototype-2e5fa8.svg)](#status--vision)
[![Dependencies: Zero](https://img.shields.io/badge/Dependencies-Zero-1f7a4c.svg)](#architecture--privacy)

**[Try the Live Interactive Demo](https://hudsonwa.github.io/lite-bot/)** *(runs 100% locally in your browser — desktop or Android phone)*

---

## Status & Vision

**Lite Bot** (`lite-bot`) is a clean, lean, dark-mode Android front-end prototype built specifically as the mobile chat interface for my own **`hermes-lite`** (the pre-Hermes version 1 engine, optimized for performance).

The goal of both `hermes-lite` and `lite-bot` is straightforward:
- **Fast by default** — minimal overhead, instant screen transitions, lightweight footprint.
- **Simple & restrained** — clear typography, calm dark Material 3 hierarchy, zero decorative clutter.
- **Not over-engineered** — no settings mazes, no bloated frameworks, no unnecessary abstractions.

> **Important:** Version 1 is a **front-end-only prototype** using realistic in-memory sample data and simulated bot replies. There is no live backend connected yet—`hermes-lite` integration comes next.

---

## Demo Walkthrough

<p align="center">
  <img src="assets/demo.gif" alt="Lite Bot interactive walkthrough: bot search, chat, typing indicator, status ticks, avatar customization, and voice mode" width="320" />
</p>

### Screens at a Glance

| Bot List | Active Chat & Stop | Edit Bot & Avatar | Full Duplex Voice | Settings & QR Pair |
| :---: | :---: | :---: | :---: | :---: |
| <img src="assets/bots-list.png" alt="Lite Bot main screen showing pinned and recent bots, avatar unread dots, and search" width="160" /> | <img src="assets/chat-active.png" alt="Chat screen with bubbles, status ticks, typing indicator, Stop button, and composer" width="160" /> | <img src="assets/edit-bot.png" alt="Edit bot modal with avatar colour presets, custom colour wheel, image upload, and topic editor" width="160" /> | <img src="assets/voice-mode.png" alt="Full duplex voice conversation overlay" width="160" /> | <img src="assets/settings.png" alt="Settings screen with QR code pairing, manual Tailscale gateway URL, token, and demo mode toggle" width="160" /> |

---

## 60-Second Interactive Tour

Open the **[live demo](https://hudsonwa.github.io/lite-bot/)** (or open `index.html` directly) and try:

1. **Find a bot fast:** Tap `🔍` in the **Lite Bot** header and search by bot name or topic (e.g. `code` or `Kyoto`).
2. **Pin & reorder bots:** Tap `⋮` (top bar or any row) → **Drag to reorder**, drag the handles to rearrange within or across **Pinned** / **Recent**, then tap **Done**.
3. **Customise a bot:** Tap `⋮` → **Edit bot** (or tap the bot's avatar/name in chat) to change its **topic**, pick a dark-mode tonal **colour** (or custom colour wheel), or upload a custom circular **avatar image**.
4. **Watch live delivery & interrupt a reply:** Open any bot, type a message (notice the blue **voice waveform** button switch immediately into the **send arrow**, and the input box grow as you type), send it, and watch **`✓`** (sent) → **`✓✓`** (read + typing indicator) → **`✓✓✓`** (responded). Tap **Stop** mid-reply to interrupt immediately.
5. **Attach any file:** Tap the **paperclip** (`📎`) to attach an image (inline thumbnail preview) or any other file type (clean file chip with size).
6. **Try both voice modes:**
   - **Voice-to-text:** Tap the microphone inside the right edge of the input pill to dictate into text.
   - **Full duplex voice:** Leave the input empty and tap the blue **waveform** button to open the continuous voice overlay (uses the browser Web Speech API on HTTPS/`localhost`, or tap **Simulate turn** to preview the flow anywhere).
7. **Test drafts, history, search & resilience:**
   - Leave text unsent and tap Back — your draft stays saved per bot and previews as `Draft: …` in the list.
   - Scroll up in chat to test smart auto-scroll + the floating `↓` jump button, or tap the floating keyboard-dismiss button (or empty chat area) while typing.
   - Use Chat `⋮` to toggle **Timestamps** (`Relative` / `Exact`), **Clear chat view** / **Restore chat history**, **Simulate offline** (with **Reconnect** banner), or **Fail next send** (with inline **Retry**).
   - Select any substring inside a message bubble to use the floating **Copy selected text** pill, or tap **Copy** on any message.
8. **Preview connection & QR pairing:** Tap main `⋮` → **Settings** to test **Pair with QR code** (**Scan QR code** → **Simulate scan**), manual Tailscale Gateway URL + masked token, **Demo mode**, simulated **Test connection**, and **Save / Reset**.

---

## Complete v1 Feature Summary

- **Main screen:** 9 sample bots (33 preloaded messages), Pinned & Recent sections (unpinned sorted by recent activity), upright pin icon inline with timestamp & quiet row `⋮`, avatar-corner unread dot, toggleable drag-to-reorder mode, live bot name/topic search, and draft previews.
- **Chat screen:** Smooth Android slide navigation with system/browser Back support, relative/exact grouped timestamps, `✓`/`✓✓`/`✓✓✓` status ticks, typing indicator, **Stop** interruption, partial & full text copy, non-destructive clear/restore history, in-chat search with match stepping, and smart auto-scroll (`↓`).
- **Composer & resilience:** Growing multiline textarea, paperclip any-file picker, adaptive Voice ↔ Send ↔ Stop action button, voice-to-text dictation + full-duplex voice overlay, per-bot draft preservation, focus & keyboard-dismiss controls, inline error/retry state, and offline/reconnect banner.
- **Settings & pairing (prototype):** Accessible from main `⋮` → **Settings** with **Pair with QR code** (viewfinder + simulated scan), manual Tailscale Gateway URL & masked Auth token with show/hide toggle, Demo mode switch, simulated **Test connection**, and Save/Reset.
- **Mobile & desktop responsive (PWA-ready):** Framed Android preview with simulated OS status bar on desktop (`> 520px`); full-bleed standalone layout on phones (`<= 520px`) that hands the top bar cleanly back to the phone's real OS status bar and installs to your Home Screen / App Drawer without a browser URL bar.

---

## Try on Your Phone (Android / Pixel & iPhone)

No app store or `.apk` needed—Lite Bot installs directly from the live HTTPS demo as a full-screen standalone web app:

- **Android / Google Pixel (Chrome):**
  1. Open **[https://hudsonwa.github.io/lite-bot/](https://hudsonwa.github.io/lite-bot/)** in Chrome.
  2. Tap **`⋮`** → **Add to Home screen** → **Install** (or **Add**).
  3. Launch **Lite Bot** from your Home Screen or App Drawer — runs full-screen with no browser bar, dark system bar, back-swipe navigation, and live microphone support over HTTPS.
- **iPhone (Safari):**
  1. Open **[https://hudsonwa.github.io/lite-bot/](https://hudsonwa.github.io/lite-bot/)** in Safari.
  2. Tap the **Share** button (`↑`) → **Add to Home Screen** → **Add**.
  3. Launch **Lite Bot** from your Home Screen — runs standalone with proper Dynamic Island / home-indicator safe areas.

---

## Quick Start (Run Locally or Self-Host)

No build tools, Node modules, or server setup needed:

```bash
git clone https://github.com/hudsonwa/lite-bot.git
cd lite-bot
```

- **Desktop browser:** Double-click `index.html`, or run a local server (`localhost` enables browser microphone APIs):

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```

- **Testing your own modified copy on a phone:** Serve the folder over your local Wi-Fi or Tailscale (`python3 -m http.server 8000 --bind 0.0.0.0` and open `http://<your-computer-ip>:8000`), or fork this repo and enable **GitHub Pages** (`Settings → Pages → main / root`) for your own instant HTTPS installable link.

---

## Architecture & Privacy

```text
lite-bot/
├── index.html            # Complete self-contained Lite Bot v1 prototype (HTML + CSS + vanilla JS)
├── manifest.webmanifest  # Standalone PWA manifest for Android & iOS Home Screen install
├── assets/               # App icons (180/192/512px), demo walkthrough GIF, and screenshots
├── README.md
├── LICENSE               # MIT License
└── .gitignore
```

- **Zero external dependencies:** No CDNs, external scripts, web fonts, or third-party trackers.
- **Zero external network traffic enforced by CSP:** Ships with `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; img-src 'self' blob: data:; manifest-src 'self'; base-uri 'none';" />`. *(If you explicitly grant microphone permission on HTTPS, speech recognition is handled by your browser's built-in Web Speech engine; the page itself makes no external requests.)*
- **Local-only prototype state:** All sample conversations, drafts, uploaded file previews (`blob:` URLs), and avatar edits stay strictly in local browser memory and clear on reload. Clicking **Save** in Settings stores only the prototype connection form in `localStorage` (cleared via **Reset**); do not enter real production tokens in the browser prototype. Nothing is transmitted anywhere.
- **Safe DOM rendering:** User input, topics, filenames, and search highlights are rendered with DOM text nodes (`textContent` / `createTextNode`), never raw user-supplied `innerHTML`.

---

## Roadmap

- Connect **Lite Bot** to **`hermes-lite`** (pre-Hermes v1 performance-optimized backend) with real streaming responses and persistent sessions.
- Keep the client lean, fast, and uncluttered—whether packaged as an Android WebView shell or ported to a minimal native Android UI matching this v1 spec.

---

## License

MIT — see [LICENSE](LICENSE).
