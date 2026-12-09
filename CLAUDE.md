# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris on HTML5 Canvas. No dependencies, no package.json, no build, lint, or test tooling. User-facing text (README, UI strings, overlay messages) is in Spanish — keep it that way.

## Running

- `open index.html` (macOS), or serve statically: `python3 -m http.server 8000` → http://localhost:8000
- No automated tests; verify changes by playing in the browser.

## Architecture

All logic lives in `game.js` (single classic script, `'use strict'`, no modules). It grabs DOM elements by id from `index.html` at load time, so renaming ids requires editing both files.

- **State**: module-level `let` globals (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `dropAccum`, `animId`…). `init()` resets everything and is also the restart handler.
- **Board**: `ROWS × COLS` matrix; each cell is `0` or a piece type index 1–7 (8 = `BOMB` exists only as the falling piece; it is never merged). The same index is the value inside `PIECES[type]` shapes and the key into `COLORS`, so these three must stay aligned.
- **Pieces**: square matrices; rotation is `rotateCW` (transpose + reverse) with simple wall kicks in `tryRotate` (x offsets 0, -1, 1, -2, 2). Only clockwise rotation exists.
- **Collision**: `collide(shape, ox, oy)` is the single source of truth for movement, rotation, ghost (`ghostY`), and spawn/game-over checks. Cells with `y < 0` are allowed.
- **Loop**: `requestAnimationFrame` loop accumulates `dt` into `dropAccum`; gravity step when it exceeds `dropInterval`. Pause/game-over cancel the frame via `animId`; unpausing restarts `loop`.
- **Lock sequence**: `lockPiece()` → `merge()` → `clearLines()` (scoring, level, speed) → `spawn()` (game over if new piece collides). If `current.type === BOMB`, `explode()` clears the 3×3 area around it instead of merge/clearLines (no score, no gravity on cells above) and sets `explosion` for a ~200ms flash drawn in `draw()`.
- **Scoring**: `LINE_SCORES[cleared] * level`; soft drop +1/row, hard drop +2/row. Level = `floor(lines/10)+1`; `dropInterval = max(100, 1000 - (level-1)*90)`.
- **Rendering**: full redraw each frame in `draw()` (grid, board, ghost at alpha 0.2, current piece). Next-piece preview drawn only on `spawn()` via `drawNext()` into a 4×4 / 120px canvas.

## Gotchas

- Changing `COLS`, `ROWS`, or `BLOCK` requires updating `<canvas id="board">` width/height in `index.html` (`COLS*BLOCK` × `ROWS*BLOCK`).
- Adding a piece type: extend `PIECES` and `COLORS` together; `randomPiece()` picks uniformly from `PIECES.length - 1` types. The bomb is drawn specially by `drawBomb()` (called from `drawBlock`).
- `updateHUD()` must be called after score/lines/level changes; the DOM isn't reactive.
