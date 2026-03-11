# Developer Setup & Project Conventions

## Requirements
- Python 3.7 or later
- No external libraries required


##  Getting the Code

```bash
git clone https://github.com/nickkvu/Text-Adventure-Solo-Project-CS46X.git
cd Text-Adventure-Solo-Project-CS46X
``` 


## Running the Game

```bash
python main.py
```


## Project Structure
```
Text-Adventure-Solo-Project-CS46X/
├── main.py         # Entry point — run this to start the game
├── entity.py       # Base Entity class
├── player.py       # Player class
├── bot.py          # Bot class
├── item.py         # Item/weapon class
├── room.py         # Room class
├── parser.py       # Command parser
├── data.json       # All game data
└── README.md       # Quick start guide
```


## Game Configuration

All tunable values will live in the `data.json` file. You can change these without touching any Python code.
