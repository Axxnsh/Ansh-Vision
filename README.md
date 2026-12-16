# Ansh Vision

> **Your phone, turned into a pocket mixed-reality headset — right inside the browser.**  
> Live camera passthrough, real-time MediaPipe hand tracking, spatial 3D floating screens, WebGL objects, air drawing, and low-latency PS5 WebRTC casting — all packed into a **zero-build, single-file** web app.

### Live Links

- **Launch App (Mobile / Safari / Chrome):** https://axxnsh.github.io/Ansh-Vision/
- **PS5 / Mac Cast Sender:** https://axxnsh.github.io/Ansh-Vision/cast.html

---

## What Makes It Special

No app store download, no native SDKs, no backend server, and no bundler. Open a single URL on your phone and your real room becomes a spatial canvas where glass UI panels float around you, react to your hands, and stay anchored as you look around.

---

## Hand Gestures & Controls

Hold your phone in one hand (good lighting helps tracking) and place your other hand in front of the rear camera:

| Gesture / Input | Action |
|---|---|
| **Index Point + Hold** | Dwell-click any button or app icon |
| **Thumb + Index Pinch** | Click buttons, grab & drag floating screens, or spin 3D objects |
| **Double-Pinch** *(or Double-Tap)* | Pull a floating screen right in front of you, or send it back |
| **Two-Hand Pinch** | Pull apart or push together to resize/zoom screens and 3D objects |
| **Open Palm (Hold)** | Summon the 19-app radial **App Ring** launcher around your hand |
| **Closed Fist** | Dismiss the App Ring or Settings Menu |
| **Finger Touch** | Drag screens/objects directly anytime, or pop balloons in **Pop Game** |

> **Playing YouTube / Spotify on Mobile:** Mobile browsers restrict direct taps inside 3D-transformed iframes. Tap **`👆 Touch`** on a panel (or **`🔊`** at the bottom-left) to flatten the player into a native **2D Touch Mode** overlay, tap inside the video freely, and hit **Done** to return it to 3D space.

---

## Built-In Apps & Modes

- **YouTube Player** — Floating 16:9 theatre with `postMessage` playback controls (`Play/Pause`, `±10s`, `Mute`, `Bigger/Smaller`, custom link loader).
- **Spatial Browser & Air Keyboard** — Floating web view with presets (Wikipedia, Maps, OpenStreetMap, Hacker News) wired to a 3D QWERTY keyboard for URLs, YouTube links, and stock tickers.
- **Spotify & Live Markets** — Embedded Spotify playlists + TradingView dark market/crypto/forex widgets.
- **Clock & Live Weather** — Real-time local forecast powered by Open-Meteo and BigDataCloud reverse geocoding (zero API keys).
- **Room vs. Space Mode** — Switch between live camera passthrough and a procedural 3D starfield & nebula environment.
- **Iron Man HUD & Camera Filters** — Toggleable Mark VII targeting reticle, corner brackets, live heading telemetry, cyan **Hand Glow** skeleton, **Holo Wireframe** 3D mode, and 6 GPU camera filters (`Normal`, `Cyber`, `Thermal`, `Neon`, `Night`, `Mono`).
- **Interactive 3D Objects** — Spawn and spin WebGL models (**Arc Reactor**, Planet with orbiting moon, Rocket with animated flame, Torus Knot, Crystal, Donut).
- **3D Air Draw** — Sketch glowing neon strokes in mid-air (hand size controls depth) or directly onto floating panels, with Free/Line modes, Undo, and optional persistence.
- **Pop Game** — 60-second AR balloon popper using your tracked fingertips or screen taps, with local high-score saving.
- **PS5 / Mac Cast (`cast.html`)** — Stream PS Remote Play (or any desktop window) from Chrome on your Mac to your phone over local Wi-Fi via WebRTC + PeerJS using a 4-digit pairing code.
- **Mixed-Reality Snapshot** — Capture your camera/space view, floating screens, 3D objects, air drawings, and hand skeleton into a single shareable `ansh-vision.jpg`.

---

## How It Works Under the Hood

```text
Rear Camera (getUserMedia) ──▶ Downscaled 256px Canvas ──▶ MediaPipe HandLandmarker (GPU/CPU)
        │                                                            │
        ▼                                                            ▼
Live Passthrough (<video>) ◀── Gyroscope (DeviceOrientation) ──▶ Gesture & Cursor Engine
                                         │                           │
         ┌───────────────────────────────┴───────────────────────────┘
         ▼                               ▼                           ▼
  Three.js CSS3DRenderer         Three.js WebGLRenderer       2D Canvas Overlays
  (Floating Glass Panels         (3D Models & Balloons)       (#fx Air Draw & #hands
   + 2D #flatLayer Touch)                                      hidden when idle)
```

### Architecture & Tech Stack
- **Rendering:** [Three.js `0.160.0`](https://threejs.org/) (`CSS3DRenderer` for DOM/iframe panels + `WebGLRenderer` for 3D geometry).
- **Computer Vision:** [`@mediapipe/tasks-vision` `0.10.14`](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) running locally in the browser with adaptive inference pacing so UI and gyroscope motion stay responsive.
- **Spatial Anchoring:** `DeviceOrientationEvent` (`YXZ` Euler to Quaternion slerp with hysteresis deadzone to prevent sensor micro-jitter).
- **P2P Streaming:** [PeerJS `1.5.4`](https://peerjs.com/) WebRTC signaling + H.264 SDP preference for hardware-decoded low-latency casting.
- **Performance Controls:** Built-in **`Hands: 2` / `Hands: 1 (fast)`** and **`Pause hands`** toggles in **Menu → Screens**, plus **`⚡ Game mode`** in PS5 Cast.

---

## Quick Start

1. Open **https://axxnsh.github.io/Ansh-Vision/** on your phone (Safari on iOS or Chrome on Android).
2. Tap **Start** and grant **Camera**, **Motion**, and **Location** (optional, for weather) permissions.
3. Wait a few seconds for the ~8 MB MediaPipe hand-tracking model to load.
4. Show your hand to the rear camera or use touch controls directly — open **Menu** anytime to spawn apps, switch to **Space**, draw in mid-air, or toggle **`Hands: 1 (fast)`**.

### Repository Structure

```text
Ansh-Vision/
├── index.html   # Complete mixed-reality app (UI, Three.js, MediaPipe, gestures, games)
├── cast.html    # WebRTC screen/PS5 Remote Play sender page for desktop/Mac
├── README.md    # Project overview & architecture guide
├── LICENSE      # MIT License
└── .nojekyll    # Serves static assets directly on GitHub Pages
```

---

## License & Credits

Released under the **MIT License** — see [`LICENSE`](./LICENSE).  
Based on the original open-source `SK-Vision` browser MR concept by `Sudhakaran_roni`, customized and performance-tuned under **Ansh Vision**.
