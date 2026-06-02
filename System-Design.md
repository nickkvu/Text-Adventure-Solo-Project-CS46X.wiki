# System Design

## Architecture Overview

The game follows a simple layered architecture:

```
┌─────────────────────────────────────┐
│              main.py                │  ← Entry point, game loop, display
├─────────────────────────────────────┤
│             parser.py               │  ← Parses raw input into (verb, noun)
├─────────────────────────────────────┤
│  Player  │  Bot/BossBot  │  Item    │  ← Game entity classes
├─────────────────────────────────────┤
│              Room                   │  ← Grid, spawning, win condition
├─────────────────────────────────────┤
│             entity.py               │  ← Base class for all entities
├─────────────────────────────────────┤
│            data.json                │  ← All game data (no logic)
└─────────────────────────────────────┘
```

## Class Hierarchy
```
Entity      (entity.py)
├── Player  (player.py)    — hp, weapon, move(), shoot(),
│                            _shoot_single(), _shoot_shotgun()
├── Bot     (bot.py)       — hp, alive, move(), shoot(),
│   │                        take_damage(), _chase_steps(),
│   │                        _patrol_steps()
│   └── BossBot (bot.py)  — overrides take_damage(), shoot()
│                            fires cross-blast in all 4 directions
└── Item    (item.py)      — name, weapon_type, shoot_range,
damage, picked_up
Room        (room.py)      — grid, bots[], items[], is_cleared(),
_spawn(), _build_grid()
```

## Data Flow

```
User types command
↓
parser.py
parse(command) → (verb, noun)
↓
main.py game loop
dispatches to correct handler
↓
┌─────────────────────────────┐
│ player.move()               │  updates player position
│ player.shoot()              │  scans grid, calls bot.take_damage()
│   └── _shoot_single()       │  single ray, range = weapon.shoot_range
│   └── _shoot_shotgun()      │  3 pellets, perpendicular spread
│ item.picked_up = True       │  assigns item to player.weapon
│ bot.move() / bot.shoot()    │  chase/patrol AI, damages player
│ BossBot.shoot()             │  cross-blast, all 4 directions
│ room.is_cleared()           │  checks win condition
└─────────────────────────────┘
↓
display() redraws grid + HUD
(bullet animation renders mid-action via on_step callback)
```

## Key Components

### `main.py`
The entry point and orchestrator. Owns the game loop, calls `display()` after every
action, and dispatches commands to the right object methods. Contains all display
functions (`display()`, `win_screen()`, `game_over_screen()`, etc.) and the
`bot_turn()` helper that iterates over all living bots each turn. Does not contain
game logic — it coordinates and renders only.

### `parser.py`
Takes a raw string and returns `(verb, noun)`. Scans for any recognized verb and noun
in the input, order-independent. Returns `(None, None)` gracefully for unrecognized
input. Keeps all string handling isolated from the game loop.

### `Room`
Owns the grid (built from a layout string in `data.json`), the list of bots, and the
list of items. Handles random spawning via `_spawn()` using an `occupied` set to
prevent entities sharing tiles. Detects the `is_boss` flag in a layout entry and
spawns a `BossBot` instead of `Bot` automatically. Exposes `is_cleared()` for the
win condition check.

### `Player`
Holds position, HP, and current weapon. `move()` handles collision detection against
wall tiles. `shoot()` branches on `weapon.weapon_type` — calling `_shoot_single()`
for the Blaster or `_shoot_shotgun()` for the Shotgun. The shotgun method fires three
independent pellet rays (center + two perpendicular spread rays) each tracking its own
position and stopped state. Both methods accept an `on_step` callback used by
`main.py` to render the bullet animation.

### `Bot`
Active enemy with HP, chase/patrol movement, and directional shooting. `move()`
selects between `_chase_steps()` (moves toward player along dominant axis) and
`_patrol_steps()` (random shuffle of four directions) based on Manhattan distance to
the player. `shoot()` scans all four cardinal directions up to `shoot_range` and
damages the player on a hit. `take_damage()` reduces HP and sets `alive = False`
at 0.

### `BossBot`
Subclass of `Bot`. Overrides `take_damage()` to use a distinct kill message and
overrides `shoot()` to fire simultaneously in all four cardinal directions each turn,
tracking four independent bullet positions. Accepts an `on_step` callback for the
cross-blast animation. All other bot behavior (movement, HP, chase AI) is inherited
unchanged from `Bot`.

### `Item`
Weapon pickup. Holds `weapon_type`, `shoot_range`, and `damage` read from
`data.json`. The `picked_up` flag controls grid visibility and prevents double
pickup. Once assigned to `player.weapon`, its stats drive all combat calculations.

### `data.json`
Single source of truth for all game values. Room layouts, entity stats, weapon
properties, ASCII glyphs, direction aliases, and all screen text live here. No game
balance values are hardcoded in Python files.

---

## Key Assumptions

- All rooms have a fully enclosed border of `#` wall tiles — the shooting scan
  loop relies on this to terminate naturally without bounds checking
- The player always spawns at the bottommost floor tile of the center column
  (computed by `bottom_spawn()` in `main.py`)
- The `occupied` set in `Room.__init__()` guarantees no two entities share a
  spawn tile
- Room layouts in `data.json` always have consistent row widths