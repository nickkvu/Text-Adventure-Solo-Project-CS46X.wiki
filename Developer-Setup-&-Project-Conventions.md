# Developer Setup & Project Conventions

## Requirements
- Python 3.7 or later
- No external libraries required to run the game or test suite
- `coverage` module (optional, pip install only) — needed only for coverage reporting

## Getting the Code

```bash
git clone https://github.com/nickkvu/Text-Adventure-Solo-Project-CS46X.git
cd Text-Adventure-Solo-Project-CS46X
```

## Running the Game

```bash
python main.py
```

## Running the Test Suite

```bash
python -m unittest test_game -v
```

## Running Coverage Report (optional)

```bash
pip install coverage
python -m coverage run -m unittest test_game
python -m coverage report --include="entity.py,player.py,bot.py,item.py,room.py,parser.py"
```

## Project Structure

```
Text-Adventure-Solo-Project-CS46X/
├── main.py         # Entry point — run this to start the game
├── entity.py       # Base Entity class (parent of Player, Bot, Item)
├── player.py       # Player class — movement and shooting logic
├── bot.py          # Bot and BossBot classes — AI, shooting, damage
├── item.py         # Item class — weapon pickups
├── room.py         # Room class — grid, spawning, win condition
├── parser.py       # Two-word command parser
├── data.json       # All game data — layouts, stats, glyphs, screens
├── test_game.py    # Full unit test suite (111 tests, 13 test classes)
└── README.md       # Quick start guide
```

## Game Configuration

All tunable values live in `data.json`. You can change any of the following
without touching any Python code:

### Room layouts
Add or edit entries in the `"layouts"` array. Each entry needs:

| Field | Type | Description |
|---|---|---|
| `grid` | list of strings | Each string is one row — use `#` for walls, `.` for floor |
| `num_bots` | int | Number of bots to spawn |
| `num_items` | int | Number of weapon pickups to spawn (0 or 1) |
| `item_type` | string | `"blaster"` or `"shotgun"` (required if `num_items` > 0) |
| `difficulty` | string | Label shown in the HUD |
| `is_boss` | bool | Optional — set `true` to spawn a BossBot instead of Bot |

### Entity stats
Edit the `"player"`, `"bot"`, or `"boss_bot"` objects to tune HP, damage,
shoot range, and chase range.

### Weapon stats
Edit entries under `"items"` (`"blaster"` or `"shotgun"`) to tune damage,
shoot range, and weapon type behavior.

### ASCII glyphs
Edit the `"glyphs"` object to change how any entity or tile is rendered.
Each glyph is a list of exactly 5 strings, each exactly 5 characters wide.

## Conventions

- All game values come from `data.json` — avoid hardcoding stats in Python files
- `main.py` handles display and the game loop only; logic lives in class files
- New weapon types require a new entry in `data.json` and a new shoot method
  in `player.py`
- New room layouts require only a new entry in `data.json` — no code changes needed