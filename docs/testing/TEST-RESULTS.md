# Test results — Tower of Hanoi: The 20-Minute Challenge!

| | |
|---|---|
| Date | 2026-12-02 |
| Browser | Chrome 158.0.8127.38 (headless), Windows 11. TC-20 and TC-21 were re-run on 158.0.8127.107 (Chrome updated itself) to record the timer-digit colour |
| Live URL | <https://roycenchew.github.io/Tower-of-Hanoi-The-20-Minute-Challenge-/> |
| Commit tested | `96ef8fa + TC-21 fix (this commit)` (local server). TC-06, TC-30 and TC-35 ran on the live site at `96ef8fa` |
| Result | **36 passed, 0 failed** (36 test cases) |
| Unit tests | 159 / 159 passed |

**How the tests were run.** A Node script drove headless Chrome through the Chrome DevTools Protocol with real input events: `Input.dispatchMouseEvent` (clicks and drags), `Input.dispatchTouchEvent` (taps and touch drags) and `Input.dispatchKeyEvent` (keyboard). Each screenshot was taken at the moment the expected result was visible. `?debug=1` was used only for the clock jumps (TC-03, TC-20 to TC-23, TC-29). All tests ran at 1440 × 900 unless the row says otherwise. Before each page load the browser storage was cleared and the existing "tour seen" preference was set, so the first-visit tour did not cover the board. No game code was changed for testing.

**Fixed during testing.** The first run of TC-21 failed: the 20-second idle nudge ("Stuck? Try the Hint button.") interrupted "Final minute!", so the warning appeared twice. Fix: the nudge now waits until a timer warning has finished (`GameController.#idleNudge`, unit test "TC-21: the idle nudge never interrupts a timer warning"). The table below is the re-run after the fix.

