# Development Log

## Phase 1 checkpoint

- Implemented a self-contained Phaser 4.1.0 browser game in `index.html`.
- Added `Entity` as the shared base class; `Player` and `Enemy` inherit from it. Every entity has a name, HP, movement speed, and an explicit 16px circular Arcade Physics body.
- Implemented WASD movement, mouse aiming, left-click Vac-Pack shots, Q Hydro Shower, Shift dash/invulnerability, one-hit damage, and extra-life recovery.
- Implemented Tarr, Feral Boom, and Rock enemies; chasing, Feral fuse, Rock HP, contact damage, and currency rewards.
- Implemented increasing waves, stage progression, and zone advancement after stage 4.
- Exposed `window.DEBUG.state` and `window.DEBUG.current` with player stats, banks, active weapon, zone/stage/wave, and enemy count.
- Phase 1 fixes: Hydro Shower now rewards every living non-boss enemy; Shift dash uses the active WASD direction and falls back to aim when stationary; Vac-Pack projectiles travel at high speed and are removed only off-screen, on enemy hit, or on obstacle hit; player/enemy contact damage is gated on active circular-body overlap for immediate hits.
- Projectile-death freeze fix: destroyed enemies were still retained by the physics group, so later group/update and overlap processing could touch a dead body while `checkStageClear()` could also queue duplicate advancement timers. Enemy death now uses a once-only death guard, disables its Arcade body, removes the enemy from the physics group before destruction, rewards exactly once, and then checks stage clear. Projectile cleanup likewise disables the body and removes the projectile from its group before destruction. Stage-clear scheduling is single-flight and re-checks that the stage is still empty when its delayed callback runs.
- Dash collision fix: dash overlap now exits before applying contact damage while the player is dashing or invulnerable, while the dash movement pass reliably rewards and destroys each active enemy it intersects.
- Restart fix: the R-key restart check now runs before the Game Over early return, so a stopped game can actually restart.
- Projectile aim fix: Vac-Pack shots now snapshot and normalize the mouse direction at fire time, travel at 1280px/s, and retain the existing off-screen, enemy, and obstacle cleanup paths. Extra-life recovery now blinks the player throughout its 1500ms invulnerability window, restores visibility at the end, and removes blink timers/tweens on game over, restart, and scene shutdown without changing dash invulnerability.
- Assumptions: Phase 1 uses simple generated shapes and a CDN Phaser build; later-phase weapons, pickups, assists, vehicles, exits, and special rooms are intentionally deferred.

## Phase 1 implementation pass — 2026-12-10

- Architecture: kept the game as one canonical `Lab6/index.html` with `Entity` as the shared Arcade Physics Sprite base, `Player` and `Enemy` subclasses, and `MainScene` owning input, collisions, spawning, progression, HUD, and debug state.
- File changes: updated `Lab6/index.html`; updated this `dev_log.md`. No Phase 2–4 systems or files were added.
- Phase 1 fixes: made the 16px circular entity body explicit on centered 32px generated textures; added stable entity names and player stats; switched Q/Shift handling to scene-owned key objects to avoid duplicate listeners after restart; implemented Feral Boom’s one-second fuse/explosion; added a once-per-stage completion currency reward; made inter-wave/stage delays decrease with stage; and expanded `window.DEBUG` with both `state`/`current` snapshots and direct state getters.
- Assumptions: the existing simple zone counter remains only as stage-loop/debug context; directional exits, ten-zone content, teleporters, pickups, alternate weapons, upgrades, powerups, assists, vehicles, vaults, and challenge rooms remain deferred to their specified later phases.
- Verification: PowerShell static requirement checks passed and `git diff --check` passed. Node.js and browser execution were not available through the workspace tools, so JavaScript runtime, input, and console-error checks remain for the Tester Agent.

## Evaluator correction — 2026-12-10

- Feral Boom's one-second fuse is intentionally cumulative once the player enters the 85px trigger radius; moving away does not reset or cancel the fuse, allowing skillful proximity triggering and escape.
- This cumulative fuse behavior is intentional skill-expression design, not a defect.
- Verification: `git diff --check` passed.

## Developer Agent — Phase 1 additions — 2026-12-10

- Added a scene-level Phaser 4 keyboard event handler for Escape pause/resume and R restart. R is handled independently of the update loop, so it remains available during active play, scene pause, and Game Over.
- Made restart reset the complete Phase 1 scene state through `init()`, resume physics, clear transient effects, and safely reuse generated textures, matching a refreshed-window reset for stage, zone, wave, player banks, weapon, enemies, projectiles, and overlays.
- Added a visible pause overlay and Escape resume path without changing the existing Game Over flow.
- Added red flashing for Feral Boom slimes after their cumulative fuse starts. Fuse accumulation still only advances while the player is within the existing trigger radius; moving away leaves the fuse lit and does not reset it.
- Phase 2–4 systems remain intentionally unimplemented.
- Verification: static source checks and `git diff --check` passed; Node.js/browser runtime tools were unavailable in this workspace, so interactive input and console-error checks remain for the Tester Agent.

## Developer Agent — Edge playtest fixes — 2026-12-10

