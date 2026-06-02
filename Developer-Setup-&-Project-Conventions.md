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