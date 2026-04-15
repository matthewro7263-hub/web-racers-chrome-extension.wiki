# 🛠️ Tech Stack

Web Racers is built entirely with browser-native technologies — no frameworks, bundlers, or servers required.

---

## 📊 Technologies Overview

| Technology | Role | Version / Notes |
|------------|------|------------------|
| HTML5 Canvas | Rendering engine | Native browser API |
| JavaScript (ES6+) | Game logic, physics, AI | Vanilla JS, no frameworks |
| Web Audio API | All SFX and music | Native browser API |
| Firebase | Multiplayer & authentication | Firebase v9 (modular) |
| Tone.js | Synthesized instrument audio | Included as `Tone.js` |
| Chrome Extension API | Extension packaging & launch | Manifest V3 |

---

## 🎨 HTML5 Canvas

- **Used for:** All game rendering — cars, tracks, backgrounds, HUD, effects
- All visuals are drawn programmatically via the Canvas 2D context
- No sprites or external image assets required for the game itself
- Supports smooth 60fps rendering

---

## ⚡ JavaScript

- **Used for:** Game logic, car physics, AI behavior, collision detection, game state management
- Written in vanilla ES6+ JavaScript — no React, Vue, or other frameworks
- Modular code split across multiple files:
  - `game.js` — Core game engine
  - `background.js` — Background/world rendering
  - `Tone.js` — Audio synthesis library
  - `firebase-*.js` — Firebase SDK modules

---

## 🔊 Web Audio API

- **Used for:** All sound effects and music
- Rain, thunder, jet engine, and win/lose SFX are all generated procedurally
- Every race track has a **unique OST** (original soundtrack) composed using Web Audio oscillators
- No `.mp3` or `.wav` files required for in-game audio — everything is synthesized in real-time

---

## 🎵 Tone.js

- **Used for:** Synthesized instrument-quality audio
- Provides a higher-level API on top of Web Audio for musical sounds
- Used to produce melodic and harmonic elements in the OST
- Included as `Tone.js` directly in the extension folder

---

## 🔥 Firebase

Three Firebase modules are used:

| Module | File | Purpose |
|--------|------|---------|
| Firebase App | `firebase-app.js` | Core Firebase initialization |
| Firebase Auth | `firebase-auth.js` | Player authentication |
| Firebase Firestore | `firebase-firestore.js` | Real-time game state sync for multiplayer |

The `firebase-init.js` file handles the configuration and initialization.

> Multiplayer requires a Firebase project. The game runs fully offline without it.

---

## 📦 Chrome Extension (Manifest V3)

- `manifest.json` defines the extension's metadata, permissions, and entry point
- The game opens from the Chrome toolbar as a **popup** or new **tab**
- No content scripts or background service workers needed for core gameplay
- Icons are included at `icon16.png`, `icon48.png`, and `icon128.png`

---

## 📁 File Structure

```
web-racers-chrome-extension/
├── manifest.json         # Chrome Extension manifest
├── index.html            # Game entry point
├── game.js               # Core game engine
├── background.js         # Background rendering
├── Tone.js               # Audio synthesis library
├── firebase-app.js       # Firebase SDK
├── firebase-auth.js      # Firebase Auth
├── firebase-firestore.js # Firebase Firestore
├── firebase-init.js      # Firebase config & init
├── icon16/48/128.png     # Extension icons
└── *.mp3 / *.m4a         # Music tracks
```

---

*← Back to [[Home]]*