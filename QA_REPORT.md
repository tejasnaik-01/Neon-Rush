# QA report
Method: headless Chromium (1280x720 and emulated 360x640 touch) with a stand-in for Three.js. The real library could not be downloaded here, so nothing 3D was rendered. No real phone was used.

## Fixed
- Low gravity made jumps last longer than some obstacle gaps allowed for; gaps are now 35% wider during it.
- Touch buttons showed a square tap highlight.
- Earlier round: quitting or restarting from Pause lost the run's score; unused ad code removed.

## Checklist
| Check | Result |
|---|---|
| No script errors | PASS (stand-in) |
| Keyboard: lanes, jump, slide, pause | PASS |
| Swipes in all four directions (emulated touch) | PASS |
| All four on-screen buttons (emulated) | PASS |
| Jump and landing (logic) | PASS |
| Slide under overhead barrier | PASS |
| Low, high, train, cone collisions | PASS |
| Police returns to hiding after recovery | PASS |
| Mission reward | PASS (one daily mission) |
| Sound effects are triggered | PASS; audibility NOT TESTED |
| Revive, character unlock, 2,000 m finish | PASS |
| Pause, restart, session progress kept, reload resets | PASS |
| Phone menu and HUD layout | PASS (by screenshot) |
| Every obstacle sequence avoidable | NOT TESTED: a simple auto-player hit 4 obstacles in 40,000 m, around lane changes; cause not established |
| Hitboxes match visible objects | NOT TESTED |
| Real 3D rendering and animation | NOT TESTED |
| Frame rate, memory use, real phone | NOT TESTED |
