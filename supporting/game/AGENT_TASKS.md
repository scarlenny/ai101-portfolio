# Packet Paws v2.1 — task and acceptance map

Retrospective documentation of the final build, not a replacement or backdated version of the original pre-build task list. Original v1 planning and fix evidence are retained separately.

| ID | Goal and steps | Acceptance check | Scope limit |
|---|---|---|---|
| T1 | Retain responsive canvas/game loop; centralize configuration | Open without console errors; resize board | No new mechanics |
| T2 | Define three handcrafted nights and move budgets | All start unsolved and have an in-budget solution | No procedural generation |
| T3 | Preserve select-then-rotate keyboard/mouse/touch input | Selection alone spends no move; Rotate spends one | No drag controls |
| T4 | Calculate reciprocal connectivity and weighted paths | Disconnected targets labeled; Dijkstra costs agree with solver | Advisory only, no auto-solve |
| T5 | Implement night/campaign progression and scoring | Win, next, final win and reset work; points added once | One campaign |
| T6 | Preserve loss, Retry, Undo, pause and Help | Move exhaustion loses; Retry resets; pause/help preserve board | No timer-based failure |
| T7 | Render neighborhood and readable connection feedback | Distinct buildings, cable routes and jam/clear labels | Code-drawn assets only |
| T8 | Retain accessibility and storage/audio fallbacks | Focus visible; reduced motion static; blocked storage usable | Do not claim screen-reader certification |
| T9 | Preserve snapshots; repair one v2 label blocker | v2.0 snapshot unchanged; v2.1 label evidence retained | v2 redesign is not one of the three original fix cycles |
| T10 | Test and package final build with truthful documentation | Personal tests, archived AI tests, recordings and unfinished requirements distinguished | No publication without approval |

## Evidence status
- Current index.html matches index_v2.1.html and downloaded index (3).html by SHA-256.
- Fresh Node level solver confirms all three nights solvable.
- Claude archive reports self-test 32/32, smoke 50/50 and additional regression 12/12; these are archived reports, not freshly rerun full suites.
- Nenny reports testing everything on Mac/Chrome and phone with no issues.
- Classmate playtests have not been provided and are not marked complete.
- A subsequent isolated-browser capture produced a verified 23.24-second silent recording of real automated gameplay, including Night 1 completion and the start of Night 2. Earlier capture attempts disconnected; do not describe this recording as student or peer testing.
