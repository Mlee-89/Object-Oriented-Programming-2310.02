All agents must work in:
C:\Users\EvanR\OneDrive\Documents\GitHub\Object-Oriented-Programming\Lab6

The Developer, Evaluator, and Tester Agents must have:
- Read/write access to the Lab6 workspace.
- Terminal access with the workspace as the current directory.
- Permission to install/use declared dependencies.
- Permission to create temporary test files, logs, screenshots, and build artifacts.
- Access to the same environment variables and configuration files used by the application.

Before testing, the Tester Agent must:
1. Inspect the project files and package configuration.
2. Install dependencies if needed.
3. Start the development server using the project’s documented command.
4. Open the running game in a browser or headless browser.
5. Interact with the game through keyboard and mouse input.
6. Capture console output and screenshots when useful.
7. Stop the server after testing.

# Execution Protocol
- **Framework:** Phaser 4.1.0 (ensure strict Phaser 4 API usage, not Phaser 3). Use Arcade Physics with 16px circular hitboxes (`setCircle(16)`).
- **Workflow & Logs:** 
  1. **Developer Agent:** Implement one checkpoint at a time. Log architecture decisions, file changes, and assumptions in `dev_log.md`.
  2. **Evaluator Agent:** Compare `dev_log.md` and the source code against every bullet point in the Design Doc. Record pass/fail status and discrepancies in `eval_log.md`.
  3. **Tester Agent:** Launch the game in a browser/headless runner, verify controls, waves, upgrades, and zero console errors, and record test results in `test_log.md`.
- **Checkpoints:**
  - **Phase 1:** Base `Entity` class, Player (WASD, mouse spin, Vac-Pack, `Q` Hydro Shower, `Shift` Dash, 1-hit death + Extra Lives), 3 Enemies, Wave/Stage loop.
  - **Phase 2:** 10 Zones (4 stages each), directional stage exits, zone teleporters, currency extra-life milestones, Vault & Challenge rooms.
  - **Phase 3:** All 6 Weapons, ammo limits, Golden Slime upgrades (Base -> Red -> Purple), and tier downgrade on empty ammo.
  - **Phase 4:** Powerups (Insta-Kill, Double Points), Assists (Rad, Crystal, Hen-Hen), and Vehicles (Drone, Mech).

**Design**
	Use phaser for the development https://phaser.io/oss/examples/v4.1.0/games

	Create a generic class that players and enemies inherit from. Each member for the class should have a name, hp, and move speed. Enemies should chase the player and the player should die in one hit. 
**Game System Requirements**
- esc key pauses the game
- r key can be pressed at any time to restart the game
- r key can be used after death to restart the game
- restarting the game acts like you refreshed the window.
**Player requirements**

- 16px radius
- Can move with WASD
- Spins with mouse movement
- Shoots with left click
- Has a default weapon (vac-pack) with unlimited ammo in the base, un-upgraded form. Projectiles are fast enough to cross the entire screen in 0.75s and are fired toward the mouse when you click.
- Has a hydro shower bank (starts with 2) that allows the player to kill all enemies on screen with q. Make sure this works.
- Has a dash bank (starts with 1) that allows the player to dash in a straight line in movement direction. The dash is invincible, and instantly kills all enemies hit by the dash. Dash with shift.
- Has an extra life bank (starts with 1) that allows the player to come back to life upon death. Consuming an extra life creates a visual effect where the player's sprite briefly disappears before reappearing several times before returning to being solidly visible in a "blinking" effect.
- Has a currency bank (starts with zero) that allows the player to collect currency and be awarded with extra lives upon reaching certain milestones
- Can hold only one weapon at a time. Picking up a new weapon replaces the held weapon.
- Can use any number of assists at a time
- Can use one vehicle at a time
- Can pick up golden slimes to upgrade the current weapon
- Can kill enemies
- Dies in one hit
	
**Enemy requirements**
- 16px radius
- Not player controlled
- Their only goal is to run directly at the player
- Deals damage to the player through contact
- Tarr slimes are basic enemies
- Feral boom slimes are exploders (start a 1sec fuse starts when near player), flash red while fuse is lit.
- Rock slimes are armored enemies (increased base HP)
- Have movement speed
- Have health points
- Die when health is zero
- Awards player with points into the currency bank on death

