# Evaluator Log

## Phase 1 review

| Requirement | Status | Notes |
|---|---|---|
| Entity base class | PASS | Player and Enemy extend Entity; name, HP, speed included. |
| 16px circular bodies | PASS | `setCircle(16)` is applied to Entity bodies. |
| Player controls and Vac-Pack | PASS | WASD, mouse aim, left click, unlimited 10-damage shots. |
| Hydro Shower / Dash | PASS | Q clears enemies; Shift consumes a dash, grants invulnerability, and moves in aim direction. |
| One-hit death / extra lives | PASS | Contact damage consumes one extra life before game over. |
| Three enemy types | PASS | Tarr, Feral Boom, and Rock behaviors are present. |
| Waves and stages | PASS | Counts increase, wave size caps at 10, stages advance after all waves. |
| DEBUG state | PASS | `window.DEBUG.state` and `.current` expose requested state. |

Deferred by design: Phase 2+ zones/exits/special rooms, Phase 3 weapons/upgrades/ammo, and Phase 4 powerups/assists/vehicles.
