# Evaluator Log

## Phase 1 review

Scope: Phase 1 is the `Entity` base, Player controls and Phase 1 banks, the three enemy types, the wave/stage loop, and the required `window.DEBUG` state. The Phase 1 checkpoint is defined in `DevelopmentDoc.md:18-22`; later-phase requirements are listed separately below as DEFERRED. Evidence references below use the current `Lab6/index.html` line numbers.

Status legend: PASS = implemented in the source; FAIL = a Phase 1 requirement is not met or has a material discrepancy; DEFERRED = intentionally assigned to Phase 2-4 and not expected in this checkpoint.

| Requirement | Status | Source evidence / discrepancy |
|---|---|---|
| Phaser 4.1.0, Arcade Physics, and 16px circular hitboxes (`DevelopmentDoc.md:12-13`) | PASS | Phaser 4.1.0 is loaded at `index.html:7`; Arcade is configured at `index.html:254`; `Entity` applies `body.setCircle(16)` at `index.html:14-18`. |
| Shared `Entity` class with name, HP, and movement speed; Player and Enemy inherit from it (`DevelopmentDoc.md:27`) | PASS | `Entity` stores `name`, `hp`, `maxHp`, and `moveSpeed` at `index.html:14-20`; `Player` and `Enemy` extend it at `index.html:24` and `index.html:126`. |
| Player has a 16px radius (`DevelopmentDoc.md:30`) | PASS | Generated player texture is radius 16 and the inherited body is circular with radius 16 at `index.html:18` and `index.html:185-187`. |
| WASD movement (`DevelopmentDoc.md:31`) | PASS | Keys are registered and converted into a normalized movement vector at `index.html:27` and `index.html:35-40`; velocity is applied at `index.html:46-53`. |
| Player spins/aims with the mouse (`DevelopmentDoc.md:32`) | PASS | Rotation is updated toward the active pointer every frame at `index.html:54-55`; shots snapshot that aim at fire time at `index.html:58-64`. |
| Left-click shooting (`DevelopmentDoc.md:33`) | PASS | `leftButtonDown()` fires a shot with a 200ms cooldown at `index.html:56`; the projectile is created and added to the projectile group at `index.html:63-65`. |
| Default Vac-Pack with unlimited base ammo (`DevelopmentDoc.md:34`) | PASS | Player starts with `activeWeapon = 'vac-pack'` at `index.html:32-34`; `fire()` has no ammo decrement or ammo gate and assigns 10 damage at `index.html:58-65`. |
| Hydro Shower starts at 2 and Q clears enemies (`DevelopmentDoc.md:35`) | PASS | Bank starts at 2 and Q is bound at `index.html:27-33`; `useHydroShower()` consumes one and calls `dieWithReward()` for every active non-boss enemy at `index.html:44` and `index.html:67-71`. It clears the active enemy group, including any off-screen spawned members. |
| Dash starts at 1, moves straight, is invulnerable, and instantly kills enemies hit (`DevelopmentDoc.md:36`) | PASS | Bank, direction, duration, and invulnerability are implemented at `index.html:30-33` and `index.html:73-81`; dash movement and hit destruction are at `index.html:47-51`. Direction follows active WASD and falls back to current aim at `index.html:75-78`. |
| Extra-life bank starts at 1 and restores the player after death (`DevelopmentDoc.md:37`) | PASS | Bank starts at 1 at `index.html:32`; `hurt()` consumes it and restores HP, then grants temporary invulnerability at `index.html:82-91`. |
| Currency bank starts at zero; enemy deaths award currency (`DevelopmentDoc.md:38`, `DevelopmentDoc.md:57`) | PASS | Currency starts at zero at `index.html:32`; enemy death awards 10 at `index.html:150-158`, and stage completion awards 25 at `index.html:218-223`. Extra-life milestone logic is Phase 2 and is deferred below. |
| Player can kill enemies (`DevelopmentDoc.md:43`) | PASS | Projectile overlap applies damage at `index.html:168-171`; dash and Hydro Shower also call the enemy death path at `index.html:49-51` and `index.html:67-71`. |
| Player dies in one hit (`DevelopmentDoc.md:44`) | PASS | Player HP is initialized to 1 at `index.html:26`; contact damage sets HP to zero in `hurt()` at `index.html:82-95`, with the extra-life recovery behavior noted above. |
| Enemies have 16px radius and are not player controlled (`DevelopmentDoc.md:47-48`) | PASS | All `Enemy` instances inherit the 16px body from `Entity` (`index.html:126-134`); movement is driven by `Enemy.update()` chasing the scene player at `index.html:135-142`. |
| Enemies run directly at the player and deal contact damage (`DevelopmentDoc.md:49-50`) | PASS | `physics.moveToObject()` is used at `index.html:135-138`; player/enemy overlap calls `player.hurt()` unless invulnerable at `index.html:173-176`. |
| Tarr is the basic enemy (`DevelopmentDoc.md:51`) | PASS | Tarr is defined with 20 HP and 65 speed at `index.html:128-131`; spawning selects `tarr` as the default kind at `index.html:201-206`. |
| Feral Boom is an exploder with a one-second fuse near the player (`DevelopmentDoc.md:52`) | PASS | Feral starts accumulating a 1000ms fuse within 85px and explodes at `index.html:138-147`. The fuse intentionally remains cumulative after activation, allowing the player to move away but still requiring them to kill the Feral or survive its explosion. |
| Rock is armored with increased base HP (`DevelopmentDoc.md:53`) | PASS | Rock is configured with 50 HP versus Tarr's 20 HP at `index.html:128-132`; it is spawned periodically at `index.html:205-206`. |
| Enemies have movement speed and health points (`DevelopmentDoc.md:54-55`) | PASS | Per-kind speed and HP are specified at `index.html:128-133`; the inherited fields are initialized at `index.html:17`. |
| Enemies die at zero HP and award currency on death (`DevelopmentDoc.md:56-57`) | PASS | `takeDamage()` calls `die()` at zero HP at `index.html:20`; `Enemy.dieWithReward()` has a once-only guard, destroys the enemy, and awards currency at `index.html:149-159`. |
| Stage/round state is tracked and the stage is screen-sized (`DevelopmentDoc.md:64-66`) | PASS | `stage`, `zone`, and `wave` are maintained at `index.html:163-164`; the world bounds are 960x540 at `index.html:166`, matching the game dimensions at `index.html:254`, and player movement is bounded by `Entity` at `index.html:18`. |
| Fixed enemy totals increase with the round; waves grow to a maximum of 10 (`DevelopmentDoc.md:67-68`) | PASS | Wave count and per-wave count increase with `stage`, each capped at 10, at `index.html:196-206`. |
| Spawn rate increases as the round increases (`DevelopmentDoc.md:69`) | PASS | Inter-wave and inter-stage delays decrease as `stage` increases, with lower bounds, at `index.html:209-210` and scheduling at `index.html:211-224`. |
| Player cannot leave before enemies are killed (`DevelopmentDoc.md:70`) | PASS | The player is constrained to the world bounds at `index.html:18`; stage advancement is scheduled only when `countActive(true) === 0` at `index.html:211-223`. No exit crossing is exposed in Phase 1. |
| Player is rewarded after all enemies are killed (`DevelopmentDoc.md:71`) | PASS | Stage completion awards 25 currency once via `stageRewardAwarded` at `index.html:218-220`. Individual enemy kills also award currency at `index.html:150-158`. |
| Wave/stage progression and the Phase 1 zone counter (`DevelopmentDoc.md:19`) | PASS | Waves advance after clearing active enemies and stages increment at `index.html:211-223`; after stage 4, the debug `zone` counter increments and stage resets to 1 at `index.html:220-222`. Directional exits and actual teleporters are Phase 2 and are deferred below. |
| `window.DEBUG` exposes player stats, banks, active weapon, zone/stage, and enemy count (`DevelopmentDoc.md:1`) | PASS | `state` and `current` getters plus direct getters are installed at `index.html:178-183`; the returned object includes player stats, banks, weapon, zone/stage/wave, and enemy count at `index.html:235-251`. |

