# Handoff, Reflection, and Future Work

## Current State of Brawl Stars: Text Edition

The game is feature-complete as of Sprint 3. It is a fully playable five-room terminal
arena combat game. A player can launch the game, navigate five rooms of escalating
difficulty, pick up two distinct weapon types, engage enemy bots with working AI, and
defeat a boss bot to reach the win screen. All game data loads from `data.json` and the
codebase follows a clean class hierarchy with zero external dependencies.

### What is fully implemented
- Five unique room layouts with escalating difficulty (Easy → Medium → Hard →
  Expert → Boss)
- Two weapon types: Blaster (single shot, range 5) and Shotgun (3-pellet spread,
  range 2)
- Bot AI with chase and patrol behavior, directional shooting with line-of-sight,
  and collision-aware movement
- Boss bot (`BossBot`) with a cross-blast mechanic firing in all four directions
  simultaneously
- Player HP, damage system, health bar HUD, and game over condition
- Room transitions with player position reset and weapon carry-over
- Bullet travel animation for both weapon types
- Win screen, game over screen, and ending credits screen
- Full unit test suite: 111 tests across 13 test classes, 83% logic coverage

### Known gaps
- `BossBot` has 0% unit test coverage — its logic is functional but was added
  after the core test suite was written
- `main.py` (display and game loop) has no automated tests — screen clearing and
  rendering require a live terminal to execute

---

## Reflection

### What went well
- The data-driven architecture (`data.json`) proved to be the best single decision
  of the project. Adding rooms, weapons, and entity stats across three sprints never
  required touching game logic — only the JSON file.
- The class hierarchy (`Entity` → `Player`, `Bot`, `Item`) stayed clean and
  extensible throughout. Subclassing `Bot` for `BossBot` in Sprint 3 required
  minimal changes to the rest of the codebase.
- The unit test suite caught real regressions. A mid-Sprint 3 rework of the shotgun
  spread logic was immediately flagged by existing black-box tests before the fix
  was committed.

### What could have been better
- `BossBot` and the graphics overhaul were added outside the original sprint scope.
  Both turned out well, but they should have had test coverage written before code
  freeze — not left as a gap.
- `main.py` grew to 292 lines and mixes the game loop with all display functions.
  Extracting display logic into a `display.py` module would improve readability and
  make the display layer testable.

---

## Future Work

### High priority
- **BossBot test coverage** — Add a `TestBossBot` class to `test_game.py` covering
  `take_damage()`, kill message, cross-blast hit detection, and wall stopping. This
  would bring `bot.py` from 64% to approximately 90% coverage.

### Medium priority
- **Player HP restore on room clear** — Currently HP carries over with no
  restoration, which creates a near-impossible scenario entering the boss room at
  low HP. A `"heal_on_clear"` field in `data.json` on the player object would solve
  this with no logic changes.
- **Refactor `main.py`** — Extract display functions into a separate `display.py`
  module to improve separation of concerns and enable output-capture testing.

### Low priority
- **Additional room layouts** — Add new entries to the `"layouts"` array in
  `data.json`. No code changes required. Possible additions: branching paths,
  locked rooms, a second boss encounter.
- **New weapon types** — Add a new entry under `"items"` in `data.json` with its
  own `shoot_range`, `damage`, and `weapon_type`. If the new weapon requires a
  unique fire pattern, add a new shoot method to `player.py` and branch on
  `weapon_type` in `Player.shoot()`.

---

## Tips for the Next Developer

- **Read `data.json` first** — it is the single source of truth for all room
  layouts, entity stats, weapon stats, glyphs, and screen text. Most questions
  about game balance or content are answered there without touching Python code.
- **Read the test docstrings** — every test class in `test_game.py` has a docstring
  explaining the grid layout being used, the player and bot positions, and the
  intent of each test group. Read these before modifying any logic.
- **Adding a new room** — add a new entry to the `"layouts"` array in `data.json`.
  The `Room` class handles grid building, spawning, and win condition automatically.
  No code changes needed.
- **Adding a new weapon** — add an entry under `"items"` in `data.json`. If the
  fire pattern is new, add a `_shoot_newtype()` method to `player.py` and call it
  from `Player.shoot()` by checking `self.weapon.weapon_type`.
- **The parser is intentionally simple** — to add a new verb or noun, update
  `VALID_VERBS` or `VALID_NOUNS` in `parser.py`. That is the only change needed
  for the parser to recognize new commands.
- **The `occupied` set in `Room.__init__()`** — any new entity type that spawns on
  the grid must be added to this set to prevent spawn collisions.