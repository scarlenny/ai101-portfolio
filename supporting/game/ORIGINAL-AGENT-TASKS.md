# Packet Paws: AGENT_TASKS.md (10 ordered tasks, v1.0 approved)

Build target: one self-contained `packet-paws/index.html` (inline CSS + vanilla JS + HTML5 Canvas). No libraries, CDNs, external fonts/images, fetch calls, build step or installs. Every task leaves the file runnable in Chrome from a local file.

**Conventions used by every task**
- Coordinates are `(row, col)`, 0-indexed from the top-left cell.
- Ports are a 4-bit mask: N=1, E=2, S=4, W=8. Rotation is 90° clockwise: N→E→S→W→N, i.e. `((m << 1) | (m >> 3)) & 15`. Rendering and logic both read the same mask; there is no separate "angle" value that could drift.
- Cell kinds: `router` (locked, fixed ports), `cat` (locked endpoint, one fixed port, fixed name), `cable` (`straight` / `elbow` / `tee`, rotatable), `block` (locked, no ports), empty (no ports).

---

### T1. Blank Canvas, game loop, CONFIG
**Goal:** A running skeleton everything else plugs into.
**Steps:** Create `index.html` with a `<canvas>`, a root container, and one commented `CONFIG` object at the top of the script holding every gameplay/feedback number (`moveBudgetByLevel`, `levelCompletePoints`, `unusedMoveBonus`, `connectionPulseMs`, `maxFrameDeltaMs`, colors, sizes). Add a `state` variable with the values `title | playing | paused | help | gameover | levelcomplete | campaignwin | credits`. Start a `requestAnimationFrame` loop that computes delta time, clamps it to `CONFIG.maxFrameDeltaMs`, and clears/draws a cream background.
**Acceptance checks:** Page opens with no console errors. The loop runs (a temporary frame counter or `performance.now()` log proves it, then is removed). Changing a CONFIG color visibly changes the background.
**Out of scope:** Tiles, input, menus.

### T2. Responsive Canvas and static board rendering
**Goal:** Draw a level board crisply at any size.
**Steps:** Size the canvas to its CSS box times `devicePixelRatio` on load and on `resize`. Compute a board layout (cell size, origin) that fits the space left between the HUD and the control bar, with no horizontal overflow at 360 px wide or in short landscape (e.g. 740×360). Draw cells with code-only art: cream tiles, teal cable strokes from cell center to each port edge, a router with antenna and lock icon, cat computers with a consistent cat face per name, crates for `block`. Labels ("Offline"/"Online") sit inside the cat cell away from its port edge so they never cover a cable port.
**Acceptance checks:** Level 1 renders with correct ports for every tile. Board stays sharp after browser zoom and on a high-DPI screen. No horizontal scrollbar at 360×640, 1280×800, 740×360.
**Out of scope:** Rotation, connectivity, input.

### T3. Rotation and connectivity logic
**Goal:** Real, data-driven connections.
**Steps:** Implement `rotateCW(mask)` and `computeConnectivity(level)`: BFS from the router; neighbors are only orthogonal, in-bounds cells; an edge exists only when the current cell has port `d` AND the neighbor has the opposite port; a `visited` set prevents infinite loops. Return the set of reached cells and the count of cats online. Render reached cables in a brighter teal with a thicker stroke plus small dots ("packets") along them; unreached cables use a dashed muted stroke. Cats: reached → smiling face + ✓ "Online"; unreached → sleepy face + "Offline".
**Acceptance checks:** Four rotations return any tile to its original mask. A matching pair connects; a one-sided port, a diagonal neighbor, and a `block` do not. A tee branches to both sides. A 2×2 loop of elbows terminates. All checks are reachable through the T10 self-test.
**Out of scope:** Move counting, win/lose.

