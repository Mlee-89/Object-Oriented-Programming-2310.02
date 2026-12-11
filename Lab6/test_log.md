# Tester Log

## Test target

- Canonical page: `Lab6/index.html`
- Served over HTTP at `http://127.0.0.1:8765/index.html`.
- Browser: Microsoft Edge `158.0.4370.61`, headless Chromium, controlled through DevTools Protocol.
- No source files were modified.

## Runtime results

### Verified

- Startup: PASS. Page title was `Slime Vac-Pack: Phase 1`; the canvas existed at `960x540`; `window.DEBUG` existed.
- Initial debug state: PASS. Observed `zone: 1`, `stage: 1`, `wave: 1`, `waveCount: 3`, `enemyCount: 4`; player had `hp: 1`, `extraLives: 1`, `hydroShowers: 2`, `dashes: 1`, and active weapon `vac-pack`.
- `window.DEBUG.state`: PASS. The exposed player/banks/state fields returned structured JSON in the browser.
- Movement control: PASS. After `Page.bringToFront`, a real CDP W key press moved the player from `y: 270` to `y: 204` in about 300 ms; key release stopped the input.
- Hydro Shower control: PASS. A real CDP Q press reduced `hydroShowers` from 2 to 1 and cleared the four active enemies; observed currency increased to 40 from the enemy rewards.
- Browser JavaScript exceptions: PASS for the exercised startup/input run. No `Runtime.exceptionThrown` or `console.error` event was captured.

### Not completed as runtime assertions

- Dash, projectile flight/collision, extra-life transition, game-over, R restart, multi-wave/stage advancement, and detailed Feral/Rock/Tarr behavior were not completed by the harness.
- A first scene probe used the wrong registry path (`Phaser.GAMES[0]`); the correct runtime handle was subsequently confirmed as `game.scene.getScene("MainScene")`.
- The second comprehensive harness failed before execution because PowerShell rejected a JavaScript-style ternary operator in the helper function (`Unexpected token '?'`). The user then interrupted the turn. This is a test-harness limitation, not a browser/page load failure.
- The initial browser run also produced two generic `Log.entryAdded` messages: `Failed to load resource: the server responded with a status of 404 (Not Found)`. The request URLs were not captured, so these remain unresolved resource warnings rather than being attributed to the game.

## Static checks for uncompleted areas

- Dash: source binds Shift, consumes one dash, sets a 350 ms dash window, and makes the player invulnerable during it.
- Death/extra life: source calls `hurt()` on enemy overlap, consumes the one extra life, restores HP, blinks for 1500 ms, then calls `gameOver()` when no life remains.
- Restart: source handles R only after game over and restarts the scene.
- Projectiles: source fires on left-button input, gives shots speed 1280 and damage 10, destroys them on enemy/obstacle overlap, and removes out-of-bounds shots.
- Waves/stages: source starts 3 waves for stage 1, advances waves after clearing enemies, awards stage currency, and advances stages/zones.
- Enemy types: source defines Tarr (20 HP, speed 65), Feral Boom (25 HP, speed 55 with proximity fuse/explosion), and Rock (50 HP, speed 40).

## Manual follow-up procedure

1. Serve `Lab6` over HTTP and open `/index.html` in Edge/Chrome. Confirm the canvas is `960x540` and the first HUD state is Zone 1 / Stage 1 / Wave 1 of 3.
2. In the console, run `window.DEBUG.state`; confirm the player, banks, active weapon, zone, stage, wave, waveCount, and enemyCount fields.
3. Hold W/A/S/D and confirm player coordinates change; move the pointer and hold/click left mouse to confirm a shot appears. For deeper inspection, use `game.scene.getScene("MainScene").projectiles.getChildren()` and check shot velocity/damage, then confirm the shot is removed after enemy hit or leaving bounds.
4. Press Q once and confirm showers decrement and ordinary enemies disappear. Press Shift once while moving and confirm dashes decrement, the player moves quickly, and enemy contact does not hurt during the dash.
5. Allow an enemy collision: confirm the first hit consumes the extra life, restores HP, and starts blinking/invulnerability; cause a second hit after invulnerability expires and confirm `GAME OVER` appears.
6. Press R on the game-over screen and confirm the scene returns to Zone 1 / Stage 1 / Wave 1 with one extra life, two showers, and one dash.
7. Clear all enemies in each wave and confirm Wave 1 -> Wave 2 -> Wave 3 -> Stage 2. Observe Tarr movement, Feral proximity fuse/explosion, and Rock movement/HP. Check that projectiles damage enemies by 10 and reward kills.
8. Keep the DevTools Console open throughout and record any uncaught exceptions, console errors, or failed resource requests. Investigate the two 404 warnings noted above if they recur.

