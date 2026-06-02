# Demo Script

Step-by-step walkthrough for demonstrating the final build of Text Adventure:
Brawl Stars Edition. Follow this script for the final presentation and archive demo.

## Setup (Before Demo)

1. Make sure all files are in the same directory:
   - `main.py`, `entity.py`, `player.py`, `bot.py`, `item.py`, `room.py`,
     `parser.py`, `data.json`
2. Open a **standard terminal** (not an IDE console — screen clearing may not work
   correctly in embedded consoles)
3. Run the game:

```bash
python main.py
```

---

## Step-By-Step Guide

### Step 1 — Title Screen
- The title screen displays ASCII art and the game title
- **Says:** *"Press [ENTER] to Start!"*
- Press **Enter**

### Step 2 — Room 1 (Easy)
- The grid renders as a 20×10 arena using 5-line-tall ASCII sprites:
  - `@` — player spawned at the bottom-center floor tile
  - `E` — one enemy bot spawned at a random floor tile
  - `I` — one Blaster pickup spawned at a random floor tile
  - `#` — walls forming the border and interior pillars
  - `.` — open floor tiles
- The HUD shows:
  - HP bar and current HP / max HP
  - Bot HP status
  - Equipped weapon (None at start)
  - Current difficulty and player position

### Step 3 — Movement
- Demonstrate WASD movement:
  - Type `w` + Enter → player moves up
  - Type `d` + Enter → player moves right
- Demonstrate natural language movement:
  - Type `move north` + Enter → player moves up
  - Type `go left` + Enter → player moves left
- Walk into a wall:
  - Type `w` repeatedly until hitting the top wall
  - The game blocks movement and shows: *"You ran into a wall!"*
- **Note:** After every player action, bots take their turn — they will move
  toward the player or shoot if in range

### Step 4 — Help Screen
- Type `help` + Enter
- The full help screen displays all available commands
- Press **Enter** to return to the game

### Step 5 — Picking Up the Blaster
- Navigate to the `I` tile using WASD or direction commands
- Once standing on the tile, type `pickup` + Enter
- The HUD updates to show **Weapon: Blaster** and the Blaster ASCII art appears
- **Say:** *"The player must be standing on the item tile to pick it up. Without
  a weapon, shooting returns an error message."*

### Step 6 — Shooting and Bullet Animation
- Note the bot's position relative to the player
- Type `shoot north` (or the appropriate direction) + Enter
- A bullet animation travels tile-by-tile across the grid before resolving
- The status message shows **"Direct hit! Bot HP: 2"**
- **Say:** *"The Blaster deals 1 damage per shot. The bot has 3 HP."*
- Shoot two more times to destroy the bot
- After the final hit: **"Direct hit! The bot has been destroyed!"**
- The bot tile changes from `E` to `X`

> **Tip:** If the bot is not aligned with the player, demonstrate other outcomes
> first:
> - `shoot north` into a wall → *"Your shot hit a wall!"*
> - `shoot north` with clear space but no bot → *"Your shot didn't reach anything."*
> - Then reposition and shoot toward the bot

### Step 7 — Room Transition
- After all bots are defeated the game displays: