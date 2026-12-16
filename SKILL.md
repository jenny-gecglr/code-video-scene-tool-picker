---
name: pick-the-right-animation-tool
description: Picks the right code-based animation tool for a video scene. Numbers, charts, text and transitions go to Python + ffmpeg; formulas to Manim; explosions and particles to PixiJS; falling or colliding objects to Rapier physics; orbiting 3D models to Three.js. Use when someone asks "how should we build this scene", or mentions formula, particle, physics, 3D or chart animation.
---

# Pick the Right Animation Tool

Choose one animation tool per scene. Default to the simplest tool that works.

## Decision table

| What is in the scene | Tool | How |
|---|---|---|
| Numbers, counters, charts, text, transitions, overlays, captions | **Python + ffmpeg** | Main editing tool. Python builds the scenes (and draws what ffmpeg cannot, such as a chart or a counter, frame by frame); ffmpeg does text (`drawtext` or subtitles), overlays (`overlay`), transitions (`xfade`) and encoding. |
| Math formulas, equations, diagram drawing | **Manim** | Python. Render a clip (`manim render -qh scene.py Scene`) and join it with the other scenes with ffmpeg. Formula typesetting (`MathTex`) needs a LaTeX install, so ask the user before using it if LaTeX is not installed; text and shapes work without it. |
| Explosions, particles, sparks, smoke, confetti | **PixiJS** (v8) | 2D WebGL canvas in a browser. Draw from the frame time (see Setup notes); use seeded randomness. |
| Heavy objects falling, collisions, piles | **Rapier** (2D/3D physics) | Pre-compute the simulation with a fixed step (for example 1/30 s), store positions per frame, then read them back by time. This keeps it deterministic. |
| Camera orbiting a machine or model (3D) | **Three.js** | 3D canvas in a browser. Drive it from the frame time (see Setup notes), for the length of the scene. |

## Setup check (first run)

Before picking a tool, check what is installed. For anything missing that the chosen tool needs, say what it is and what it is for, then **ask before installing**.

| Tool | Check | Install |
|---|---|---|
| Python 3, ffmpeg and ffprobe | `python --version`, `ffmpeg -version`, `ffprobe -version` | Install from python.org and ffmpeg.org, then open a new terminal |
| Manim (only for formula scenes) | `manim --version` | `pip install manim` |
| LaTeX (only for `MathTex` formulas) | `latex --version` | Ask first; text and shapes work without it |
| Node.js, PixiJS, Rapier, Three.js (only when a scene needs them) | `node --version`; the built file exists in the project's `lib/` folder | Install Node.js from nodejs.org, install the libraries once in a shared tools folder with npm, then copy the built JavaScript file into `lib/` |
| A headless browser, for example Playwright (only for browser-drawn scenes) | `python -m playwright --version` | `pip install playwright`, then `playwright install chromium` |

Install a tool only when a scene actually needs it. A project that only uses Python + ffmpeg needs nothing else.

## Rules

1. **Start with Python + ffmpeg.** Most scenes (illustrations with narration, transitions and captions) need nothing else. The other tools are for graphics-heavy scenes only.
2. **Formula on screen?** Use Manim.
3. **Physics not needed?** Skip Rapier; simple motion is easier with an easing function in Python or an ffmpeg expression.
4. **Simple 2D effect?** Try ffmpeg first (the `noise` filter for film grain, or an effect clip laid over with `overlay` or `blend`). Use PixiJS only for custom particles.
5. **No 3D needed?** Skip Three.js; it is heavy. Keep previews light on low-memory machines.
6. **Stay deterministic.** No `Date.now()`, no unseeded randomness, no network requests. Every frame is a pure function of time.
7. **Preview before rendering.** Rendering is expensive, so stay in preview and let the user decide when to render.

## Readability and memory rules (added after our trials)

1. On-screen text that must be read is **at least 28 px** at 1080 px height, with contrast **at least 3:1**.
2. **Nothing stays unchanged for longer than 3 seconds** (a deliberate hold is noted next to the scene).
3. **A section is not done until it is measured**: render a preview, check its length and look at frames from it for text size, contrast and unchanged stretches, and fix every warning you find. No "done" without measuring.
4. Close other applications before a render or a 4K job: a render may crash when memory is low.

## Setup notes

- Install the libraries once in a shared tools folder and copy the library's built JavaScript file into the project's `lib/` folder, so projects load nothing from the network.
- Versions this skill was tested with (check the current releases before relying on them): Three.js 0.187, PixiJS 8.23, Rapier 0.21 (the `-compat` npm build), Manim 0.22.
- The frame time is `t = frame number / frames per second`. A browser-drawn scene (PixiJS, Three.js) gets a function that draws the frame for a given `t`; each frame is saved as an image (for example with a headless browser) and ffmpeg joins them. Write that capture step for the scene.
