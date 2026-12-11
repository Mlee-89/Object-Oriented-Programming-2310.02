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

## Edge regression retest — 2026-12-10 (Pacific time)

The Tester Agent reloaded `http://127.0.0.1:5500/index.html` in Microsoft Edge after the fixes.

- **Projectile movement and Escape resume: PASS.** A shot traveled away from the player toward the clicked position. Escape opened the pause overlay and held the shot still across two captures. A second Escape closed the overlay and the same shot continued toward its aim point.
- **R while paused: PASS.** Q changed the HUD to 40 currency and 1 shower. After pausing, R closed the overlay and restored Zone 1, Stage 1, Wave 1/3 with 0 currency and 2 showers.

## Focused Phase 1 runtime retest (2026-12-10, Pacific time)

Tested the existing Lab6 Live Server at `http://127.0.0.1:5500/index.html` in isolated headless Microsoft Edge 158.0.4370.61 via CDP. The served gameplay script matched the workspace copy. These runs are separate from the interactive Edge runs recorded above.

| Run and check | Result | Runtime observation |
|---|---|---|
| A1, fresh game with standard controls, Stage 2 progression | PASS | CDP Q presses cleared Waves 1 and 2 (4 and 5 enemies) and spent both showers. Mouse aim and left-button fire cleared all 6 Wave 3 enemies. Currency rose from 90 to 150, then to 175 at the stage transition. Zone 1, Stage 2, Wave 1/4 spawned 5 enemies. HP and extra lives were both 1. The harness read enemy positions to guide mouse aim. Enemies, resources, and progression were driven by standard gameplay. |
| A1, `window.DEBUG.state` | PASS | The top-level keys were `player`, `banks`, `activeWeapon`, `zone`, `stage`, `wave`, `waveCount`, and `enemyCount`. Player fields were `name`, `hp`, `maxHp`, `moveSpeed`, `x`, `y`, `currency`, `extraLives`, `hydroShowers`, and `dashes`. Initial values were Player, HP 1/1, speed 220, position (480, 270), currency 0, 1 extra life, 2 showers, 1 dash, `vac-pack`, and Zone 1 / Stage 1 / Wave 1 of 3 / 4 enemies. All four bank values matched the player values. `DEBUG.current` and the individual aliases matched the snapshot. Counts and currency updated through Stage 2. |
| A2 and B1, controlled Shift dash kills and invulnerability | PASS | Two Wave 1 enemies were placed in the dash path. In the fresh B1 repeat, D + Shift triggered the real Arcade overlap callback for a Rock at 27.3 px and a Tarr at 29.9 px while both dash and invulnerability were active. The life bank remained 1 and HP remained 1. Both enemies became inactive and left the group, enemy count went 4 to 2, and rewards were +10 each (currency 0 to 20). One dash was spent. A subsequent overlap after the dash ended consumed the life (1 to 0). A2 independently observed both rewarded kills and unchanged HP and life bank, but its callback probe was attached to the wrong property. B1 captured the callback directly. |
| A3, controlled Feral Boom retreat and re-entry, fuse latch and flashing | PASS | The Feral was placed 82 px away after reaching Wave 3. Activation latched and the sprite tint alternated between red (`0xff2020`) and untinted, approximately every 100 ms, including outside the trigger radius. The player crossed 85 px at about 67 ms after activation and re-entered at about 1.95 s. |
| A3, Feral explosion about one second after activation while outside 85 px | FAIL for a one-second countdown that continues out of range | At 1.40 s after activation, the player was 236 px away, the Feral was still active, and the fuse was still at 75 ms. It stayed at 75 ms outside the radius, then resumed after re-entry and exploded about 2.88 s after initial activation. The enemy disappeared and awarded +10 on explosion. The observed pause agrees with the proximity check in the current source. |
| A4, controlled Feral Boom continuous proximity | PASS | With the player staying inside 85 px, the Feral exploded about 992 ms after first observed activation, at a 1,000 ms fuse reading. The enemy count fell 6 to 5 and currency increased 90 to 100. Ordinary contact had already consumed the extra life in both Feral explosion runs, so blast damage was not isolated. |

Runs A1 through A4 were fresh tabs in one test-only Edge profile. B1 was a fresh profile and an independent dash replay. Controlled setups repositioned live entities in memory and used the game's normal update and input paths. The Stage 2 run used the original spawn positions and resource banks.

No uncaught JavaScript exceptions or page `console.error` calls were captured. Edge logged Tracking Prevention warnings about storage access for the Phaser CDN script. Each fresh profile also reported an HTTP 404 console resource error for `http://127.0.0.1:5500/favicon.ico`. The game canvas and tested controls ran in both profiles.

Only this log was appended. Both test-only Edge instances exited and their temporary profiles were removed. No server was started or stopped.

## Feral Boom fuse fix regression (2026-12-10, Pacific time)

**PASS** in isolated headless Microsoft Edge 158.0.4370.61 via CDP at `http://127.0.0.1:5500/index.html`. The Live Server gameplay script exactly matched the updated local `Lab6/index.html` script (SHA-256 `79fc49bca3ad444607aeb8945c77ac10a1c360524ba49a420d2330f6ff568561`). The script loaded in Edge also matched after browser newline normalization. The 85 px check latched activation, and fuse advancement was gated by that latch.

Controlled setup used two Q presses to reach Wave 3, then repositioned the live player and enemies in browser memory. D approached the Feral and A retreated through standard keyboard input. The harness recorded frame-by-frame distance, fuse, sprite tint and HP, and counted calls to the original explosion and reward methods.

| Check | Result | Observation |
|---|---|---|
| Fuse idle outside 85 px | PASS | Fuse stayed at 0 ms and unlit for 25 frames over 399.2 ms before activation. The closest idle sample was 88.6 px. |
| Activation inside 85 px | PASS | First lit frame was at 84.0 px with 16.6 ms on the fuse. |
| Retreat and uninterrupted countdown | PASS | The player crossed back outside at 85.8 px, 98.9 ms after activation, with 116.5 ms on the fuse. All 55 samples from that point to detonation stayed beyond 85 px. The Feral retained all 25 HP up to detonation. |
| Red flashing outside the radius | PASS | The visible sprite alternated between red (`0xff2020`) and untinted. Nine transitions were recorded outside the radius at roughly 100 ms intervals. |
| Explosion and single reward | PASS | One explosion at 234.3 px, 1,000.0 ms after first observed activation by both wall and scene clocks. The fuse reached 1,016.4 ms on the detonation frame. The Feral left the enemy group (6 to 5), and one +10 reward raised currency from 90 to 100. No further reward appeared in the roughly 440 ms follow-up. Player HP and extra lives remained at 1. |
| JavaScript exceptions | PASS | Zero uncaught JavaScript exceptions and zero page `console.error` calls. Edge reported a Phaser CDN Tracking Prevention warning and a separate HTTP 404 for `/favicon.ico`. |

Only this log was appended. The test-only Edge instance exited, its temporary profile was removed, and Live Server was left running.