- Moved Vac-Pack shot configuration after insertion into the Arcade Physics group so the group defaults cannot zero the initial velocity. Each shot keeps its normalized firing direction at 1280 px/s.
- Bound Escape and R to a native key listener removed on scene shutdown. Escape resumes the paused scene, and R restarts it through the existing initialization path to restore starting state.
- Headless Edge verified fixed-aim flight at 1280 px/s, a frozen world during pause, Escape resume, Hydro Shower after resume, full restart with R from pause, and Shift dash invulnerability. No JavaScript exceptions were observed. `git diff --check` passed.

## Feral Boom fuse fix

- Once a player enters the 85px trigger radius, Feral Boom flashes red and explodes after one second of active game time, even if the player moves away. Pausing the scene still stops the countdown. This supersedes the earlier behavior that paused fuse accumulation outside the trigger radius.

## Developer Agent — Phase 2 checkpoint

- Implemented the campaign in `index.html` on the pinned Phaser 4.1.0 runtime. Ten named zones each use their own palette and floor pattern. Each zone has four regular stages. Stages 1–3 open four screen-edge exits after the final wave. Stage 4 opens a central teleporter, and the last teleporter ends the run with a victory screen. A directional exit spawns the player just inside the opposite edge of the next room. The banks, weapon, and unexpired damage immunity carry forward. Exiting clears shots and any uncollected pickups.
- Vaults and Challenges are optional detours. After clearing local stages 1–3, a single roll can replace one randomly selected exit's destination with a Vault (6%) or Challenge (4%). The other exits continue directly to the next stage. Both detours use one east exit back to the next regular stage and keep the original stage number while inside. They never increment the regular clear count, so every route has exactly 40 regular stages.
- Regular waves scale by campaign round, from three to six waves with at most ten enemies per wave. The inter-wave delay falls from 700 ms to 180 ms. Vaults have no combat. Challenges lock the exit until four dense waves are cleared, use a shorter wave delay with a 180 ms floor, and mix Rush Tarr with Feral Boom and Rock slimes. The pink Rush Tarr has 30 HP and moves at 135 px/s. It still uses the 16 px radius shared by Arcade entities.
- Currency milestones award one extra life at 250, 750, 1,500, and 2,500 currency, then every 1,500 currency. Enemy kills, regular stage rewards, and pickup collections credit the same cumulative bank and advance the same milestone cursor. The award is processed once per threshold, including when a single credit crosses several thresholds. Spending a life leaves the cursor in place.
- Phase 2 implements the currency and bank subset of the general item requirements. Enemy kills credit 10 currency directly during play and have a 1.5% total chance to drop a bank pickup. A cleared regular stage automatically awards 25 currency and rolls once for a bank item. A Vault offers four 50-currency pickups on entry. A cleared Challenge offers four 60-currency pickups. Each special room rolls independently for bank loot at each of its four reward positions. The per-roll chances for Shower, Dash, and Extra Life are 25%, 12%, and 1% in regular rooms, 30%, 15%, and 3% in Vaults, and 34%, 22%, and 9% in Challenges. Enemy drop rates for those items are 1%, 0.4%, and 0.1%. Items display a token with an amount or icon, and collection updates the bank HUD and shows a short message. Alternate weapons, Golden Slimes, powerups, assists, and vehicles stay with Phases 3 and 4.
- `window.DEBUG.state` and `window.DEBUG.current` retain the original fields and add zone name, campaign round, room kind, clear count and status, exit positions and destinations, pending pickups, enemy and fuse snapshots, the milestone cursor, pause, game over, and victory. The frozen interface returns detached snapshots. All gameplay transitions still use the game scene, with no writable debug hooks or shortcuts.
- Developer verification used the existing Lab6 Live Server and an isolated headless Edge profile. Standard keyboard and mouse input cleared the opening stage, verified the locked edge, collected the currency pickup, and advanced through an open exit. A separate controlled pass used accelerated wave delays, deterministic reward and branch rolls, and entity positioning in the test browser. It crossed all 40 regular stages, all four edge directions, both optional rooms, and all ten teleporters through victory. The runtime checks also covered currency and bank pickups, milestone boundaries and multiple awards, restart from pause, game over and victory, Q, dash kills and immunity, and Feral Boom's fuse after retreat. The successful test passes reported no game exceptions or console errors. Edge reported its CDN tracking-prevention warning.

### Phase 2 evaluator follow-up

- Regular rooms now plan their waves on entry. Every round adds one enemy to the stage total, from 15 in round 1 to 54 in round 40. Round 1 retains its 4/5/6 opening. Each added enemy goes into the last of the smallest waves. Once every existing wave has ten enemies, the next round appends a one-enemy reinforcement wave that grows in subsequent rounds. Existing slots retain or increase their size across rounds. The regular delay decreases on every round through round 40. Wave launch and DEBUG counters use the existing one-based wave index and report the active room's wave count.
- The round-clear guard applies the +25 regular reward once, directly to the bank. Vault and Challenge currency still requires collection. Feral Boom cleanup still runs after a lethal blast, and the game-over guard blocks its enemy payout, milestone credit, and bank drop.
- Focused headless Edge checks on Phaser 4.1.0 verified all 40 actual wave plans, their increasing totals and strictly decreasing regular delays, the opening counts, and DEBUG counters. Controlled reward checks covered repeated completion, the +25 crossing a milestone, both special-room currency pickup sets, and nonfatal versus fatal Feral explosions. JavaScript syntax and `git diff --check` passed.