### Phase 1 discrepancies

1. Feral Boom's fuse is intentionally cumulative. Once the player enters the 85px trigger radius, moving away does not cancel the fuse; this supports the requested skill-expression behavior.
2. Runtime behavior was not executed in this evaluator pass. `dev_log.md:24` records that Node.js and browser execution were unavailable to the developer; therefore controls, physics timing, and console-error behavior still require the Tester Agent. The statuses above are source/static-review results.

## Explicitly deferred Phase 2-4 items

The implementation and `dev_log.md:16`, `dev_log.md:21-23` intentionally defer these items; they are not counted as Phase 1 failures:

- **Phase 2:** ten-zone content and zone-specific appearance; directional stage exits; real zone teleporters; currency-based extra-life milestones; Vault rooms; Challenge rooms; special-stage selection and rewards (`DevelopmentDoc.md:59-63`, `72-84`). The current `zone` counter is only progression/debug context.
- **Phase 3:** weapon pickups and all six alternate weapons; limited ammo; weapon replacement; Golden Slime upgrades; red/purple tiers; tier downgrade; base-ammo fallback behavior (`DevelopmentDoc.md:39`, `42`, `96-108`, `129-130`). The only implemented weapon is the unlimited base Vac-Pack.
- **Phase 4:** powerups and their durations; bank pickups; vehicles and their restrictions/durations; Rad, Crystal, and Hen-Hen assists (`DevelopmentDoc.md:40-41`, `86-94`, `110-127`, `135-138`).

