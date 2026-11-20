# 2048 — Specification

A single-file browser clone of 2048. Deliberately bare: everything in this document is
required, and anything not in this document is out of scope. See
[Out of scope](#12-out-of-scope) for the explicit exclusion list.

## 1. Deliverable

- One file: `index.html`, at the repository root.
- All CSS in a single `<style>` block, all JavaScript in a single `<script>` block, both inline.
- No dependencies: no frameworks, no libraries, no build step, no external fonts, images,
  icons, or network requests of any kind. Opening the file directly (`file://`) must work.
- Plain ES2020+ JavaScript. No modules, no transpilation.
- `<!doctype html>`, `<html lang="en">`, `<meta charset="utf-8">`,
  `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- Document title (browser tab only): `2048`.
- Target: current evergreen desktop and mobile browsers (Chrome, Edge, Safari, Firefox).
  No legacy or IE support, no polyfills.

## 2. Game rules

- Board is 4x4. Cells are either empty or hold a tile with a power-of-two value.
- A new game starts with exactly 2 tiles, each placed in a random empty cell, each
  valued 2 with probability 0.9 and 4 with probability 0.1.
- A move is one of four directions: up, down, left, right.
- On a move, every tile slides as far as possible in that direction:
  - Two tiles of equal value that collide merge into one tile of double the value.
  - A tile produced by a merge cannot merge again during the same move.
  - Merges resolve from the leading edge of the move direction backwards, so a row
    `[2, 2, 2, 2]` moved left becomes `[4, 4, 0, 0]`, not `[8, 0, 0, 0]`.
    A row `[4, 2, 2, 0]` moved left becomes `[4, 4, 0, 0]`.
- A move is **valid** if it changes the board (any tile moves or any merge happens).
  - After a valid move, exactly one new tile spawns in a random empty cell:
    value 2 with probability 0.9, value 4 with probability 0.1.
  - An **invalid** move changes nothing: no tile moves, no tile spawns, score is
    unchanged, and the board shakes (section 8).
- Score starts at 0. Each merge adds the value of the tile it produces
  (two 64s merging adds 128). Nothing else changes the score.
- **Win:** the first time a tile reaches 2048, the win message appears (section 7).
  Play continues normally — no input is blocked, no prompt is shown, and the player may
  keep merging to 4096 and beyond. The win message is shown at most once per game.
- **Game over:** after a spawn, if there are no empty cells and no two orthogonally
  adjacent tiles share a value, the game is over. The game-over message appears
  (section 7) and all directional input is ignored until a new game is started.
  If the game ends after a win, the game-over message replaces the win message.
- **New game** resets the board, sets score to 0, clears any message, and clears the
  win and game-over states. Best score is preserved. There is no confirmation step.

## 3. Controls

Three input methods, all equivalent:

1. **Arrow keys** — `ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight`.
2. **WASD** — `w`/`W`, `a`/`A`, `s`/`S`, `d`/`D`.
3. **Touch swipe** — on the board only.
   - A swipe is recognized when the touch travels at least 30px from its start point.
   - The axis with the larger absolute delta wins; the sign gives the direction.
   - Movement under 30px on both axes is ignored.
   - The board sets `touch-action: none`; `body` sets `overscroll-behavior: none`,
     so swiping the board never scrolls the page or triggers pull-to-refresh.

Key handling:

- The eight game keys call `preventDefault()` so arrow keys never scroll the page.
- Keypresses with `ctrl`, `alt`, `meta`, or `shift` held are ignored.
- Key auto-repeat (holding a direction) is accepted and produces repeated moves.
- Input is never locked during an animation. A move that arrives mid-animation applies
  immediately and tiles re-target from wherever they are.

There are no on-screen direction buttons and no keyboard shortcut for New game.

## 4. Layout

Single centered column, in this vertical order:

1. **HUD row** — score and best boxes on the left (side by side), New game button on the
   right, vertically aligned on one row. Below 360px of column width the button wraps to
   its own row, right-aligned.
   - Score box: label `score` above the value.
   - Best box: label `best` above the value.
   - Labels are lowercase. Values are integers, no thousands separators.
   - Button label: `New game`.
2. **Message line** — one line of centered text, directly above the board. Empty during
   normal play, but its height is always reserved so the board never shifts (section 7).
3. **Board** — the 4x4 grid.

Nothing else is on the page: no title or heading, no instructions, no footer, no links.

Sizing:

- Column width: `min(92vw, 460px)`, horizontally centered, with vertical padding of 24px.
- Board is square (`aspect-ratio: 1 / 1`) and fills the column width.
- Board padding and the gap between cells are both 2.6% of the board width.
  Each cell is 21.75% of the board width; cell `n` (0-indexed) starts at
  `2.6% + n * 24.35%` on each axis. All tile geometry is expressed in percentages so
  the board scales with no JavaScript measurement.
- Tile number sizes use container query units on the board
  (`container-type: inline-size`): 7.2cqw for 1–2 digits, 5.8cqw for 3 digits,
  4.6cqw for 4 or more digits.

## 5. Visual design

### Palette — "Cosmic drift"

| Surface | Color |
| --- | --- |
| Page background | `#091022` |
| Board background | `#14203c` |
| Empty cell | `#1d2a4b` |
| Score / best box background | `#14203c` |
| Score / best label text | `#8da2c7` |
| Score / best value text | `#e8f0fb` |
| Button background | `#1d2a4b` |
| Button background (hover) | `#24345a` |
| Button text | `#d2dcf0` |

Tile colors, with the text color used on each:

| Value | Tile | Text |
| --- | --- | --- |
| 2 | `#28385e` | `#c9d6ee` |
| 4 | `#2f446f` | `#d2dcf0` |
| 8 | `#385486` | `#dde5f4` |
| 16 | `#40659c` | `#e6edf8` |
| 32 | `#4777b1` | `#edf2fa` |
| 64 | `#4e8ac2` | `#f2f6fc` |
| 128 | `#4f9cc9` | `#0b2a33` |
| 256 | `#52aec6` | `#0c2a2c` |
| 512 | `#5cbfbc` | `#0c2a2c` |
| 1024 | `#70ceb0` | `#0c2a24` |
| 2048 and above | `#8ddcae` | `#0d2a1e` |

Tiles 2 through 64 carry light text; 128 and above carry dark text. 4096, 8192, and
any higher value reuse the 2048 tile and text colors exactly.

### Galaxy background

Pure CSS, no images. On `body`:

- Background color `#091022`, plus two soft radial glows, `background-attachment: fixed`:
  - `radial-gradient(900px 600px at 18% 12%, rgba(78,138,194,0.18), transparent 70%)`
  - `radial-gradient(700px 500px at 82% 78%, rgba(124,96,196,0.16), transparent 70%)`
- A star layer on `body::before`: `position: fixed; inset: 0; pointer-events: none`,
  built from three tiled one-pixel radial gradients at different sizes and opacities
  (roughly `rgba(255,255,255,0.45)`, `0.30`, `0.22`) with background sizes around
  `190px 210px`, `150px 170px`, and `230px 250px`, so the field looks irregular.
- Game content sits above the star layer.

### Rounded / beveled objects

- Corner radii: board 16px, cells and tiles 12px, score boxes and button 10px.
- Tiles get a bevel from layered shadows — a bright inset highlight along the top edge,
  a dark inset along the bottom edge, and a small outer drop shadow:
  `inset 0 1.5px 0 rgba(255,255,255,0.16)`, `inset 0 -2px 0 rgba(0,0,0,0.22)`,
  `0 2px 4px rgba(0,0,0,0.30)`.
- Empty cells are inset instead of raised: a faint top highlight
  (`inset 0 1px 0 rgba(255,255,255,0.04)`) and no outer shadow.
- The board is recessed: `inset 0 2px 6px rgba(0,0,0,0.35)`.
- Score boxes and the button use the tile bevel at reduced strength.

### Typography

- One family throughout, a system sans stack:
  `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`.
- Tile numbers: weight 700, centered horizontally and vertically.
- Score and best values: weight 700. Labels: weight 600, lowercase, letter-spacing 0.04em,
  about 60% of the value's size.
- Message line and button: weight 600.

## 6. Animation

Timing is "standard" pacing:

| Animation | Duration | Easing |
| --- | --- | --- |
| Tile slide | 150ms | `ease-in-out` |
| Merge pop | 200ms | `ease-out` |
| Spawn scale-in | 120ms | `ease-out` |
| Invalid-move shake | 180ms | `ease-in-out` |

Implementation:

- Tiles are absolutely positioned elements inside the board, placed with
  `transform: translate(x%, y%)` derived from their column and row.
- Each tile keeps a stable identity across moves, so changing its target position lets a
  CSS `transition` on `transform` animate the slide.
- On a merge, both source tiles slide onto the destination cell; when the slide finishes,
  they are replaced by the merged tile, which plays the merge pop
  (scale 0.9 → 1.06 → 1).
- The newly spawned tile appears after the slide completes, playing the spawn scale-in
  (scale 0.5 → 1, opacity 0 → 1).
- No other element animates. There are no transitions on color, score, or layout.

## 7. Messages

A single message line above the board, with these states:

| State | Text |
| --- | --- |
| Normal play | empty |
| Reached 2048 (first time this game) | `You win!` |
| Game over | `Game over!` |

- The win message persists for the rest of the game; it is replaced by `Game over!` if
  the game ends, and cleared by New game.
- Message colors: win `#8ddcae`, game over `#a8bcd8`.
- The line keeps its height when empty so the board never moves.

## 8. Invalid move feedback

On a direction input that cannot change the board, the board element plays a shake:
a horizontal nudge of ±6px, two cycles, 180ms total. Nothing else changes — no spawn,
no score change, no message. Repeated invalid inputs restart the shake from the beginning.

## 9. Persistence

- Only the best score is persisted, in `localStorage` under the key `inclass2048.best`.
- Best score is the maximum score reached across all games in this browser. It updates
  as soon as the current score exceeds it, not only at game over.
- The board and current score are **not** saved. Reloading the page always starts a fresh
  game; the best score survives.
- All `localStorage` access is wrapped in `try`/`catch`. If storage is unavailable
  (private browsing, blocked storage), the best score works for the session and is not
  persisted. No error is shown to the player.

## 10. Accessibility

Minimal, no extra UI:

- New game is a real `<button>`, reachable and activatable by keyboard.
- The message line has `aria-live="polite"` so wins and losses are announced.
- Tile numbers render at 18.66px bold or larger at every supported width, so the WCAG AA
  threshold for them is 3:1; every tile in section 5 clears it. All other text (labels,
  values, button, messages) clears 4.5:1.
- A visible focus ring on the button (a 2px outline in `#4e8ac2`, offset 2px).

## 11. Assumptions made while specifying

These were not explicitly requested and can be struck without affecting anything else:

- The 120ms spawn scale-in (section 6). Without it a new tile appears abruptly while
  other tiles are still sliding, which reads as a merge artifact.
- The reserved height on the empty message line (section 7), to prevent the board from
  shifting when a message appears.
- The accessibility items in section 10.
- The exact shake geometry (±6px, two cycles) and the focus ring color.

## 12. Out of scope

Explicitly **not** part of this project. None of these should be built:

- Undo, redo, or move history
- On-screen direction buttons or any mouse/click-to-move control
- A page title, heading, logo, byline, instructions, footer, or links
- Any modal, overlay, dialog, or confirmation (including on New game)
- A win overlay with "Keep going" — play simply continues
- Sound or haptics
- Theme switching, light mode, or any color customization
- Configurable board size, difficulty, or starting tiles
- Saving or resuming a game in progress
- Move counter, timer, turn count, tile-value legend, or statistics
- Leaderboards, accounts, sharing, or any network feature
- Animations beyond the four in section 6
- Keyboard shortcuts other than the eight movement keys
- Automated tests, linters, formatters, CI, or a package manager
- Service worker, offline manifest, PWA install, or analytics
- Any additional file: no separate CSS or JS file, no README, no images, no favicon file

## 13. Acceptance checklist

The build is done when all of the following hold:

1. `index.html` is the only file added, opens from the filesystem, and makes no network requests.
2. A new game shows exactly two tiles, each a 2 or a 4.
3. Arrow keys, WASD, and touch swipes all move tiles; arrow keys do not scroll the page.
4. `[2, 2, 2, 2]` moved left becomes `[4, 4, 0, 0]` and scores 8.
5. `[4, 2, 2, 0]` moved left becomes `[4, 4, 0, 0]` and scores 4.
6. Every valid move spawns exactly one tile; no invalid move ever spawns one.
7. An invalid move shakes the board and changes nothing else.
8. Tiles visibly slide to their destinations; merged tiles pop; spawned tiles scale in.
9. Reaching 2048 shows `You win!` above the board, and play continues unblocked.
10. A full board with no adjacent equal pairs shows `Game over!` and ignores direction input.
11. New game clears the board, score, and message, and leaves best score untouched.
12. Best score survives a page reload; the board and score do not.
13. Tiles above 2048 render in the 2048 colors.
14. The layout is usable from 320px wide up, with the board square and never overflowing.
15. Colors match section 5 exactly.
