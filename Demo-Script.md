# Demo Script

Step-by-step walkthrough for demonstrating the Sprint 1 build. Follow this script exactly for sprint demos and the Alpha presentation.


## Setup (Before Demo)
1. Make sure all files are in the same directory:
   - `main.py`, `entity.py`, `player.py`, `bot.py`, `item.py`, `room.py`, `parser.py`, `data.json`
2. Open a terminal and navigate to the project directory
3. Run the game:
```bash
python main.py
```


## Step-By-Step Guide

### Step 1 — Title Screen
- The title screen displays with ASCII art and game title
- **Says:** *"Press [ENTER] to Start!"*
- Press **Enter**


### Step 2 — The Room
- The grid renders showing:
  - `@` — the player spawned at the center
  - `E` — an enemy bot spawned at a random floor tile
  - `I` — a weapon item spawned at a random floor tile
  - `#` — walls forming the border and interior pillars
  - `.` — open floor tiles
- The HUD shows Player HP, Bot HP, current Weapon (if any), and position


### Step 3 — Movement
- Demonstrate WASD movement:
  - Type `w` + Enter → player moves up
  - Type `d` + Enter → player moves right
- Demonstrate natural language movement:
  - Type `move north` + Enter → player moves up
  - Type `go left` + Enter → player moves left
- Walk into a wall:
  - Type `w` repeatedly until hitting the top wall
  - **Says:** *"The game blocks movement into walls and shows a status message."*


### Step 4 — Help Screen
- Type `help` + Enter
- The entire Help page will be displayed, showcasing all possible commands to use
- Press **Enter** to return to the game


### Step 5 — Picking Up the Weapon
- Navigate to the `I` tile using WASD or direction commands
- Once standing on the tile, type `pickup` + Enter
- The HUD updates showing **Weapon: Blaster**
- **Say:** *"The player must be standing on the item tile to pick it up. Before picking up a weapon, shooting does nothing."*


### Step 6 — Shooting
- Face toward the bot (note its position relative to the player)
- Type `shoot north` (or the appropriate direction) + Enter
- The status message shows **"Direct hit! Bot HP: 2"**
- **Say:** *"Each shot deals 1 damage. The bot has 3 HP so it takes 3 hits to destroy."*
- Shoot two more times in the same direction
- After the third hit the status shows **"Direct hit! The bot has been destroyed!"**
- The bot tile changes from `E` to `X`
- **Say:** *"The defeated bot stays on the grid as an X marker."*

> **Tip:** If the bot is not in the shoot direction, demonstrate a wall hit first:
> - Type `shoot north` when facing a wall → **"Your shot hit a wall!"**
> - Then reposition and shoot toward the bot


### Step 7 — Win Condition
- After all bots are defeated, the game displays:
  ```
  *** ROOM CLEARED! YOU WIN! ***
  ```
- **Say:** *"Clearing all bots ends the game. Future sprints will transition the player to the next room instead."*


## Commands Reference (for Demo)
| Command | What to Show |
|---|---|
| `w` / `s` / `a` / `d` | Basic movement |
| `move north` | Natural language movement |
| `help` | Help screen |
| `pickup` | Pick up weapon on current tile |
| `shoot north` | Shoot and miss (wall hit) |
| `shoot [direction]` | Shoot and hit bot |
| `q` | Quit the game |
