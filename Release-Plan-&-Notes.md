# Release Plan & Notes


## Sprint 1 - Alpha Release

**Status:** Complete 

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

Setup/Launch Game:
```bash
python main.py
```

1. Press Enter on the title screen
2. Navigate to the `I` item and type `pickup`
3. Type `shoot north/south/east/west` to attack the `E` bot
4. Defeat the bot to win


### Known Issues
- No game over condition if player were to take damage (bots are currently passive)
- Screen clear may behave differently on non-standard terminals

