# ✨ Features

A full breakdown of every feature in Web Racers.

---

## 👥 Racers & AI

- Up to **17 racers** per race (1 human + 16 AI)
- 4 AI difficulty tiers:
  - 🐣 **Rookie** — Slow, makes mistakes
  - 🏎️ **Racer** — Average speed and skill
  - 💨 **Pro** — Fast and consistent
  - 🔥 **Rival** — Pushes the limits, hardest to beat
- **Local co-op** — Two players can race on the same keyboard

---

## 💨 Physics

- **Drift mechanics** — Slide through corners with proper steering input
- **NOS boost** — Short burst of speed with a recharging NOS bar
- **Off-road slowdown** — Driving on grass or dirt reduces speed
- **Barrier glide collisions** — Smooth sliding along track barriers instead of hard stops
- Realistic acceleration and braking feel

---

## 🌦️ Weather

- **Clear** — Standard racing conditions
- **Rain** — Reduced grip, rain SFX via Web Audio API
- **Storm** — Heavy rain + thunder sound effects

---

## 🎨 Visual Effects

- **Tire skid marks** — Left behind during hard braking and drifts
- **Drift smoke** — Particle smoke effect when drifting
- **Car shadows** — Subtle drop shadow under each car
- **Day/night cycle** — Dynamic lighting changes during races
- **Seamless region transitions** — Fade overlay + banner when entering new regions

---

## 🔊 Audio

- **Unique OST per map** — Every track has its own genre and BPM
- All music composed with **Web Audio API oscillators** — no audio files required for music
- **Tone.js** used for synthesized instrument audio
- **Weather SFX** — Rain and thunder generated with Web Audio
- **Airport map** — Airplane flyover SFX (jet engine) triggers every lap
- **Win/lose sound effects**

---

## 📺 HUD

The in-race HUD provides all the information you need at a glance:

| Element | Location | Description |
|---------|----------|-------------|
| Speedometer | Bottom-right | Current speed in km/h |
| Minimap | Top-right | Overhead view of the track with car positions |
| Leaderboard | Side panel | Live race position for all drivers |
| Lap Counter | Top | Current lap / total laps |
| Best Lap Timer | Top | Your personal best lap time |
| NOS Bar | Near speedometer | Boost charge level |

See the [[Controls & HUD]] page for the full HUD guide.

---

## 🌐 Multiplayer

- **Firebase real-time multiplayer** — Race against other players online
- **Firebase Authentication** — Player account system
- Powered by **Firebase Firestore** for live game state sync

---

## 🎞️ UI & Menus

- **Maps browser** — Browse all tracks with difficulty, length, corner count, and biome stat chips
- **Fall Guys-style loading screens** — Track preview + round objective shown before every race in Knockout Cup
- **World drone/atlas view** — Full overhead atlas of all 9 regions
- **Region entrance banners** — "ENTERING AREA" text on region transitions

---

*← Back to [[Home]]*