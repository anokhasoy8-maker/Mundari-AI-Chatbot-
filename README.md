# Mundari AI — Installable Mobile App (PWA)

Includes your latest **Mundari Chatbot Lab** (30 Q→A pairs + 16 reference phrases, hands-free voice input & TTS, Phrasebook manager, dark mode, offline caching).

## Install on Android (Phone-only, ~2 minutes)
1. Create a new public repo on GitHub (e.g. `mundari-ai-app`).
2. Upload these 5 files to the repo root:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
3. Open **Settings → Pages → Build and deployment → Branch: `main` / `(root)` → Save**.
4. Open your live GitHub Pages URL in **Chrome** on your Samsung phone.
5. Tap **Install App** (or Chrome menu **⋮ → Add to Home screen / Install app**).

## Optional: Turn it into a shareable `.apk`
1. Copy your live GitHub Pages URL.
2. Open **pwabuilder.com** in Chrome.
3. Paste your URL → **Package for Stores → Android → Generate** to download a ready-to-install `.apk`/`.aab`.

## Privacy note
- Works offline after the first load (for Rule-based & Grounded AI Simulator modes).
- Optional Gemini API keys entered in **Voice & Settings** stay only in your phone's browser storage.
