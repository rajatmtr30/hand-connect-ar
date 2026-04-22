# ⚡ HandConnect AR (Advanced Hand Tracking)

Welcome to **HandConnect AR**, an interactive, zero-dependency browser-based Augmented Reality experience. Built entirely with Vanilla JavaScript and powered by Google's MediaPipe, this project transforms your webcam feed into a futuristic canvas of neon light, dynamic physics, and audio-reactive gestures.

## ✨ Features
- **Real-Time AI Hand Tracking:** Accurate 3D skeletal tracking directly in the browser via MediaPipe.
- **Interactive Particle Physics:** Pinching triggers shockwaves, fingertips spawn glowing sparks, and a "Matrix" background rain accelerates based on your hand velocity.
- **Cross-Hand Magic:** Electric lightning arcs spark between close fingertips, and using two hands generates a rotating geometric Mandala across your screen.
- **Procedural Audio Engine:** Real-time Web Audio API integration. The distance between your hands modulates a continuous hum, and pinching synthesizes electric zap sound effects.
- **Dynamic Theming:** Seamlessly shift the neon aesthetic between `Rainbow`, `Cyberpunk`, `Lava`, `Ocean`, and `Galaxy` modes.

---

## 🛠️ Technical Architecture & Implementation

This application strictly avoids heavy frameworks in favor of high-performance Vanilla JS, direct DOM manipulation, and procedural frame loops. The architecture consists of three modular files: `index.html` (DOM & Canvas layers), `style.css` (Glassmorphism UI), and `script.js` (State, Physics, & AI).

### 1. MediaPipe AI Engine
We utilize the CDN-hosted `@mediapipe/hands` and `@mediapipe/camera_utils` libraries.
- The `Hands` model is configured with `maxNumHands: 2`, `modelComplexity: 1`, and `0.7` minimum tracking confidence for a balance of high performance and reliability.
- Video feed is mirrored via CSS (`transform: scaleX(-1)`) and scaled directly to canvas coordinates mapping utilizing a normalization function.

### 2. Dual-Canvas Rendering Pipeline
To optimize performance and avoid visual smudging, rendering is split structurally:
- **Background Canvas (`#bgCanvas`):** Dedicated to the "Matrix Drop" visualizer. It handles trailing effects by applying a recursive `destination-out` composite operation, enabling fading without fully clearing the frame buffer (`clearRect`).
- **Main Canvas (`#mainCanvas`):** Dedicated to the hand geometries and physics. Operates using the `screen` global composite operation to achieve an additive "neon bloom" when particle colors overlap. 

### 3. Custom Physics Engine
The physics loop (`updatePhysics()`) executes every frame via `requestAnimationFrame`.
- **Particles:** Spark objects track their position (`x`, `y`), velocity vectors (`vx`, `vy`), and life decay. Gravity pushes `vy` linearly downwards until `p.life <= 0`.
- **Ripples:** Generated upon gesture detection. Circles expand exponentially using an ease-out interpolation based on `r.maxRadius`.

### 4. Synthesized Audio (Web Audio API)
All sound effects are mathematically synthesized—no `.mp3` or `.wav` files are loaded.
- **Variable Hum Frequency:** A continuous `sine` oscillator. The engine measures Euclidean distance (`Math.hypot`) between Point 8 (Index tip) on Hand 1 and Hand 2. This distance drives `setTargetAtTime` to dynamically scale the sine wave frequency (pitch) and GainNode volume.
- **Electric Zap:** Synthesized entirely via a `sawtooth` oscillator with a rapid `exponentialRampToValueAtTime` envelope filter on gain, stopping precisely 0.15s after execution.

### 5. Algorithmic Gesture Detection
Gestures are calculated procedurally in 2D space without external ML models:
- **Pinch State Map:** Determines pinch events when the relative distance between Landmark 4 (Thumb tip) and 8 (Index tip) drops below an algorithmic threshold (`0.05` normalized screen space). A lock array (`lastPinchState`) prevents recursive firing.
- **Mandala Effect:** Connects arrays of all 10 fingertips when dual hands are tracked. A center coordinate (`cx`, `cy`) is mathematically reduced, and the context is rotated based on `performance.now()` delta time.

---

## 🚀 Getting Started

Runs directly in your browser. No Node.js process, webpack, or build step is required.

1. Clone or download this repository.
2. Ensure you have an active internet connection on the first load to fetch MediaPipe Core scripts.
3. Open `index.html` using a modern browser (Google Chrome, Edge, or Safari).
4. **Grant camera permissions** when prompted.
5. Click **"Enter Experience"** to initialize the Audio Context securely.

## 📝 Configuration & Tweaking
Because everything is written in plain JS, it is incredibly easy to tweak the physics. Inside `script.js` try modifying:
- The color mapping inside the `themes` dictionary object.
- The `FINGER_TIPS` array to track different joints (e.g., intermediate phalanges).
- The particle attributes inside the `createParticles()` constructor.

## 📄 License
This project is open-source and free to use. Code on!