**Zone requirements**
- Determines the stage's appearance
- Lasts for 4 stages
- Last zone is zone 10

**Stage requirements**
- Keeps track of which stage (round) the player is on
- Stage is only as large as the screen
- Summons a fixed number of enemies that increases as the round number increases
- Enemies spawn in waves that get larger as round increases, up to a maximum of 10
- Wave spawn rate increases as the round number increases
- Does not allow the player to leave until all enemies have been killed
- Rewards the player once all enemies have been killed
- Allows the player to go up/down/left/right to the next stage which can rarely be a special stage
- Allows players to teleport to a new zone every 4th stage

**Special stage requirements**
- Can be a vault or challenge room

**Vault requirements**
- Full of pickups for the player, lots of currency, weapons, weapon upgrades, Hydro-showers, dashes, extra life, maybe a Hen-Hen. Each entry in that list is more rare than the last.
- Player has only one exit

**Challenge room requirements**
- Requires that the player face a lot of special enemies or a boss enemy
- Rewards the player much like the vault, but with better odds at attaining rare items

**Item requirements**
- Can be picked up by the player
- Can be weapon pickups
- Can be power ups
- Can be bank pickups
- Can be vehicles
- Can be golden slimes
- Can be currency
- Can be assists

**Weapon pickup requirements**
- All weapons shoot projectiles toward the mouse upon a click. The projectiles move fast enough to cross the screen in 0.75 seconds. The projectile will travel until it hits the side of the screen, an obstacle, or an enemy.
- Occasionally drops from room completion and rarely drops from enemy kill
- The player can only have one
- Chance to be hydro-shotgun (shoots a spread of 6 projectiles that do not penetrate and fires 6 shots per sec)
- Chance to be water balloon launcher (shots explode on contact, shoots 3 shots per sec)
- Chance to be hydro thrower (shots melt slimes, fires continuously in a cone)
- Chance to be water RPG (shots penetrates enemies, killing all in its path, and explodes when it hits a wall or obstacle, shoots 2 shots per sec)
- Chance to be bouncy water gun (bounces off walls twice, penetrates enemies, shoots 4 shots per sec)
- Chance to be hydro minigun (rapidly fires 15 water darts per sec)
- Has limited ammo
- Can be upgraded to have upgraded ammo (deals more damage, turns red on first upgrade, even more damage and purple on second upgrade)
- When upgraded ammo runs out, the upgrade tier is decreased and the new, lower tier is at maximum ammo
- When base ammo runs out, the weapon becomes the default vac-pack (10 base damage, no penetration, 5 shots per second) once more.

**Powerup pickup requirements**
- Occasionally drops from enemy kill
- Player can posses and use any number of power ups
- Chance to be instant kill (lasts 20 seconds, player kills enemies in one hit)
- Chance to be double points (lasts 20 seconds, awards player with double currency from enemy kills and currency pickups)

**Bank pickup requirements**
- Occasionally drops from room completion, rarely drops from enemy kills
- Chance to be hydro shower (adds to hydro shower bank)
- Chance to be dash (adds to dash bank)
- Very low chance to be extra life (adds to extra life bank)

**Vehicle pickup requirements**
- Makes the player invulnerable
- Player cannot pick up other vehicles while in one
- Player can only remain in a vehicle for 10 seconds
- Chance to be slime science drone (flies with WASD, shoots a water minigun with mouse click, aims with mouse movement)
- Chance to be rancher tilling mech (drives with WASD, shoots explosive water shells with mouse click, aims with mouse movement)

**Golden slime requirements**
- Upgrades the current weapon's ammo

**Currency requirements**
- Increases the currency bank's score

**Assist requirements**
- Can be rad slime (30 second aoe damage aura)
- Can be crystal slime (for 20 seconds 3 rock slimes rotate around the player and instant kill slimes it hits, ragdolling them)
- Can be chicken (60 second Hen-Hen companion that floats near the player and shoots a clone of the player's gun in the same direction the player shoots)


