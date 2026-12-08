# BRICKBREAK

A free, open-source brick-breaker (Breakout-style) arcade game. Pure HTML/CSS/JS in a **single file** — no build step, no dependencies, no ads, no install.

## Games in this repo

| Game | File | Description |
|---|---|---|
| **BRICKBREAK** | `index.html` | The original: combo scoring, ball trail, paddle squash |
| **NEON BREAKER** | `neon-breaker.html` | Neon CRT-cabinet variant: screen shake, armored bricks, drop-pod power-ups |

## Play

Open `index.html` (BRICKBREAK) or `neon-breaker.html` (NEON BREAKER) in any modern browser. That's it.

Or enable **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root) to play both online.

## Controls

| Input | Action |
|---|---|
| Mouse / touch | Move paddle |
| `←` `→` or `A` `D` | Move paddle (keyboard) |
| `Space` / click | Launch ball |
| `P` / `Esc` | Pause |

## Features

- Endless levels with increasing speed, extra rows, and 2-hit armored bricks
- Power-ups: **W**ide paddle, **M**ulti-ball, **S**low motion, **+** extra life
- Combo scoring — chained brick hits without touching the paddle multiply points
- Juice: particle bursts, screen shake, ball trail, paddle squash, floating score text, damage flash
- Synthesized sound effects via WebAudio (no audio files)
- High score saved locally in your browser
- Fully responsive, works with mouse, keyboard, and touch

### NEON BREAKER extras

- Endless levels with rising difficulty, 2-hit armored bricks from level 4
- Power-up drop-pods: **M** multiball, **W** wide paddle, **S** slow motion, **+** extra life
- CRT cabinet look: scanlines, flicker, vignette, screen shake
- Same controls and zero-dependency single-file format

## License

MIT — free to play, fork, and modify.
