# Release Plan & Notes

## Sprint 1 — Alpha Release
**Status:** Complete ✅

### What is New
- Title screen with ASCII art
- Grid-based arena loaded from `data.json` layout
- Player movement with WASD and natural language (`move north`, `go west`)
- Random bot and weapon item spawning each game
- Weapon pickup system (`pickup` command)
- Directional shooting with range and damage from JSON (`shoot north`)
- Bot HP, damage, and death (`X` marker on defeat)
- Room cleared win condition
- Help screen (`help` command)
- Full class hierarchy: `Entity → Player, Bot, Item, Room`
- Two-word command parser

### How to Try It

```bash
python main.py
```

1. Press Enter on the title screen
2. Navigate to the `I` item and type `pickup`
3. Type `shoot north/south/east/west` to attack the `E` bot
4. Defeat the bot to win

### Known Issues at Release
- No game over condition — bots were passive and dealt no damage
- Screen clear may behave differently on non-standard terminals

---

## Sprint 2 — Beta Release
**Status:** Complete ✅

### What is New
- Bot chase AI — bots move toward the player when within `chase_range`
- Bot patrol AI — bots move randomly when the player is out of range
- Bot shooting — directional line-of-sight scan, damages player on hit
- Player HP and health bar displayed in the HUD
- Game over condition — when player HP reaches 0, game over screen displays
- Win screen and game over screen cards
- Second room layout added to `data.json`
- Room transition — clearing a room advances the player to the next room
- Player position resets on room transition
- Room number displayed in HUD

### How to Try It

```bash
python main.py
```

1. Press Enter on the title screen
2. Pick up the Blaster (`pickup`) and shoot the bots before they reach you
3. Clear Room 1 to trigger the room transition
4. Survive Room 2 to reach the win screen — or let bots deal enough
   damage to trigger the game over screen

### Known Issues at Release
- Only two rooms — progression ends after Room 2
- Only one weapon type (Blaster) available
- Screen clear may behave differently on non-standard terminals

---

## Sprint 3 — Final Release
**Status:** Complete ✅

### What is New
- Shotgun weapon — 3-pellet cone spread, 2-tile range, 3 damage per hit
- Rooms 3 (Hard) and 4 (Expert) added with unique layouts and increased bot counts
- Boss room (Room 5) — open arena with a `BossBot` that fires a cross-blast
  in all four cardinal directions each turn
- `BossBot` class subclasses `Bot`, overriding `take_damage()` and `shoot()`
- Bullet travel animation — projectiles render tile-by-tile before resolving
- Full ASCII sprite overhaul — every entity and tile rendered as a 5-line glyph
- Weapon ASCII art displayed in HUD when a weapon is equipped
- Ending/credits screen after boss defeat
- Full unit test suite — 111 tests across 13 test classes, 83% logic coverage

### How to Try It

```bash
python main.py
```

1. Press Enter on the title screen
2. Clear all five rooms using the Blaster (Room 1) and Shotgun (Room 2)
3. Survive Rooms 3 and 4 without a new weapon pickup
4. Defeat the Boss in Room 5 to reach the win and ending screens

### Known Issues at Release
- `BossBot` has 0% unit test coverage — logic is functional but untested
- Screen clear may behave differently on non-standard terminals
- `main.py` display layer has no automated tests