| Test Case ID | Component Under Test | Inputs / Action Executed | Expected Output / System Behavior | Actual Result | Pass / Fail | Evidence |
|---|---|---|---|---|---|---|
| TC-01 | Stack boundary | Click empty Peg B as the source | Selection rejected; "Source peg contains no disks."; move counter unchanged | Clicked empty Peg B: message "Source peg contains no disks." (error); nothing selected; moves 0 | **Pass** | [TC-01-empty-source](screenshots/TC-01-empty-source.png) |
| TC-02 | Size rule (LIFO) | Drag Disk 3 onto Disk 1 | Move blocked; counter unchanged; red "Invalid" entry in the move log | Drag of Disk 3 over Peg C showed outlines [-,-,red]; on drop: "Disk 3 cannot go on top of smaller Disk 1."; moves 2 → 2; board [[3],[2],[1]]; log entry "Invalid: Disk 3 cannot go on top of smaller Disk 1." (class log--invalid, colour rgb(180, 35, 24)) | **Pass** | [TC-02a-drag-3-over-1-red-outline](screenshots/TC-02a-drag-3-over-1-red-outline.png)<br>[TC-02-drag-3-onto-1](screenshots/TC-02-drag-3-onto-1.png) |
| TC-03 | Challenge timer | Clock reaches 00:00 (debug jump to 0:05, Learning Mode autoplay running) | Input disabled instantly; autoplay stops; "Time's up!" overlay; Final Summary modal | Autoplay was at Step 1 of 7 (Pause); at 00:00 "Time's up!" overlay after 5027 ms; demo frozen at Step 5 of 7 → still Step 5 of 7 2 s later (button "Autoplay"); Final Summary opened 1548 ms after the overlay; moves stay 0 | **Pass** | [TC-03a-times-up-overlay](screenshots/TC-03a-times-up-overlay.png)<br>[TC-03b-final-summary](screenshots/TC-03b-final-summary.png) |
| TC-04 | State consistency | Make 5 moves, then Undo | Board equals the state after move 4; counter shows 4 | After 5 moves [[1],[2],[3]], counter 5; after Undo [[],[2,1],[3]], counter 4; state after move 4 was [[],[2,1],[3]]; Stack boxes match board: true | **Pass** | [TC-04a-after-5-moves](screenshots/TC-04a-after-5-moves.png)<br>[TC-04b-after-undo](screenshots/TC-04b-after-undo.png) |
| TC-05 | Timer / mode isolation | Start Learning Mode Autoplay | Steps play in order; the 20-minute countdown keeps going | Autoplay played steps 1 → 7 in order (true), one every ~1.2 s; challenge timer 19:59 → 19:51 while it played | **Pass** | [TC-05a-autoplay-start](screenshots/TC-05a-autoplay-start.png)<br>[TC-05b-autoplay-end](screenshots/TC-05b-autoplay-end.png) |
| TC-06 | Initial state (live) | Load the page, then click Start Challenge | 3 disks on Peg A, largest at the bottom; green / purple / red; Pegs B and C empty; timer starts at 20:00 | Live site: Peg A bottom→top = Disk 3, 2, 1 (widths 262 > 202 > 142 px); colours red #D62839 / purple #7B3FC4 / green #1E9E4A; Pegs B, C empty; after Start timer 20:00 → 19:58 2 s later | **Pass** | [TC-06a-initial-welcome-live](screenshots/TC-06a-initial-welcome-live.png)<br>[TC-06b-after-start-live](screenshots/TC-06b-after-start-live.png) |
| TC-07 | Input before Start | Try to click or drag a peg before Start | No move possible; board is locked under the welcome card | Board inert=true; 2 clicks + 1 drag before Start: moves 0, board [[3,2,1],[],[]] (unchanged), nothing selected | **Pass** | [TC-07-locked-before-start](screenshots/TC-07-locked-before-start.png) |
| TC-08 | Same peg | Select Peg A, then click Peg A again | Selection cancelled; counter unchanged | First click: disk lifted (1); second click on Peg A: lifted 0, selection false, moves 0, message "Click a peg to pick up its top disk." | **Pass** | [TC-08a-peg-A-selected](screenshots/TC-08a-peg-A-selected.png)<br>[TC-08b-selection-cancelled](screenshots/TC-08b-selection-cancelled.png) |
| TC-09 | Top disk only | Drag a disk that is not on top | "Only the top disk can be moved."; nothing moves | Dragged Disk 2 (under Disk 1): message "Only the top disk can be moved."; board [[3,2,1],[],[]]; moves 0 | **Pass** | [TC-09-not-top-disk](screenshots/TC-09-not-top-disk.png) |
| TC-10 | Optimal solve | Solve 3 disks in 7 moves | Victory modal: 7 vs 7, "Perfect! Optimal solution." | Victory modal open: "You used 7 moves. The minimum is 7 (2³ − 1)." / "Perfect! Optimal solution." / stars ★★★ | **Pass** | [TC-10-optimal-victory](screenshots/TC-10-optimal-victory.png) |
| TC-11 | Non-optimal solve | Solve 3 disks in 9 moves | Victory modal: 9 vs 7, efficiency 78% | Victory modal: "You used 9 moves. The minimum is 7 (2³ − 1)." / "Efficiency: 78% (minimum ÷ your moves)" | **Pass** | [TC-11-nine-moves-victory](screenshots/TC-11-nine-moves-victory.png) |
| TC-12 | Undo with no history | Press Undo at the start of a puzzle | "Nothing to undo."; counter stays 0 | Undo at start: message "Nothing to undo."; counter 0; board [[3,2,1],[],[]] | **Pass** | [TC-12-nothing-to-undo](screenshots/TC-12-nothing-to-undo.png) |
| TC-13 | Undo after an invalid move | Valid move, then an invalid move, then Undo | The valid move is undone; the invalid attempt was never in the history | After valid + invalid: moves 1, msg "Disk 2 cannot go on top of smaller Disk 1."; Undo → board [[3,2,1],[],[]], moves 0; second Undo → "Nothing to undo." (the invalid attempt was never in the history) | **Pass** | [TC-13a-valid-then-invalid](screenshots/TC-13a-valid-then-invalid.png)<br>[TC-13b-after-undo](screenshots/TC-13b-after-undo.png) |
| TC-14 | Hint at start | Press Hint at the start | "Hint: Move Disk 1 from Peg A to Peg C"; hints +1; timer keeps running | Message "Hint: Move Disk 1 from Peg A to Peg C"; Hints 0 → 1; moves 0; timer 19:58 → 19:54 across the Hint (+3 s wait) | **Pass** | [TC-14a-before-hint](screenshots/TC-14a-before-hint.png)<br>[TC-14b-hint-shown](screenshots/TC-14b-hint-shown.png) |
| TC-15 | Hint off the optimal path | Make 3 non-optimal moves, then follow Hint until solved | Every hinted move is legal; the puzzle ends solved | Off path [[3],[2],[1]] after 3 moves; followed 5 hints: D1 C→B, D3 A→C, D1 B→A, D2 B→C, D1 A→C; all legal: true; solved: true (moves 8, hints 5) | **Pass** | [TC-15a-off-path](screenshots/TC-15a-off-path.png)<br>[TC-15b-solved-by-hints](screenshots/TC-15b-solved-by-hints.png) |
| TC-16 | Difficulty change | Switch to 4 Disks mid-game | 4 disks on Peg A; Minimum shows 15; timer continuous | Switched at 19:58: Peg A [4,3,2,1], Minimum "15", moves 0; timer 19:58 → 19:57 → 19:55 (2 s later) | **Pass** | [TC-16a-before-switch](screenshots/TC-16a-before-switch.png)<br>[TC-16b-four-disks](screenshots/TC-16b-four-disks.png) |
| TC-17 | 5-disk mode | Switch to 5 Disks | 5 clearly different colours, each with its number; Minimum shows 31 | Peg A [5,4,3,2,1]; Minimum "31"; 5 different colours: Disk 5 "5" rgb(240, 140, 0); Disk 4 "4" rgb(31, 111, 235); Disk 3 "3" rgb(214, 40, 57); Disk 2 "2" rgb(123, 63, 196); Disk 1 "1" rgb(30, 158, 74) | **Pass** | [TC-17-five-disks](screenshots/TC-17-five-disks.png) |
| TC-18 | Restart | Make some moves, then Restart Puzzle | Board reset; counter and log cleared; timer keeps running | Restart: board [[3,2,1],[],[]], moves 0, move entries 0 (log shows "No moves yet."); timer 19:58 → 19:55 (2 s later, still running) | **Pass** | [TC-18a-before-restart](screenshots/TC-18a-before-restart.png)<br>[TC-18b-after-restart](screenshots/TC-18b-after-restart.png) |
| TC-19 | Progression | Solve 3 disks, then press "Next Level: 4 Disks" | 4-disk puzzle starts; Stats record 3 disks as cleared | Button "Next Level: 4 Disks" → Peg A [4,3,2,1], Minimum "15", moves 0; Solved counter 1 (3 disks recorded as cleared; Summary levels checked in TC-29) | **Pass** | [TC-19a-next-level-button](screenshots/TC-19a-next-level-button.png)<br>[TC-19b-four-disk-puzzle](screenshots/TC-19b-four-disk-puzzle.png) |
| TC-20 | 5-minute warning | Debug jump to 5:05, wait | At 5:00 the timer turns orange and the warning shows once; no layout shift | At 05:00: chip level "warn5", timer digits rgb(181, 71, 8) (orange, var(--warning) #B54708) on rgb(255, 255, 255); warning "5 minutes remaining!" shown 1 time(s) in 5 s; layout diffs vs. before: 0 (layout-shift.json) | **Pass** | [TC-20-five-minute-warning](screenshots/TC-20-five-minute-warning.png)<br>[layout-shift](layout-shift.json) |
| TC-21 | 1-minute warning | Debug jump to 1:05, wait | At 1:00 the timer turns red and blinks, red border, warning shows once; no layout shift | At 01:00: chip level "warn1", timer digits rgb(255, 255, 255) (white) on chip background rgb(180, 35, 24) (red, var(--error)), animation none/blink; page border block rgb(180, 35, 24) 0px 0px 0px 6px inset; warning "Final minute!" (error colour) shown 1 time(s); layout diffs vs. before: 0; sequence ["error\|Final minute!","success\|Nice! Keep going: move all the disks to Peg C.","hint\|Stuck? Try the Hint button."] | **Pass** | [TC-21-one-minute-warning](screenshots/TC-21-one-minute-warning.png)<br>[TC-21b-one-minute-blink-phase2](screenshots/TC-21b-one-minute-blink-phase2.png)<br>[TC-21c-message-1](screenshots/TC-21c-message-1.png)<br>[TC-21c-message-2](screenshots/TC-21c-message-2.png)<br>[layout-shift](layout-shift.json) |
| TC-22 | Timeout during a drag | Debug jump to 0:05, hold a disk mid-drag past 00:00 | Disk returns to its peg; board locked | Dragging (1 disk lifted) past 00:00: board [[3,2,1],[],[]], disks still offset 0, Time's up true, message "Time's up! Moves are disabled."; after release: moves 0, board [[3,2,1],[],[]]; a later click A→B: moves 0, board [[3,2,1],[],[]] (locked) | **Pass** | [TC-22a-holding-disk-mid-drag](screenshots/TC-22a-holding-disk-mid-drag.png)<br>[TC-22b-disk-returned-board-locked](screenshots/TC-22b-disk-returned-board-locked.png) |
| TC-23 | Timeout during an animation | Make a move at 0:01 | Animation finishes at once; every later input refused | Move clicked at 00:01: animating true; at Time's up: running animations 0, offset disks 0, board [[3,2],[],[1]] (move kept, moves 1); 6 later inputs: moves 1, board [[3,2],[],[1]], hints 0 | **Pass** | [TC-23a-time-up-mid-animation](screenshots/TC-23a-time-up-mid-animation.png) |
| TC-24 | Background tab | Start, freeze the page for 2 minutes, come back | Remaining time correct within 1 s | Page.setWebLifecycleState frozen (JS timers stop, like a background tab). Timer 19:59 → 17:58 after 121.5 s real time; expected ≈ 17:58; error 0.5 s (readings after waking: +0 ms 17:58, +250 ms 17:58, +500 ms 17:58, +750 ms 17:58, +1000 ms 17:58) | **Pass** | [TC-24a-before-hidden](screenshots/TC-24a-before-hidden.png)<br>[TC-24b-after-coming-back](screenshots/TC-24b-after-coming-back.png) |
| TC-25 | Rapid clicks | Click pegs repeatedly during a move animation | "Please wait…" shows at most once; board and model stay in sync | 8 clicks fired in 23 ms during the 300 ms move animation (still animating after the burst: true): "Please wait" shown 1 time(s); board [[3,2],[],[1]]; Stack boxes ["[3, 2]","[]","[1]"]; in sync true; moves 1 | **Pass** | [TC-25a-please-wait](screenshots/TC-25a-please-wait.png)<br>[TC-25b-board-in-sync](screenshots/TC-25b-board-in-sync.png) |
| TC-26 | Learning steps | 3-disk Learning Mode, press Next 7 times | The 7 steps match the assignment's list exactly | Recorded: 1. "Step 1: Move Disk 1 from Peg A to Peg C"; 2. "Step 2: Move Disk 2 from Peg A to Peg B"; 3. "Step 3: Move Disk 1 from Peg C to Peg B"; 4. "Step 4: Move Disk 3 from Peg A to Peg C"; 5. "Step 5: Move Disk 1 from Peg B to Peg A"; 6. "Step 6: Move Disk 2 from Peg B to Peg C"; 7. "Step 7: Move Disk 1 from Peg A to Peg C. Solved in 7 moves, the minimum 2³ − 1."; all match the assignment list: true | **Pass** | [TC-26-seven-steps](screenshots/TC-26-seven-steps.png) |
| TC-27 | Learning boundaries | Previous at step 0; Next at the last step | Both buttons disabled | At step 0 ("Step 0 of 7"): Previous disabled true; at "Step 7 of 7": Next disabled true | **Pass** | [TC-27a-step-0-previous-disabled](screenshots/TC-27a-step-0-previous-disabled.png)<br>[TC-27b-last-step-next-disabled](screenshots/TC-27b-last-step-next-disabled.png) |
| TC-28 | Learning Pause | Autoplay to step 3, then Pause | Demo stops at step 3; challenge timer keeps running | Paused at "Step 3 of 7" (button "Autoplay"); 3 s later "Step 3 of 7"; challenge timer 19:55 → 19:52 | **Pass** | [TC-28a-paused-step-3](screenshots/TC-28a-paused-step-3.png)<br>[TC-28b-still-step-3-timer-running](screenshots/TC-28b-still-step-3-timer-running.png) |
| TC-29 | Summary data | Solve 2 puzzles using 3 hints, then debug jump to timeout | Summary shows the correct puzzles, levels, total moves and hints | Summary: puzzles 2, levels "3 ✓  4 ✓  5 ✗", total moves 22 (7 + 15), hints 3, score 870, "Well played, Tester!" | **Pass** | [TC-29-final-summary](screenshots/TC-29-final-summary.png) |
| TC-30 | Phone layout (live) | Full game at 375 × 812 with touch input | No horizontal scroll; all buttons tappable; tap and drag both work | Live, 375 × 812, touch: Start tapped (clock started true); 3 moves by tap → [[3],[2,1],[]]; 4 moves by touch drag → solved true in 7 moves; horizontal scroll false; 14 visible controls, smallest 70 × 48 px ("3 Disks"), under 44 px: none | **Pass** | [TC-30a-phone-after-3-taps-live](screenshots/TC-30a-phone-after-3-taps-live.png)<br>[TC-30b-phone-solved-by-drag-live](screenshots/TC-30b-phone-solved-by-drag-live.png) |
| TC-31 | Learning Previous after solved | Learning Mode at the final step, press Previous | Goes back one step correctly | From "Step 7 of 7" (board [[],[],[3,2,1]]), Previous → "Step 6 of 7", board [[1],[],[3,2]] = board after step 6 [[1],[],[3,2]]; Next enabled again true | **Pass** | [TC-31-previous-after-solved](screenshots/TC-31-previous-after-solved.png) |
| TC-32 | Projector Mode | Turn on Projector Mode at 1920 × 1080 | Larger text and disks; "How it works" and the move log still visible | Projector on: body text 23.52 → 29.4 px, timer 96 → 120 px, disk height 43 → 50 px; move log visible true; "How it works" tab visible true, panel opens true | **Pass** | [TC-32a-projector-moves-tab](screenshots/TC-32a-projector-moves-tab.png)<br>[TC-32b-projector-how-it-works](screenshots/TC-32b-projector-how-it-works.png) |
| TC-33 | Reduced motion | Emulate prefers-reduced-motion: reduce, make a move | Move happens instantly; no confetti | 20 ms after the click: board [[3,2],[],[1]], running animations 0, offset disks 0; whole puzzle solved with 60 ms between moves (victory true); confetti canvases 0 | **Pass** | [TC-33a-instant-move](screenshots/TC-33a-instant-move.png)<br>[TC-33b-victory-no-confetti](screenshots/TC-33b-victory-no-confetti.png) |
| TC-34 | Keyboard only | Play a full 3-disk game using only the keyboard | Tab to Start, A/B/C keys move disks, puzzle solved | Focus on load: btn-start; Tab presses needed: 0; Enter started the clock (20:00); keys AC AB CB AC BA BC AC → solved true in 7 moves; no mouse used | **Pass** | [TC-34-keyboard-solved](screenshots/TC-34-keyboard-solved.png) |
| TC-35 | Debug panel hidden (live) | Load the live URL without ?debug=1 | No debug panel; DebugPanel.js never requested (network log) | Live URL without ?debug=1: debug panel present false; 32 requests (23 .js), DebugPanel.js requested 0 time(s) (network-live.txt). Control with ?debug=1: requested 1 time(s) | **Pass** | [TC-35-live-no-debug-panel](screenshots/TC-35-live-no-debug-panel.png)<br>[network-live](network-live.txt) |
| TC-36 | Contrast | Measure the contrast of every disk number and all text | Every value ≥ 4.5:1 | 127 text items measured in 5 screens (disabled controls excluded: 9); lowest 4.6:1 ("1", #board span.disk); disk numbers: Disk 1 4.6:1, Disk 2 6.27:1, Disk 3 4.97:1, Disk 4 4.63:1, Disk 5 6.43:1; below 4.5:1: 0 | **Pass** | [TC-36a-contrast-welcome](screenshots/TC-36a-contrast-welcome.png)<br>[TC-36b-contrast-game-5-disks](screenshots/TC-36b-contrast-game-5-disks.png)<br>[TC-36c-contrast-how-it-works](screenshots/TC-36c-contrast-how-it-works.png)<br>[TC-36d-contrast-learning](screenshots/TC-36d-contrast-learning.png)<br>[contrast](contrast.json) |

### Contrast details (TC-36)

Measured with the WCAG 2.1 formula against the real background colour (semi-transparent backgrounds blended). Full list: [contrast.json](contrast.json).

| Disk number | Text / disk colour | Ratio |
|---|---|---|
| 1 | rgb(20, 33, 61) on rgb(30, 158, 74) | 4.6:1 |
| 2 | rgb(255, 255, 255) on rgb(123, 63, 196) | 6.27:1 |
| 3 | rgb(255, 255, 255) on rgb(214, 40, 57) | 4.97:1 |
| 4 | rgb(255, 255, 255) on rgb(31, 111, 235) | 4.63:1 |
| 5 | rgb(20, 33, 61) on rgb(240, 140, 0) | 6.43:1 |

Lowest text ratio anywhere: **4.6:1** ("1", `#board span.disk`). Items below 4.5:1: none. Disabled buttons are excluded (WCAG exempts inactive controls).

## Unit tests

**159 tests: 159 passed, 0 failed.** Full output: [unit-tests.txt](unit-tests.txt) · screenshot: [unit-tests.png](unit-tests.png)

| Test file | Tests | Failed |
|---|---|---|
| `tests/animationqueue.test.js` | 3 | 0 |
| `tests/challenge.test.js` | 51 | 0 |
| `tests/controller.test.js` | 8 | 0 |
| `tests/eventbus.test.js` | 5 | 0 |
| `tests/gamestate.test.js` | 15 | 0 |
| `tests/input.test.js` | 6 | 0 |
| `tests/learning.test.js` | 19 | 0 |
| `tests/messagebar.test.js` | 5 | 0 |
| `tests/preferences.test.js` | 5 | 0 |
| `tests/rules.test.js` | 8 | 0 |
| `tests/solver.test.js` | 8 | 0 |
| `tests/stack.test.js` | 6 | 0 |
| `tests/stats.test.js` | 11 | 0 |
| `tests/timer.test.js` | 9 | 0 |
| **Total** | **159** | **0** |

## Responsive layout

Each screenshot shows the game after Start and two moves. "Smallest control" is the smallest visible button (inline glossary words excluded; the "i" glossary buttons are included).

| Width | Screenshot | Horizontal scroll | Smallest control |
|---|---|---|---|
| 360 × 740 | [responsive-360.png](../report-figures/responsive-360.png) | no | 65 × 48 px ("3 Disks") |
| 768 × 1024 | [responsive-768.png](../report-figures/responsive-768.png) | no | 240 × 48 px ("3 Disks") |
| 1024 × 768 | [responsive-1024.png](../report-figures/responsive-1024.png) | no | 92 × 48 px ("3 Disks") |
| 1920 × 1080 | [responsive-1920.png](../report-figures/responsive-1920.png) | no | 48 × 52 px ("Help: how to play") |
| 3840 × 2160 | [responsive-3840.png](../report-figures/responsive-3840.png) | no | 48 × 76 px ("Help: how to play") |

- **360 px (phone):** one column, page 976 px tall (scrolls vertically only); no horizontal scroll; every control at least 48 px high.
- **768 px (tablet portrait):** one column with wider cards; no horizontal scroll.
- **1024 px (tablet landscape / small laptop):** two columns (game + side panel); no horizontal scroll.
- **1920 px (desktop / projector):** two columns, fits in one screen (1080 px); no horizontal scroll.
- **3840 px (4K):** the 4K scaling raises the size caps so text and disks stay readable from a distance; no horizontal scroll.

## Report figures

Saved in [docs/report-figures](../report-figures/): fig2 (desktop + annotated), fig3 (phone + annotated), fig4 (Learning Mode, step 3), fig5 (n = 3 call tree, screenshot from the game), fig5b (annotated n = 3 call tree: move numbers in-order, call order pre-order, depth axis, n = 0 base cases; report-only drawing, PNG at 2× plus SVG), fig6 (Projector Mode 1920), fig7 (welcome), fig8 (victory), fig9 (Final Summary), and the five responsive screenshots.

## Needs a human check

These could only be emulated in headless Chrome. Please check them by hand and fill in the result.

| Check | How | Result |
|---|---|---|
| Real iPhone Safari | Open the live URL on an iPhone; play one game with tap and drag; check the board, the tour and that the page does not scroll sideways | |
| WeChat in-app browser | Open the link inside WeChat (Android and iPhone); disks appear, the tour spotlight follows scrolling | |
| Real Android phone (Chrome) | Swipe on the board (not on a disk) to scroll the page; drag a disk with a finger | |
| Real background tab | Start, switch to another tab or app for 2+ minutes, come back; the timer should be correct at once | |
| Real projector | Projector Mode on a classroom projector; disks, numbers and "How it works" readable from the back row | |
| Sound | Move, invalid move, win and the 5:00 / 1:00 warnings play a sound; Mute silences them | |
| Screen reader | NVDA (Windows) or VoiceOver (iPhone): pegs announce their disks, warnings are read aloud | |
| Lighthouse | Chrome DevTools → Lighthouse on the live URL (Performance, Accessibility, Best Practices) for the report | |
