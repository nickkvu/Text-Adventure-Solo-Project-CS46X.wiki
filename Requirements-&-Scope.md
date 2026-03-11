# Requirements & Scope

## User Stories

| ID | Story | Status |
|---|---|---|
| US-1 | As a player, I want a game world to explore with rooms and objects | ✅ Sprint 1 |
| US-2 | As a player, I want to type commands to interact with the game | ✅ Sprint 1 |
| US-3 | As a player, I want the game to load from a JSON file | ✅ Sprint 1 |
| US-4 | As a developer, I want a working GitHub repository with documentation | ✅ Sprint 1 |
| US-5 | As a player, I want to pick up weapons and shoot enemies | ✅ Sprint 1 |


## Functional Requirements

### Sprint 1 (Complete)

- Game must be playable using Python 3.7+ and with minimal external dependencies
- Game data must be loaded from a JSON file
- Player must be able to navigate a grid using W A S D and/or natural language commands
- Player must be able to pickup items from the grid
- Player must be able to fire a weapon in four cardinal directions
- Bot must take damage and removed from the grid when HP reaches 0
- Win condition must be trigger when all bots un the room are defeated
- A title screen must be presented upon launching the game
- A help screen must be shown upon the help command


## Non-Functional Requirements

- Game must run in any standard Python terminal on Windows, macOS, and Linux
- Each game loop iteration must respond to input instantly (no delays)
- Room layout must be configurable from `data.json` without code changes


## Project Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Scope creep into too many features | Medium | High | Stick to sprint task board, defer extras to backlog |
| Complex spread pattern logic | Medium | Medium | Implement basic shot first, add spread in isolation |


## Out of Scope
- Multiplayer
- Save/load game state
- GUI or graphical interface
- Sound effects