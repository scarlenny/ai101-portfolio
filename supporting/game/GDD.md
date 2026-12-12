# Packet Paws: Night Dispatch — final design (v2.1)

**Pitch:** Rotate neighborhood cable tiles to restore connections during three nights, then decide whether a longer uncongested route delivers a storm alert faster.
**Designer:** Scarlenny Guaragna (Nenny): concept choice, design approval, revision direction, evaluation and personal device testing.
**AI tools:** Claude (Anthropic), implementation and development documentation; Hermes (Nous Research), concept/specification assistance, requirements review, verification and documentation assistance.

## Audience and loop
Casual puzzle players and beginning networking students. Select a cable → Rotate clockwise (one move) → inspect connections and delivery costs → restore every required destination before moves run out → advance or Retry. One screen, one core action, one move-budget fail state; intended for a short session.

## Controls and screens
Arrow keys select; Enter/Space rotate when the board has focus; mouse/touch select then use Rotate. Z = Undo, P/Escape = pause/resume, H = Help, M = sound. Focused buttons retain their normal keyboard behavior. Title, Play, Pause, Help, Game Over/Retry, Night Complete, Campaign Win, Credits.

## Campaign and tuning
| Night | Grid | Minimum rotations | Move budget | Lesson |
|---|---|---|---|---|
| 1 | 4×3 | 4 | 7 | Restore two homes |
| 2 | 5×4 | 7 | 11 | Library route includes a +4 jam relay |
| 3 | 6×4 | 7 | 14 | Compare short jammed and longer clear routes |

Primary tuning values: move budgets [7,11,14]; spare-move bonus 10 points; storm deadline 12 in-game minutes. These minutes measure modeled path cost, not wall-clock play time.

Dijkstra runs on currently connected matching-port links, with cost 1 latency minute plus the entered relay's nonnegative congestion penalty. The helper compares lowest-cost delivery with fewest hops where they differ; it does not rotate tiles or automatically solve the board. Night 3's short route costs 11 minutes; the clear detour costs 9. Minimum winning rotations are 7 and 10 respectively. A sample solver sequence can contain extra rotations; distinguish its count from the minimum.

Score: 100 per completed night + 10 per remaining move; Night 3 adds 20 per minute under the 12-minute deadline. Winning on the final move wins before the loss check. Undo restores board/moves while playing; Retry follows Game Over. Best score stays on the device under packetPaws.v2.bestScore; blocked/corrupt storage must not break gameplay.

## Art, accessibility, scope
Original code-drawn night neighborhood, cat dispatcher Whiskers, illuminated paths and moving packets; storm rain without flashing. Labels/symbols supplement color; visible keyboard focus, Help, pause, optional audio and reduced-motion support. No external asset dependencies, tracking, real-money mechanics or real network operations. This is a routing-themed abstraction, not a real networking simulator.

MVP: three nights, select/rotate, scoring, win/lose/retry, Help/pause, credits and storage fallback. Implemented v2 expansion: richer setting and cost-based routing feedback. Out of scope: multiplayer, accounts, online leaderboards and actual network configuration.

## Evidence boundary
Original planning and v1→v1.3 cycle records are historical evidence and remain unchanged. This document describes the later approved redesign; it is not a claim that it existed before the original build. Student reports full testing on Mac/Chrome and a physical phone with no issues. Independent solver check passed. Claude's archived browser results are separate evidence; classmate playtests are not claimed.
