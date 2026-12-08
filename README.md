# NeonSnake 🐍

A classic Snake game with a neon glow — in **one file**. No build step, no
libraries, no dependencies: just open `index.html` in any browser.

## Play

Open `index.html` locally, or play it live on GitHub Pages:

**https://cyb3rl00m.github.io/neonsnake/**

## How to play

| Action | Controls |
|---|---|
| Move | Arrow keys or WASD |
| Move (touch) | Swipe in any direction |
| Pause / resume | `P` or `Esc` |
| Start / restart | `Space` or tap |

- Eat the glowing pink food: **+1 length, +10 points**.
- Every 5 foods the snake speeds up.
- Hitting a wall or yourself ends the game.
- Your best score is saved in `localStorage` and shown as **BEST**.

## Features

- **Single file** — the entire game (HTML, CSS, JS) lives in `index.html`
- **Vanilla JavaScript + canvas** — no frameworks, no libraries, no bundler
- **20×20 grid** that scales to any window size
- **Keyboard + touch controls** with swipe support and no self-reversal
- **Neon aesthetic** — dark background, glowing snake and food (`shadowBlur`),
  particle burst when eating
- **Four screens** — start, playing, pause, game over
- **Persistent high score** via `localStorage` (safely wrapped in `try/catch`)

## Tech notes

- Fixed-timestep game loop driven by `requestAnimationFrame`
- Speed increases by 10% per 5 foods, clamped at a minimum tick time
- Responsive canvas re-lays out the board on every `resize`

## Development

Syntax-check the inline JavaScript without a browser:

```sh
.zeus/verify
```

This extracts the `<script>` block into a temp file and runs `node --check`
on it.
