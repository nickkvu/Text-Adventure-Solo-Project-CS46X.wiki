# Handoff, Reflection, and Future Work 


## Current State of the Brawl Stars: Text Edition

The game after Sprint 1 acts as the Minimal Viable Product; it is a functional single-room text adventure. A player can launch the game, navigate the room, pick up an item/weapon, fire the weapon at the enemy bot, and win by clearing the room. All game data loads from the JSON file, and the codebase follows a clean class hierarchy.

What is **not** implemented: 
- Multiple/unique rooms - only one room exists, the game ends after clearing it
- Bot behavior - bots are passive and do not move or attack
- Player damage - the player cannot currently lose
- Multiple weapon types - only the Blaster exists


## If We Had Two More Weeks

1. **Bot AI** — Simple pathfinding (move toward player each turn) would make the game dramatically more engaging
2. **Shotgun spread** — Fire three projectiles in a cone. The `shoot()` method in `player.py` is already structured to support this with minimal changes
3. **Multiple rooms** — `Room` is already a self-contained object. Adding room progression is mostly a `main.py` loop change and additional room layouts in `data.json`
4. **Game over condition** — Bots dealing damage to the player and a `player.alive` check in the game loop


## Tips for Next Team

- **Adding a new weapon type** — add a new item object to `data.json` with its own `shoot_range` and `damage`, then update `item.py` if new spread behavior is needed. The `shoot()` method in `player.py` already reads from `self.weapon`
- **Adding a new room** — add a new layout to `data.json` and create a new `Room` object in `main.py`. The `Room` class handles spawning and win conditions automatically
- **The parser is intentionally simple** — `VALID_VERBS` and `VALID_NOUNS` in `parser.py` are the only things to update when adding new commands

