# 🌫️ Sisli Patika — 3D Interactive Classroom & Presentation Quiz Game

**Sisli Patika** is a zero-install, real-time multiplayer 3D quiz game built with **Unity 6 (URP / WebGL)** and **HTML5 Mobile Controllers**, inspired by Kahoot and Jackbox. Presenters create custom quizzes in the browser and project the 3D world on a screen while up to **50+ players** join instantly from their phones by scanning a dynamic QR code — no app download required.

### 🎮 [Play Live Demo → https://yuarum.github.io/Sisli-patika/](https://yuarum.github.io/Sisli-patika/)

---

## ✨ Key Features

- **Zero-Install Multiplayer (50+ Players):** Players scan a dynamically generated QR code on the projector screen and answer directly from their mobile browser (`play.html`), seeing both the live question text and A/B/C/D options on their phone.
- **Dynamic Question Editor (`edit.html`):** Anyone can author custom quizzes (with Turkish UTF-8 support), save them under a 4-digit room code, reload/edit existing quizzes by code, export/import `.json`, and launch the 3D game directly with one click.
- **4 Switchable Procedural 3D Biomes / Themes:**
  1. **Misty Path (Sisli Patika):** Winding woodland dirt trail, glowing lanterns, soft Perlin-noise feathered mist that parts smoothly left/right as the scout walks forward.
  2. **Autumn Lake:** Voxel lily pads on a shimmering lake blanketed by procedurally generated 3D maple leaves.
  3. **Frozen Lake:** Faceted rocky islands, wind-swept snow drifts, falling crystal snowflakes, and animated ice-crack & shatter effects on wrong answers.
  4. **Sky Temple:** Rising white marble & gold-ringed pillars floating among drifting cartoon clouds.
- **3D Player Arena & Crowd Physics:**
  - Cute colorful scout avatars with overhead nameplates and idle "thinking" animations.
  - **Fibonacci Spiral Crowd Mode:** Automatically adapts character scale and spacing for up to 50+ simultaneous players without overlapping.
  - Parabolic `AnimationCurve` jumping (physics-free & deterministic), collapsing wrong-answer platforms (no elimination — everyone respawns for the next question!), camera shake, and an animated Top-3 scoreboard + 3D final podium.
- **Speed-Based Scoring:** Rewards faster correct answers (`points × remaining seconds`).
- **Built-in Bot Stress Testing:** Press `F1` anytime to spawn 5 AI bot players for instant solo demos or load testing.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    Editor["Web Question Editor\n(edit.html)"] -->|PUT /quizler/CODE.json| FB[(Firebase Realtime DB\nREST API)]
    Unity["Unity 6 WebGL 3D Game\n(Projector / PC)"] <-->|GET quiz & answers\nPUT room state| FB
    Unity -->|Dynamic QR Code\n?oda=CODE| Phone["Mobile Web Controller\n(play.html x 50+ Phones)"]
    Phone <-->|GET room state\nPUT player & answer| FB
```

## 🛠️ Tech Stack

- **Game Engine:** Unity 6 (`6000.3.11f1`), Universal Render Pipeline (URP), C#, WebGL (chunked async loader)
- **Procedural Graphics:** Custom runtime mesh generators (maple leaves, faceted boulders, snow drifts, snowflakes, cartoon clouds) & procedural Perlin-noise soft fog textures
- **Backend / Realtime Sync:** Lightweight Firebase Realtime Database REST API (zero heavy native SDKs)
- **Web Frontend:** Responsive vanilla HTML5 / CSS3 / JavaScript (mobile-first touch UI, retry-safe answer submission, jittered polling)

---

> *Note: This public repository hosts the compiled WebGL build and showcase documentation. The Unity C# source repository is kept private.*