### T4. Validated levels, moves, win/fail, score
**Goal:** Three fair, verified levels with a complete outcome rule.
**Steps:** Add `LEVELS` exactly as in the appendix below (start masks stored, solved masks and solution taps kept for the self-test). On load, run each level's documented solution through `computeConnectivity` and assert: start board not won, solution wins, solution taps ≤ `CONFIG.moveBudgetByLevel[i]`. Show a visible error banner if an assertion fails (never silently continue). A rotation costs 1 move. After each rotation: recompute connectivity, then check **win first** (all cats online → Level Complete), then **fail** (moves = 0 → Game Over). Award `levelCompletePoints + unusedMoves × unusedMoveBonus` once per level per campaign (track a `completed` set).
**Acceptance checks:** Following each documented sequence wins within budget. Winning on the last allowed move shows Level Complete, not Game Over. Spending all moves without a win shows Game Over. Score shown equals the formula.
**Out of scope:** Menus beyond a minimal placeholder message, Undo.

### T5. Input: pointer, touch, keyboard
**Goal:** Equivalent control on keyboard and touch/mouse.
**Steps:** Give the canvas `tabindex="0"`, an `aria-label` ("Puzzle board. Arrow keys select a tile, Enter or Space rotates it.") and a visible focus ring. Use `pointerdown` on the canvas only (no separate mouse + touch handlers); it focuses the canvas and converts client coordinates through `getBoundingClientRect()` and the layout so hits are exact after scaling. Tapping a cell selects it (thick dashed outline plus corner brackets, not color only); it never rotates. An HTML **Rotate** button rotates the selected cell; after a Rotate or Undo button press, focus returns to the canvas. **Board keys** (arrows, Enter, Space) act only when `state === 'playing'` AND `document.activeElement` is the canvas; when a button has focus, Enter/Space belong to that button and arrows do nothing. **Shortcut keys** (Z, P, Escape, H, M) work in their valid states regardless of focus. Call `preventDefault()` only for keys the game actually handles. Selecting or "rotating" a router, cat, block, empty or out-of-bounds cell costs 0 moves and shows a short "That tile is locked" status.
**Acceptance checks:** Clicking each corner cell at 360×640 selects that exact cell. One tap + one Rotate = exactly one 90° turn and −1 move. With the canvas focused, arrows move selection and Enter/Space rotate once. With a menu button focused, Enter activates only that button and does not rotate a tile. Locked/empty clicks keep the move count unchanged. Page does not scroll while arrows are used in play.
**Out of scope:** Undo, menus.

