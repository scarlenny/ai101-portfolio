# Packet Paws: Reconnect the Cat Café (GDD v1.0, approved)

**Pitch:** Rotate cable tiles to reconnect a cozy cat café's router to its cats' computers before your moves run out.

**Made by / tools:** Nenny: chose the concept, approved the design, directed revisions, evaluated results. Made with AI: Hermes (Nous Research) for concept brainstorming and spec prep; Claude (Anthropic) for development documents and game implementation.

**Audience:** Casual puzzle players, including beginners with no networking knowledge.

**Core loop:** Spot offline cats → select a cable → rotate it 90° clockwise (1 move) → paths and cats update → connect every cat (win) or run out of moves (Game Over) → retry or advance.

**Controls:** Arrows move selection, Enter/Space rotate (canvas focused) · tap a tile to select, then the **Rotate** button · Undo: Z / **Undo** · Pause: P or Esc / **Pause** · Help: H / **Help** · Sound: M / **Sound**. Tapping never rotates.

**Win / lose / score:** Win when every cat is reachable from the router through matching ports. At 0 moves, win is checked first; otherwise Game Over with Retry (no Undo there). Score: 100 per level, once per campaign, +10 per unused move. Best campaign score is saved locally when storage allows.

**Difficulty curve:** L1 4×3, 1 cat, straight + elbows (min 3 taps) · L2 5×4, 2 cats, a T-junction branch and a decoy (min 7) · L3 5×5, 3 cats, two T-junctions, blocks and decoys (min 12). Full level data lives in AGENT_TASKS.md.

**Three tuning numbers (initial, not yet playtested)**
1. `moveBudgetByLevel = [6, 11, 17]` (difficulty): minimum + 3/4/5 slack for beginner mistakes.
2. `unusedMoveBonus = 10` (scoring): rewards planning without demanding perfection.
3. `connectionPulseMs = 600` (feel): noticeable but quick; static highlight under reduced motion.

**Screens:** Title · Playing (board + HUD: level, moves left, cats online, score) · Help · Paused · Game Over · Level Complete · Campaign Win · Credits.

**Art / sound:** Code-drawn café: cream board, deep-purple and teal accents, dark text. Cats Mochi, Biscuit, Pepper look the same all game. Offline = sleepy face + "Offline"; online = smile + ✓ "Online"; selection = dashed outline; blocks = crates; locked tiles show a lock. Never color alone. Optional Web Audio blips after first input, with mute.

**MVP vs. stretch:** MVP: one screen, 3 handcrafted levels, rotate mechanic, move-limit fail, Undo, Restart, score, best score, pause, help, credits, reduced motion, mute. Stretch: more levels, level select, timer mode, VR lane. Out of scope: procedural levels, shops, accounts, multiplayer, leaderboards, real networking.

**Responsible use:** Original abstract puzzle, not a networking simulator; Help and Credits say so. No network requests, tracking, ads, purchases or random rewards. Only a best score is stored locally. No copyrighted characters, branding, external fonts or assets.
