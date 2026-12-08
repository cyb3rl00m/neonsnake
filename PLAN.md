# PLAN — NeonSnake

Goal: Snake game in one file (index.html), vanilla JS + canvas, no libraries.

## Decisions
- 20×20 grid, canvas scaled to any window size.
- Controls: Arrow keys or WASD; swipe on touch; snake can't reverse into itself.
- Food: +1 length, +10 points. Speed increases every 5 foods eaten.
- Wall or self hit = game over.
- Score + best score persisted in localStorage, wrapped in try/catch.
- Screens: start, playing, pause (P or Esc), game over (Space restarts).
- Neon look: dark bg, glowing snake/food (shadowBlur), simple particles on eat.
- Verify: `.zeus/verify` extracts inline JS with mktemp (default temp dir) and runs `node --check`.
- `.serena/` in .gitignore, never committed.

## Checklist
- [x] 1. PLAN.md + .gitignore committed
- [x] 2. index.html skeleton + canvas scaling + game loop (grid, snake, food, input, no-reverse)
- [x] 3. Screens (start/playing/pause/game over), score, best score localStorage try/catch
- [x] 4. Neon rendering + particles + touch swipe
- [x] 5. .zeus/verify script (mktemp + node --check), passing
- [x] 6. Final verify + commit

## Notes
- Run: open index.html in browser. Verify: `.zeus/verify`.
