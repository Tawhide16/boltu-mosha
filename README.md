# BOLTU MOSHA 🦟🔫

An endless cartoon mosquito-shooter web game built with HTML5 Canvas, Web Audio API, and interactive power-up mechanics.

![BOLTU MOSHA Screenshot](./assets/screenshot.png)

## ✨ Features

- **Cursor-Tracking Character**: The character lying in bed dynamically turns and tilts his head to follow your cursor or touch aim in real time.
- **Retro TV Start Menu**: Features 4 synced retro CRT TVs on the start screen playing the intro video with a single shared audio track and sound toggle.
- **Three Speed Modes**: Choose between `SLOW`, `MEDIUM`, and `HIGH` mosquito speeds.
- **Interactive Power-Up Cards**:
  - **CAGE CATCH**: Launches a cage at the mosquito and traps it inside for a **15-second** countdown. Shoot and eliminate it before it escapes!
  - **MOSQUITO CARD (Freeze)**: Freezes all mosquitoes in place for **8 seconds** with an icy frost effect so you can line up easy shots.
  - **AKKA 47**: Equips a rapid-fire AK-47 for **10 seconds** with automatic bullets, muzzle flash, recoil, and synthesized gunshot audio.
- **Desktop & Mobile Friendly**: Supports mouse aiming, touch drag-and-release, `Space`/`Enter` to fire, `F` for fullscreen, and `P`/`Esc` to pause.

## 🚀 Run Locally

Serve the project folder with any static HTTP server (or Node.js):

```powershell
npx serve .
```

Then open `http://localhost:3000` (or `http://localhost:8080`) in your browser.

## 📦 Tech Stack

- Vanilla HTML5, CSS3, JavaScript (`<canvas>` 2D)
- Web Audio API for sound effects and synthesized weapon audio
- Zero build step — ready for static hosting on **Vercel**

---

Made by **Tawhide Hasan Bejoy**
