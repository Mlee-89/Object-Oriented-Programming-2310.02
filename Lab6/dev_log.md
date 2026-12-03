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