## Current tester run - 2026-12-10 (America/Los_Angeles)

This section records only checks performed during the current tester-agent run. The report above pre-dates this section and was not independently reproduced here.

### Browser and server availability

- Microsoft Edge processes were present, including a window titled `Slime Vac-Pack: Phase 1`.
- No Computer Use, Edge-control, CDP, Playwright, or other browser-control tool was exposed to this session.
- `msedge`, `chrome`, `chromium`, `node`, `npm`, and `playwright` were not available as shell commands.
- The Edge process list did not show a `--remote-debugging-port` argument, so there was no safe browser-control endpoint to use.
- Read-only request to `http://127.0.0.1:8765/index.html` failed with `Unable to connect to the remote server`; the Live Server endpoint was not reachable during this run.
- No console capture or screenshot was possible. No browser interaction is claimed for this run.

### Runtime interaction results

All rows below are **NOT TESTED** because browser control and the local served page were unavailable; these are not passes or failures:

| Check | Result | Evidence/limitation |
|---|---|---|
| WASD movement | NOT TESTED | No controllable browser/page |
| Mouse aiming | NOT TESTED | No controllable browser/page |
| Shooting/projectile behavior | NOT TESTED | No controllable browser/page |
| Q Hydro Shower | NOT TESTED | No controllable browser/page |
| Shift dash | NOT TESTED | No controllable browser/page |
| Esc pause/resume | NOT TESTED | No controllable browser/page |
| R restart | NOT TESTED | No controllable browser/page |
| Enemy collision/damage | NOT TESTED | No controllable browser/page |
| Feral Boom flashing/explosion | NOT TESTED | No controllable browser/page |
| Wave progression | NOT TESTED | No controllable browser/page |
| `window.DEBUG.state` | NOT TESTED | No console/page context |
| Console errors | NOT TESTED | DevTools console unavailable |
| Screenshots | NOT CAPTURED | Browser-control/screenshot capability unavailable |

### Static-only observations (not runtime verification)

Read-only inspection of `index.html` shows bindings and implementation paths for WASD, mouse firing, Q, Shift, Esc, R, enemy overlap, Feral Boom fuse flashing, wave progression, and `window.DEBUG.state`. Those source observations do not establish that the controls work in a running browser.

### Scope and file safety

- No source files were modified.
- This current-run section was appended to `test_log.md` only.

## Live Server playtest in Microsoft Edge — 2026-12-10 (Pacific time)

Tested the existing Edge tab at `http://127.0.0.1:5500/index.html` with keyboard and mouse input. The game canvas rendered and the browser logged Phaser 4.1.0. The earlier availability notes describe a different session.

| Check | Result | Observed behavior |
|---|---|---|
| WASD movement | Pass | D moved the player right. W, A, and S together displaced the player left with the vertical movement canceled. |
| Mouse aiming | Partial | Clicking to the right placed the shot on the right side of the player. The round sprite made visible rotation hard to judge. |
| Shooting | Fail | Left-click spawned a white projectile. In successive screenshots it stayed at the same screen position while the player moved right past it. Straight-line flight, crossing time, and projectile kills could not be verified. |
| Q Hydro Shower | Pass | The first use cleared four enemies, reduced showers from 2 to 1, and increased currency from 0 to 40. |
| Shift dash | Partial | Shift moved the player quickly and reduced dashes from 1 to 0. Damage immunity and enemy kills during dash were not isolated. |
| Esc pause and resume | Partial | Escape displayed the pause overlay and froze the scene. Pressing Escape again left the overlay and scene unchanged. Reloading recovered gameplay. |
| R restart | Partial | R reset the game during play and after Game Over, restoring Wave 1 and the starting banks. R left the overlay in place when used while paused. |
| Enemy collisions | Pass | Enemy contact consumed the extra life. A later contact produced Game Over. The exact hitbox threshold and blinking cadence were not measured. |
| Feral Boom flashing | Partial | The Feral spawned orange in Wave 3 and was captured bright red near the player. The full alternating flash cadence and explosion after retreat were not isolated. |
| Waves | Pass for wave advancement | Clearing the first two waves advanced the HUD from Wave 1 to Wave 2 to Wave 3 and raised currency to 90. Stage 2 was not reached. |
| `window.DEBUG.state` | Unverified in this tab | The browser's read-only evaluation could see the canvas but returned neither `window.Phaser` nor `window.DEBUG` while Phaser was visibly running. See the earlier headless Edge run above for a successful DEBUG read. |
| Browser console | Pass for exercised inputs | No browser errors or warnings were captured during this playtest. |

Only this log was changed. The existing Live Server was left running.