## Validation

- `git diff --check`: passed after this log update.
- No source code was modified by this evaluation; only `Lab6/eval_log.md` was updated.

## Targeted Phase 1 regression audit — 2026-12-10

The following requested behaviors were rechecked against the current `Lab6/index.html`. These are source/static-review results; browser interaction and timing were not independently run in this evaluator pass.

| Requirement | Status | Evidence |
|---|---|---|
| Escape pause/resume | PASS | `handleKeyboardEvent()` recognizes Escape and `togglePause()` creates/removes the overlay plus calls `scene.pause()`/`scene.resume()` (lines 252–271). |
| R restart during play | PASS | R is handled at the scene keyboard level before pause handling and calls `restartGame()` (lines 252–258, 273–279). |
| R restart during pause | PASS | The same event handler is independent of the scene update loop; restart resumes physics and calls `scene.restart()` (lines 252–279). |
| R restart after Game Over | PASS | R is checked before the Game Over guard path; `gameOver()` does not disable `restartGame()` (lines 252–279, 281). |
| Refreshed-state reset | PASS | `scene.restart()` re-enters `init()`/`resetState()`, which resets stage, zone, wave, flags, timers, and overlays; `create()` rebuilds groups and a Player with fresh banks and Vac-Pack (lines 173–195). |
| Cumulative Feral fuse | PASS | `fuseStarted` remains true and `fuse` is never reset. Moving away pauses accumulation outside the 85px radius but does not cancel prior fuse progress (lines 138–144). |
| Red flashing Feral fuse | PASS | A 100ms tint toggle applies `0xff2020` while the activated fuse is lit (lines 140, 147–152). |
| Preserved prior controls | PASS | WASD, mouse aim, left-click shooting, Q Hydro Shower, and Shift Dash remain implemented (lines 27–78). |
| Preserved debug interface | PASS | `window.DEBUG.state`, `window.DEBUG.current`, direct getters, player stats, banks, active weapon, zone/stage/wave, and enemy count remain exposed (lines 196–201, 283–299). |
| Preserved 16px hitboxes | PASS | `Entity` still applies `body.setCircle(16)` to Player and Enemy instances (lines 14–18, 24, 126). |

No Phase 1 FAIL status was found in this targeted audit. The runtime limitation remains: `dev_log.md` reports that Node.js/browser execution was unavailable, so interactive input, pause timing, restart timing, fuse timing, and console-error checks remain for the Tester Agent.
