# System Design

## Architecture Overview

The game follows a simple layered architecture:

```
┌─────────────────────────────────┐
│            main.py              │  ← Entry point, game loop, display
├─────────────────────────────────┤
│           parser.py             │  ← Parses raw input into (verb, noun)
├─────────────────────────────────┤
│  Player   │   Room   │ Bot/Item │  ← Game entity classes
├─────────────────────────────────┤
│          entity.py              │  ← Base class for all entities
├─────────────────────────────────┤
│          data.json              │  ← All game data (no logic)
└─────────────────────────────────┘
```


## Class Hierarchy

```
Entity  (entity.py)
├── Player  (player.py)   — symbol, hp, weapon, move(), shoot()
├── Bot     (bot.py)      — symbol, hp, alive, take_damage()
└── Item    (item.py)     — symbol, name, shoot_range, damage, picked_up

Room    (room.py)         — grid, bots[], items[], is_cleared()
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
   ┌───────────────────┐
   │ player.move()     │  updates player position
   │ player.shoot()    │  scans grid, calls bot.take_damage()
   │ item.picked_up    │  sets player.weapon
   │ room.is_cleared() │  checks win condition
   └───────────────────┘
       ↓
   display() redraws grid + HUD
```


## Key Components

### `main.py`
The entry point and orchestrator. Owns the game loop, calls `display()` after every action, and dispatches commands to the right object methods. Does not contain game logic — it just coordinates.

### `parser.py`
Takes a raw string and returns `(verb, noun)`. Scans for any recognized verb and noun in the input, order-independent. Keeps all string handling isolated from the game loop.

### `Room`
Owns the grid (built from a layout string in `data.json`), the list of bots, and the list of items. Handles random spawning via `_spawn()` and exposes `is_cleared()` for the win condition.

### `Player`
Holds position, HP, and current weapon. `move()` handles collision detection. `shoot()` scans tiles in a direction up to `weapon.shoot_range` and calls `bot.take_damage()` on hit.

### `Bot`
Passive entity with HP. `take_damage()` reduces HP and sets `alive = False` at 0. Currently does not move or attack.

### `Item`
Weapon pickup. Holds `shoot_range` and `damage` read from `data.json`. `picked_up` flag controls grid visibility and whether player can equip it.

### `data.json`
Single source of truth for all game values. Room layout, entity stats, weapon properties, and direction mappings all live here. No game balance values are hardcoded.

## Key Assumptions
- All rooms have a fully enclosed border of wall tiles — the shooting scan loop relies on this to terminate
- Player always spawns at the center tile of the room
- Only one weapon item exists per room in the current build