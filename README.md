# Pick the Right Animation Tool

<img src="assets/banner.jpg" alt="Pick the Right Animation Tool" width="770">

**One decision table, seven firm rules: the simplest code-based animation tool for every scene of your video, and every frame drawn as a pure function of time.**

*Claude Code skill: a decision guide with no code*

Describe a scene and Claude names one tool for it: Python + ffmpeg by default, Manim for formulas, PixiJS for particles, Rapier for falling objects, Three.js for a 3D orbit. It checks what is installed and asks before installing only what that scene needs.

**Needs:** Claude Code to ask the questions. Building the scenes needs Python 3 and ffmpeg, plus Manim, LaTeX, Node.js or a headless browser only for the scenes that use them. Details in [Requirements](#requirements).

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-blueviolet)
![Default: Python + ffmpeg](https://img.shields.io/badge/default-Python%20%2B%20ffmpeg-informational)

## Try it in two steps

There is no code to run: the skill is the [decision table](#decision-table) and the [rules](#rules). You can read the table and pick a tool yourself, or let Claude do it.

1. Put the skill in your Claude skills folder:

   ```bash
   git clone https://github.com/jenny-gecglr/pick-the-right-animation-tool.git ~/.claude/skills/pick-the-right-animation-tool
   ```

2. Start Claude Code and describe one scene:

   ```text
   This scene shows boxes falling onto a table. What do we use?
   ```

By the table, that scene goes to Rapier, while its captions and transitions stay in Python + ffmpeg. See the [example conversation](#example-conversation).

**Contents:** [Why](#why-this-exists) · [What makes it different](#what-makes-it-different) · [Decision tree](#decision-tree) · [Decision table](#decision-table) · [Examples](#examples) · [Rules](#rules) · [Why deterministic](#why-deterministic) · [Requirements](#requirements) · [Install](#install) · [Example prompts](#example-prompts) · [Example conversation](#example-conversation) · [FAQ](#faq) · [Limitations](#limitations) · [Credits](#credits) · [License](#license)

## What's new in v1.2.0

- **The default tool changed.** Text, numbers, charts, transitions, overlays and captions now go to **Python + ffmpeg**. Manim, PixiJS, Rapier and Three.js keep their places in the table.
- The ready-made block table, the version pin and the other parts that belonged to the previous default were removed or rewritten.

Earlier versions: see the GitHub Releases page.

## Why this exists

Code-driven video offers many tools, and choosing wrongly wastes hours: a physics engine for a simple fall, a 3D engine for a flat chart, a particle system where an overlay would do. This skill gives Claude one decision table and a few firm rules, so every scene gets the simplest tool that works.

## What makes it different

These are the author's own rules, found by building code-driven videos:

- **Simplest tool first.** Python + ffmpeg is the default. Physics, 3D and particle engines are only for scenes that truly need them, which keeps previews light.
- **One tool per scene.** Tools mix in one video, but each scene gets exactly one, so nothing is built twice.
- **Deterministic by design.** Every frame is a pure function of time: no clock reads, no unseeded randomness, no network. Any frame can be requested at any moment and always looks the same.
- **Preview before render.** Rendering is expensive, so you decide when it happens.
- **Readable by rule.** Text is at least 28 px with at least 3:1 contrast, and nothing sits unchanged for more than 3 seconds unless it is a marked hold.
- **Installs on demand.** The skill checks what is installed and asks before installing only what a scene needs.

## Decision tree

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Georgia, serif","primaryColor":"#1F3026","primaryTextColor":"#C7B3A3","primaryBorderColor":"#8F8E66","lineColor":"#8F8E66","tertiaryTextColor":"#C7B3A3","edgeLabelBackground":"#1F3026"}}}%%
flowchart LR
    S["A scene"] --> Q1{"What is in it?"}
    Q1 -- "numbers, text, charts" --> H["Python + ffmpeg"]
    Q1 -- "formulas" --> M["Manim"]
    Q1 -- "particles" --> P["PixiJS"]
    Q1 -- "falling objects" --> R["Rapier"]
    Q1 -- "3D orbit" --> T["Three.js"]
    Q1 -- "anything else" --> H
    classDef base fill:#1F3026,stroke:#8F8E66,color:#C7B3A3,stroke-width:1.5px
    classDef ask fill:#582377,stroke:#A3787B,color:#E6D9CC,stroke-width:1.5px
    classDef t1 fill:#C7B3A3,stroke:#8F8E66,color:#1D0C15,stroke-width:1.5px
    classDef t2 fill:#8F8E66,stroke:#C7B3A3,color:#1D0C15,stroke-width:1.5px
    classDef t3 fill:#A3787B,stroke:#C7B3A3,color:#1D0C15,stroke-width:1.5px
    classDef t4 fill:#77732C,stroke:#C7B3A3,color:#F2E8DD,stroke-width:1.5px
    classDef t5 fill:#D6C4B5,stroke:#8F8E66,color:#1D0C15,stroke-width:1.5px
    class S base
    class Q1 ask
    class H t1
    class M t2
    class P t3
    class R t4
    class T t5
```

## Decision table

| What is in the scene | Tool | How |
|---|---|---|
| Numbers, counters, charts, text, transitions, overlays, captions | **Python + ffmpeg** | Main editing tool. Python builds the scenes (and draws what ffmpeg cannot, such as a chart or a counter, frame by frame); ffmpeg does text (`drawtext` or subtitles), overlays (`overlay`), transitions (`xfade`) and encoding. |
| Math formulas, equations, diagram drawing | **Manim** | Render a clip with `manim render -qh scene.py Scene` and join it with the other scenes with ffmpeg. Formula typesetting needs LaTeX. |
| Explosions, particles, sparks, smoke, confetti | **PixiJS** (v8) | 2D WebGL canvas, drawn in a browser from the time of each frame, with seeded randomness. Save the frames and join them with ffmpeg. |
| Heavy objects falling, collisions, piles | **Rapier** (2D/3D physics) | The simulation is pre-computed with a fixed step (for example 1/30 s) and read back by time. |
| Camera orbiting a machine or model (3D) | **Three.js** | 3D canvas drawn in a browser from the frame time, for the length of the scene. The saved frames become the clip with ffmpeg. |

## Examples

| Scene | Tool | Why |
|---|---|---|
| A counter rising from 0 to 1 million with captions | Python + ffmpeg | Numbers and text are its core job. |
| The quadratic formula appearing line by line | Manim | A formula on screen. |
| Confetti bursting at the end of a video | PixiJS | A custom particle effect. |
| Boxes dropping onto a table and tumbling | Rapier | Real collisions. |
| The camera circling an engine | Three.js | A 3D orbit. |
| A simple slide-in of a title | Python + ffmpeg | No physics or 3D needed. |

## Rules

1. **Start with Python + ffmpeg.** Most scenes (illustrations with narration, transitions and captions) need nothing else. The other tools are for graphics-heavy scenes only.
2. **Formula on screen?** Use Manim.
3. **Physics not needed?** Skip Rapier; simple motion is easier with an easing function in Python or an ffmpeg expression.
4. **Simple 2D effect?** Try ffmpeg first (the `noise` filter for film grain, or an effect clip laid over with `overlay` or `blend`). Use PixiJS only for custom particles.
5. **No 3D needed?** Skip Three.js; it is heavy. Keep previews light on low-memory machines.
6. **Stay deterministic.** No `Date.now()`, no unseeded randomness, no network requests.
7. **Preview before rendering.** Rendering is expensive, so stay in preview and let the user decide when to render.

## Why deterministic

Every frame is drawn as a pure function of time (`t = frame number / frames per second`). With no clock reads, no unseeded randomness and no network calls, any frame can be requested at any moment and always looks the same.

## Requirements

Everything below is checked on the first run, and the skill offers to install only what a scene needs (it always asks first).

| Needed | For | How it is set up |
|---|---|---|
| Python 3, ffmpeg and ffprobe | The main editing work (always) | Install from python.org and ffmpeg.org, then open a new terminal |
| Manim (Python) | Formula scenes | `pip install manim` |
| LaTeX | Formula typesetting (`MathTex`) in Manim | Ask first; text and shapes work without it |
| Node.js, PixiJS, Rapier, Three.js | Particle, physics and 3D scenes | Install Node.js, install the libraries once with npm in a shared tools folder, copy the built file into the project's `lib/` |
| A headless browser (for example Playwright for Python) | Saving frames from browser-drawn scenes | `pip install playwright`, then `playwright install chromium` |

Versions this skill was tested with (check the current releases before relying on them): Three.js 0.187, PixiJS 8.23, Rapier 0.21 (the `-compat` npm build), Manim 0.22. Install the libraries once in a shared tools folder and copy the library's built JavaScript file into each project's `lib/` folder, so projects load nothing from the network.

## Install

```bash
git clone https://github.com/jenny-gecglr/pick-the-right-animation-tool.git ~/.claude/skills/pick-the-right-animation-tool
```

Or download the folder and place it at `~/.claude/skills/pick-the-right-animation-tool`.

## Example prompts

- "How should we build this scene with an equation on screen?"
- "I want an explosion of confetti at the end. Which tool?"
- "This scene shows boxes falling onto a table. What do we use?"

## Example conversation

```text
You:    This scene shows boxes falling onto a table. What do we use?
Claude: Rapier. Heavy objects falling and colliding need a physics engine. I
        will pre-compute the simulation with a fixed step (1/30 s), store the
        positions for every frame and read them back by time, so every frame
        stays deterministic. The captions and transitions in the same scene
        stay in Python + ffmpeg.
You:    And the title card with the formula at the end?
Claude: Manim for the formula, rendered as a clip and joined with the
        other scenes with ffmpeg. Formula typesetting needs
        LaTeX; it is not installed, so do you want me to use it anyway?
```

## FAQ

**Why is Python + ffmpeg the default?** Most scenes are illustrations with narration, transitions and captions, and it covers that without a second engine.

**Can I mix tools in one video?** Yes. The tool is chosen per scene; for example a Manim clip is joined with the other scenes with ffmpeg.

**When should I avoid Rapier or Three.js?** When the scene needs no physics or no 3D. Simple motion is easier in Python or ffmpeg, and Three.js is heavy.

## Limitations

- It is a decision guide: it picks the tool but does not build the scene for you.
- It ships no scripts, including none for saving frames from browser-drawn scenes.
- Formula scenes need a LaTeX install for formula typesetting.
- Versions listed above are the ones it was tested with and may need updating.

## Credits

The visual identity of this repository (its color palette and art direction) is the author's own. The banner illustration was generated with Google Flow (Nano Banana) from original prompts, and the lettering was added afterwards. The title is set in Cinzel Decorative, the script line in Pinyon Script and the subtitle in Cormorant Garamond, all under the SIL Open Font License. The tool icons on the banner are simple illustrations drawn for this project, not the official logos of any tool.

## License

MIT. See [LICENSE](LICENSE).
