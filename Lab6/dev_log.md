# Development Log

## Phase 1 checkpoint

- Implemented a self-contained Phaser 4.1.0 browser game in `agentic-programming`.
- Added `Entity` as the shared base class; `Player` and `Enemy` inherit from it. Every entity has a name, HP, movement speed, and an explicit 16px circular Arcade Physics body.
- Implemented WASD movement, mouse aiming, left-click Vac-Pack shots, Q Hydro Shower, Shift dash/invulnerability, one-hit damage, and extra-life recovery.
- Implemented Tarr, Feral Boom, and Rock enemies; chasing, Feral fuse, Rock HP, contact damage, and currency rewards.
- Implemented increasing waves, stage progression, and zone advancement after stage 4.
- Exposed `window.DEBUG.state` and `window.DEBUG.current` with player stats, banks, active weapon, zone/stage/wave, and enemy count.
- Assumptions: Phase 1 uses simple generated shapes and a CDN Phaser build; later-phase weapons, pickups, assists, vehicles, exits, and special rooms are intentionally deferred.
