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
- **Board**: `ROWS × COLS` matrix; each cell is `0` or a piece type index 1–7. The same index is the value inside `PIECES[type]` shapes and the key into `COLORS`, so these three must stay aligned.
- **Pieces**: square matrices; rotation is `rotateCW` (transpose + reverse) with simple wall kicks in `tryRotate` (x offsets 0, -1, 1, -2, 2). Only clockwise rotation exists.
- **Collision**: `collide(shape, ox, oy)` is the single source of truth for movement, rotation, ghost (`ghostY`), and spawn/game-over checks. Cells with `y < 0` are allowed.
- **Loop**: `requestAnimationFrame` loop accumulates `dt` into `dropAccum`; gravity step when it exceeds `dropInterval`. Pause/game-over cancel the frame via `animId`; unpausing restarts `loop`.
- **Lock sequence**: `lockPiece()` → `merge()` → `clearLines()` (scoring, level, speed) → `spawn()` (game over if new piece collides).
- **Scoring**: `LINE_SCORES[cleared] * level`; soft drop +1/row, hard drop +2/row. Level = `floor(lines/10)+1`; `dropInterval = max(100, 1000 - (level-1)*90)`.
- **Records**: `localStorage['tetris-records']` = `{ top: [{name, score, lines, level, date}] (máx 5), bestCombo, maxLines }`, loaded/validated by `loadRecords()`, written by `saveRecords()`. On load `showStartScreen()` shows `#start-screen` (game doesn't start until "Jugar" → `startGame()` → `init()`; `started` flag gates keyboard input). `lockPiece()` tracks `combo` (consecutive line-clearing locks; best combo only counts ≥2) via `clearLines()`'s return value. `endGame()` → `showGameOverRecords()` updates bestCombo/maxLines and, if the score qualifies, shows `#name-form`; `saveName()` → `commitPending()` inserts and highlights the row; `init()` auto-saves an unsaved qualifying score as "Anónimo". Records are re-read from storage before each write. Render user names with `textContent` only.
- **Rendering**: full redraw each frame in `draw()` (grid, board, ghost at alpha 0.2, current piece). Next-piece preview drawn only on `spawn()` via `drawNext()` into a 4×4 / 120px canvas.

## Gotchas

- Changing `COLS`, `ROWS`, or `BLOCK` requires updating `<canvas id="board">` width/height in `index.html` (`COLS*BLOCK` × `ROWS*BLOCK`).
- Adding a piece type: extend `PIECES` and `COLORS` together and update the hardcoded `* 7` in `randomPiece()`.
- The global keydown handler ignores events from `<input>`/`<textarea>` so typing a name doesn't trigger game keys.
- `updateHUD()` must be called after score/lines/level changes; the DOM isn't reactive.