### T6. Screens, flow, restart (no reload)
**Goal:** Every state reachable and escapable without refreshing.
**Steps:** Build HTML overlay panels with real `<button>`s for Title (title, 2-line instructions, Start, How to Play, Credits), Help (rules, controls incl. Z/P/Esc/H/M, the "abstract puzzle, not real networking" note, the canvas accessibility limit, a Reduced Motion toggle, Close), Paused (Resume, Restart Level, Title), Game Over (result, Retry, Title), Level Complete (points earned, Next), Campaign Win (total score, best score, Play Again, Title) and Credits (exact text below, plus originality/privacy notes, Back). P/Escape toggles pause only in playing/paused.
**Help behavior:** Help opens from the Help button or H while `playing` or `paused`, and from "How to Play" on Title. Opening stores `helpReturnState` (the state it was opened from) and `helpReturnFocus` (the element focused before opening), then sets `state = 'help'`. While Help is open, gameplay is frozen exactly like pause: no rotations, no Undo, no move changes, animation timers do not advance. Help closes with its Close button, H, or Escape; closing sets `state = helpReturnState` and restores focus: to the canvas if returning to `playing`, otherwise to `helpReturnFocus` (or the panel's first button if that element is hidden). Opening Help from Title and closing it returns to Title. "Replay instructions" means reopening Help at any time.
**Focus:** Move keyboard focus to the main button of each newly shown panel. When gameplay begins (Start, Retry, Next, Play Again, Restart Level) or resumes (Resume, closing Help back to play), focus the canvas.
**Restart:** Restart Level restores the level's start masks, budget, connectivity, selection (top-left rotatable cell) and clears undo history; points from earlier levels stay; the level is not double-awarded. Start/Play Again reset the campaign score.
**Credits text (exact):** "Made with AI: Hermes (Nous Research), for brainstorming the game concept and preparing the specification; Claude (Anthropic), for drafting development documents and implementing the game. Nenny chose the concept, approved the design, directed revisions, and evaluated results."
**Acceptance checks:** Title → Start → fail → Retry → win → Next → Level 3 win → Play Again → Title works with zero reloads. Every panel is usable with Tab + Enter. Opening Help during play and pressing Enter/arrows/Z changes nothing on the board; closing Help returns to play with the canvas focused and the same board, moves and score. Help opened from Pause returns to Pause. Restart after partial progress shows the original board and full moves.
**Out of scope:** Level select, animations beyond fades.

### T7. Undo
**Goal:** A real take-back.
**Steps:** Before each rotation, push a snapshot `{masks, movesLeft, selected}`. Undo (button + Z) pops it and restores all three, then recomputes connectivity. Undo is disabled (button `disabled`, key no-op) at the start of a level, after Restart, while paused or in Help, and on Level Complete / Game Over screens. Undo never changes score or the `completed` set.
**Acceptance checks:** Rotate twice, Undo twice: board, moves and "cats online" equal the start. Undo button is disabled at level start. Game Over offers Retry, not Undo.
**Out of scope:** Redo.

### T8. Feedback, game feel, accessibility text
**Goal:** Clear, honest feedback that is not color-only.
**Steps:** When the number of online cats increases, play a `connectionPulseMs` glow along the newly reached cells and a short cat "happy bounce". With `prefers-reduced-motion: reduce` (or the Reduced Motion toggle in Help), replace motion with a static highlight that fades out without movement. No flashing (max 1 pulse per connection). Add an `aria-live="polite"` status line that announces e.g. "Rotated tile at row 2, column 3. 1 of 2 cats online. 8 moves left." HUD shows Level n/3, Moves left, Cats online x/y, Score in text. State in Help that the board itself is a canvas and is not fully screen-reader accessible; the status text and buttons are.
**Acceptance checks:** Connecting a cat triggers exactly one pulse that matches real connectivity. Emulated reduced motion shows no movement. Status line text updates after every rotation, Undo and Restart.
**Out of scope:** Full nonvisual board alternative.

### T9. Audio, storage, background tab
**Goal:** Optional sound and safe persistence.
**Steps:** Create the `AudioContext` only after the first user click/key, wrapped in try/catch. Synthesize three short tones (rotate, connect, win/fail). Sound button and M toggle mute; the button label says "Sound: On/Off". If audio fails, the game keeps working silently. `loadBest()` / `saveBest()` wrap every `localStorage` call in try/catch; non-numeric or corrupt values reset to 0. On `visibilitychange` to hidden, auto-pause if playing; the clamped delta time prevents a big animation jump on return.
**Acceptance checks:** Game plays fully with sound muted and with `AudioContext` unavailable. Setting the stored best to `"banana"` resets it to 0 safely. Blocking storage still lets the player start, play, restart and win; the best score then lasts only for the current page session and is not guaranteed to persist. Switching tabs and back does not skip or explode animations.
**Out of scope:** Music, online scores.

### T10. Self-test, polish, Definition of Done check
**Goal:** Prove the build against its own rules.
**Steps:** Expose `window.PacketPaws = { selfTest, getState }` (`getState` returns a copy; no cheat setters). `selfTest()` runs T3/T4 logic checks with the game's own pure functions on **deep-cloned** level data only. It must never read or write the live board, moves, score, selection, undo history, `completed` set, audio, or `localStorage`. It records a `getState()` snapshot and the stored best value before running, compares them after, and reports that comparison as its final PASS/FAIL line. It returns a list of PASS/FAIL lines. Remove any leftover debug logging. Verify sizes 360×640, 390×844, 740×360, 1280×800.
**Acceptance checks:** `PacketPaws.selfTest()` reports all PASS. Running it mid-level leaves the board, moves, score, Undo availability and stored best unchanged. No console errors through a full campaign. Each Definition of Done item below is marked PASS, FAIL, code-inspection-only, or UNTESTED in the build report.
**Out of scope:** New features.

---

## Definition of Done (v1)
1. Single `index.html` opens locally in Chrome with no console errors and no external requests.
2. All three levels: start not won, documented solution wins within budget (checked in-game).
3. Title → Play → Game Over → Retry, and Win → Next → Campaign Win → Play Again, all without reload.
4. Keyboard-only and touch/mouse-only play both complete a level.
5. Undo, Restart, Pause, Help (freeze + restore state and focus), Credits, Mute and Reduced Motion all work as specified.
6. Score formula correct, awarded once per level. Corrupt stored best resets to 0 safely. With storage blocked, gameplay continues normally, but a persistent best score cannot be guaranteed.
7. No horizontal overflow and exact tap mapping at 360×640 and 740×360.
8. Connection, selection, locked, success and failure states all readable without color.
9. `selfTest()` runs on cloned data and leaves live game state and stored best unchanged.
10. Canvas is keyboard-focusable and focused whenever gameplay begins or resumes; board keys never fire while a menu button has focus.

## Appendix: level data
Start masks are what the player sees. "Taps" = clockwise rotations from start to the documented solution. Minimum taps were confirmed by exhaustive search over every orientation in Phase A; the game must re-check with its own logic (T4).

**Level 1 (4 cols × 3 rows), budget 6, documented solution 3 taps**
| Cell | Kind | Start | Solved | Taps |
|---|---|---|---|---|
| (1,0) | router | E | E | locked |
| (1,1) | straight | NS | EW | 1 |
| (1,2) | elbow | ES | SW | 1 |
| (2,1) | block | none | none | locked |
| (2,2) | elbow | NW | NE | 1 |
| (2,3) | cat **Mochi** | W | W | locked |

**Level 2 (5 cols × 4 rows), budget 11, documented solution 7 taps**
| Cell | Kind | Start | Solved | Taps |
|---|---|---|---|---|
| (0,0) | cat **Biscuit** | S | S | locked |
| (0,3) | block | none | none | locked |
| (1,0) | elbow | SW | NE | 2 |
| (1,1) | straight | NS | EW | 1 |
| (1,2) | tee | NEW | ESW | 2 |
| (1,3) | straight | NS | EW | 1 |
| (1,4) | cat **Mochi** | W | W | locked |
| (2,2) | straight | EW | NS | 1 |
| (2,3) | elbow (decoy) | NW | any | 0 |
| (3,2) | router | N | N | locked |

**Level 3 (5 cols × 5 rows), budget 17, documented solution 12 taps**
| Cell | Kind | Start | Solved | Taps |
|---|---|---|---|---|
| (0,0) | cat **Biscuit** | E | E | locked |
| (0,1) | elbow | ES | SW | 1 |
| (0,3) | elbow | NW | ES | 2 |
| (0,4) | cat **Mochi** | W | W | locked |
| (1,0), (1,2), (3,1) | block | none | none | locked |
| (1,1) | straight | EW | NS | 1 |
| (1,3) | straight | EW | NS | 1 |
| (1,4) | straight (decoy) | NS | any | 0 |
| (2,0) | router | E | E | locked |
| (2,1) | tee | ESW | NEW | 2 |
| (2,2) | straight | NS | EW | 1 |
| (2,3) | tee | ESW | NSW | 1 |
| (3,2) | elbow (decoy) | ES | any | 0 |
| (3,3) | elbow | NW | NE | 1 |
| (3,4) | elbow | NE | SW | 2 |
| (4,1) | straight (decoy) | EW | any | 0 |
| (4,4) | cat **Pepper** | N | N | locked |

All unlisted cells are empty.
