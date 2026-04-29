# ✨ Neon Aura AR

> A real-time hand-tracking augmented reality experience powered entirely by your browser — no installs, no plugins, just your webcam and your hands.

![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-blue?style=flat-square)
![Web Audio](https://img.shields.io/badge/Web%20Audio-API-teal?style=flat-square)
![Canvas 2D](https://img.shields.io/badge/Canvas-2D-orange?style=flat-square)
![Vanilla JS](https://img.shields.io/badge/Vanilla-JS-yellow?style=flat-square&logo=javascript)
![No Framework](https://img.shields.io/badge/No%20Framework-Required-green?style=flat-square)

---

## 🎥 What It Does

Neon Aura AR tracks your hands in real time through your webcam and renders stunning visual effects on top of the live feed:

- Glowing neon hand skeletons
- Particle sparks shooting from each fingertip
- Lightning arcs between two hands
- A reactive matrix rain background
- A rotating mandala when both hands are visible
- Spatial audio that responds to hand proximity and gestures

---

## 📁 Project Structure

```
neon-aura-ar/
├── index.html      ← HTML structure + MediaPipe CDN imports
├── styles.css      ← Glassmorphism UI, canvas layout, theme buttons
└── script.js       ← All logic: hand tracking, render loop, audio, physics
```

---

## 🚀 Quick Start

> **Note:** Camera access and Web Audio require a **secure context**. You must serve the files via `localhost` or `HTTPS`. Opening `index.html` directly as a file (`file://`) will not work.

### Option 1 — Node.js

```bash
npx serve .
# Open http://localhost:3000
```

### Option 2 — Python

```bash
python -m http.server 8080
# Open http://localhost:8080
```

### Option 3 — VS Code

Install the **Live Server** extension and click **Go Live** in the bottom bar.

---

## 🖐 Gesture Reference

| Gesture | How to Do It | Effect |
|---|---|---|
| **Pinch** | Touch thumb + index finger together | Shockwave ripple + zap sound |
| **Open Hand** | Spread all fingers wide | Spread meter shows 50–100% |
| **Fist** | Close all fingers | Spread meter drops below 50% |
| **Two-Hand Proximity** | Bring both hands close together | Lightning arcs + rising hum pitch |
| **Index Fingers Together** | Point both index fingers toward each other | Modulating spatial hum tone |

---

## 🎨 Themes

Switch themes using the bar at the bottom of the screen:

| Theme | Description |
|---|---|
| **Rainbow** | Full-spectrum HSL color cycle across all elements |
| **Cyberpunk** | High-contrast red and cyan neon |
| **Lava** | Warm amber and deep orange tones |
| **Ocean** | Cool cyan and aqua hues |
| **Galaxy** | Shifting deep purples and violets |

---

## ✨ Feature Details

### Hand Skeleton
MediaPipe Hands detects up to **2 hands** simultaneously, each with **21 landmarks**. These are rendered as glowing neon connectors with a bloom/shadow effect.

### Particle Sparks
Every fingertip continuously emits small spark particles that are affected by gravity and fade out over time.

### Lightning Arcs
When matching fingertips of two hands come within **150px** of each other, a jagged electric arc randomly fires between them with a glowing halo effect.

### Matrix Rain Background
Katakana characters fall down the screen. The speed of the rain **accelerates in real time** based on how fast you move your hands.

### Rotating Mandala
When both hands are fully visible, a rotating geometric star pattern connects all 10 fingertips around their shared center point.

### Spatial Audio
- **Hum** — a continuous sine tone that rises in pitch and volume as two index fingers approach each other.
- **Zap** — a sawtooth burst triggered on each pinch gesture.

---

## 🛠 Tech Stack

| Technology | Purpose |
|---|---|
| [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands) | Real-time hand landmark detection |
| Canvas 2D API | Rendering skeleton, particles, ripples, lightning |
| Web Audio API | Procedural sound generation (oscillators, gain nodes) |
| `requestAnimationFrame` | 60fps render loop |
| Vanilla JavaScript | All logic — zero dependencies or frameworks |
| CSS Custom Properties | Theming and glassmorphism UI |

---

## 🌐 Browser Support

| Browser | Minimum Version |
|---|---|
| Chrome | 90+ |
| Edge | 90+ |
| Firefox | 90+ |
| Safari | 15.4+ |

> Mobile browsers are not recommended due to front-camera limitations with MediaPipe.

---

## ⚙️ Configuration

You can tweak these constants at the top of `script.js`:

```js
// MediaPipe options (inside initMediaPipe)
maxNumHands: 2           // Track 1 or 2 hands
modelComplexity: 1       // 0 = faster, 1 = more accurate
minDetectionConfidence: 0.7
minTrackingConfidence: 0.7

// Physics
const FINGER_TIPS = [4, 8, 12, 16, 20]; // MediaPipe landmark indices for fingertips
const fontSize = 16;     // Matrix rain character size
```

---

## 🔒 Privacy

All processing happens **entirely in your browser**. No video, audio, or hand data is ever sent to any server.

---

## 📄 License

MIT — free to use, modify, and distribute.

---

> Built with MediaPipe, Canvas, and the Web Audio API. No frameworks. No build tools. Just open and play.
