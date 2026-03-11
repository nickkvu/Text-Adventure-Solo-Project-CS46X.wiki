# Assumptions, Dependencies & Constraints

## Assumptions

### Environment
- The player is running Python 3.7 or later
- The game is run from a standard terminal or command prompt (Windows, macOS, or Linux)
- The terminal supports basic text output and screen clearing via `subprocess.run("clear")` or `cls`
- All project files (`main.py`, `data.json`, and all `.py` class files) are in the same directory

### Game Design
- Every room layout defined in `data.json` has a fully enclosed border of `#` wall tiles — the shooting scan loop relies on this to terminate naturally
- The player always spawns at the center tile of the room, which is assumed to always be a floor tile
- There is always at least one floor tile available for each bot and item to spawn on
- The number of bots and items defined in `data.json` will never exceed the number of available floor tiles

### Data
- `data.json` is always valid, well-formed JSON
- All required keys (`room`, `player`, `bot`, `item`, `directions`) are present in `data.json`
- Room layout rows in `data.json` are all the same length

---

## Dependencies

### Runtime Dependencies
| Dependency | Version | Purpose |
|---|---|---|
| Python | 3.7+ | Language runtime |
| `os` | Standard library | OS detection for screen clear command |
| `subprocess` | Standard library | Executing screen clear command |
| `random` | Standard library | Random bot and item spawning |
| `json` | Standard library | Loading `data.json` |

**No external packages required.** There is no `requirements.txt` needed for Sprint 1.

### Development Dependencies
| Tool | Purpose |
|---|---|
| Git | Version control |
| GitHub | Repository hosting and task board |
| Any Python-compatible text editor or IDE | Development (VS Code recommended) |

---

## Constraints

### Technical
- **Terminal only** — the game has no GUI and cannot run in a non-terminal environment (e.g., IDLE's output window may not support screen clearing correctly)
- **Single player only** — the game loop is sequential and single-threaded; no multiplayer capability
- **No persistent state** — there is no save/load system; closing the game loses all progress
- **Grid size** — very large layouts may not display correctly on terminals with small window sizes

### Project
- **Solo development** — all work is completed by one developer; no parallel feature branches in Sprint 1
- **Python 3.7 compatibility** — no features from Python 3.8+ (walrus operator, etc.) should be used to maintain compatibility
- **No external libraries** — to keep the game runnable on any machine without a setup step, all functionality must use the Python standard library only for Sprint 1