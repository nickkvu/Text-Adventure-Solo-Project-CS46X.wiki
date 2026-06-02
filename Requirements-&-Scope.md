# Requirements & Scope

## User Stories

| ID | Story | Status |
|---|---|---|
| US-1 | As a player, I want a game world to explore with rooms and objects | ✅ Sprint 1 |
| US-2 | As a player, I want to type commands to interact with the game | ✅ Sprint 1 |
| US-3 | As a player, I want the game to load from a JSON file | ✅ Sprint 1 |
| US-4 | As a developer, I want a working GitHub repository with documentation | ✅ Sprint 1 |
| US-5 | As a player, I want to pick up weapons and shoot enemies | ✅ Sprint 1 |
| US-6 | As a player, I want enemies that move and fight back | ✅ Sprint 2 |
| US-7 | As a player, I want to progress through multiple rooms | ✅ Sprint 2 |
| US-8 | As a player, I want to be able to use different types of weapons | ✅ Sprint 3 |
| US-9 | As a player, I want rooms of increasing difficulty to challenge me | ✅ Sprint 3 |
| US-10 | As a developer, I want a test suite to verify game logic | ✅ Sprint 3 |

---

## Functional Requirements

### Sprint 1 (Complete ✅)
- Game must be playable using Python 3.7+ with no external dependencies
- All game data must load from `data.json` at runtime
- Player must navigate a grid using WASD and natural language commands
- Player must be able to pick up items from the grid
- Player must be able to fire a weapon in four cardinal directions with range and
  wall stopping
- Bot must take damage and show a defeated marker when HP reaches 0
- Win condition must trigger when all bots in the room are defeated
- A title screen must display on launch
- A help screen must display on the `help` command

### Sprint 2 (Complete ✅)
- Bots must move toward the player when within `chase_range` each turn
- Bots must patrol randomly when the player is outside `chase_range`
- Bots must scan in four directions and deal damage to the player if in range
- Player must have an HP value that decreases when hit by a bot
- A game over screen must display when player HP reaches 0
- A win screen must display when the final room is cleared
- A second room layout must be defined in `data.json`
- The game must transition to the next room when the current room is cleared
- The player position must reset on room transition
- The HUD must display current room number and player HP

### Sprint 3 (Complete ✅)
- A shotgun weapon must fire three pellets in a cone spread pattern
- Each pellet must travel independently and stop at walls or on bot contact
- Rooms 3, 4, and 5 must be defined in `data.json` with increasing bot counts
- Room 5 must spawn a `BossBot` with a cross-blast that fires in all four
  cardinal directions simultaneously each turn
- Bullet travel must render as a frame-by-frame animation before resolving
- All entities and tiles must render as 5-line ASCII sprites
- An ending/credits screen must display after the boss is defeated
- A unit test suite must cover all core game logic classes

---

## Non-Functional Requirements

- Game must run in any standard Python terminal on Windows, macOS, and Linux
- Each game loop iteration must respond to player input without perceptible delay
- Room layouts, entity stats, and weapon stats must be configurable from
  `data.json` without code changes
- The test suite must be runnable with a single command:
  `python -m unittest test_game -v`
- All source files must be compatible with Python 3.7+

---

## Project Risks

| Risk | Likelihood | Impact | Outcome |
|---|---|---|---|
| Scope creep into too many features | Medium | High | Occurred — BossBot and graphics overhaul were added outside sprint scope. Both were positive additions but left a test coverage gap. |
| Complex spread pattern logic | Medium | Medium | Occurred — shotgun spread had an axis bug when firing east/west. Fixed by branching on `d_row` vs `d_col` in `_shoot_shotgun()`. |
| Bot spawning collisions | Low | Medium | Occurred — early spawning placed entities on shared tiles. Fixed with an `occupied` set passed through all spawn calls in `Room.__init__()`. |
| Terminal display instability | Low | Low | Partially mitigated — `subprocess` screen clearing works in standard terminals but may flicker or fail in IDE-embedded consoles. |

---

## Out of Scope

- Multiplayer
- Save/load game state
- GUI or graphical interface
- Sound effects
- Real-time (non-Enter-confirmed) input