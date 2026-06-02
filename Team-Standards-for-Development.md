# Team Standards for Development

**Note:** This is a solo project. Nicholas Vu holds all roles (Scrum Master, Product
Owner, Developer). Standards are written to reflect professional practices as if working
within a team.

---

## Team Communication Standards

- All project decisions, blockers, and progress updates are tracked on the GitHub
  Task Board
- Sprint planning is conducted asynchronously and documented in Sprint Planning
  Reports
- The instructor is treated as the primary stakeholder — deliverables are submitted
  via Canvas per course policy
- All significant design decisions are recorded in the Decision Log wiki page

---

## Coding Standards

**Language:** Python 3.7+

**Style Guide:**
- Single tab for indentation
- Descriptive variable and function names (`player_row`, `player_col`, `d_row`,
  `d_col`)
- Constants in `UPPER_SNAKE_CASE`
- Classes in `PascalCase`
- Functions and variables in `snake_case`

**Comments:**
- Every file contains a module-level docstring at the top describing its purpose
- Inline comments are used for non-obvious logic (e.g. shotgun spread axis
  branching, boss pellet tracking)
- Every test class in `test_game.py` contains a docstring explaining the grid
  layout, player/bot positions, and the intent of the test group

**File Organization:**
- One class per file (exception: `Bot` and `BossBot` share `bot.py` due to the
  direct subclass relationship)
- `main.py` is the only game entry point and display layer
- All game balance values live in `data.json` — no hardcoded stats in Python files

---

## Testing Standards

**Final Approach:** Combination of automated unit testing and manual exploratory
testing. The full test suite is the primary regression guard for all game logic.

### Running the Automated Test Suite

```bash
python -m unittest test_game -v
```

All 111 tests should pass with zero failures. Total runtime is under 1 second.

### Running Coverage Report

```bash
pip install coverage
python -m coverage run -m unittest test_game
python -m coverage report --include="entity.py,player.py,bot.py,item.py,room.py,parser.py"
```

Expected output: **83% coverage** across game logic files.

### Manual Test Checklist

Run this checklist after any change to `main.py`, `player.py`, `bot.py`,
`room.py`, or `data.json`:

**Launch and Navigation**
- [ ] Game launches and title screen displays
- [ ] Player spawns at the bottommost floor tile of the center column
- [ ] Bots and items spawn at random floor tiles with no overlaps
- [ ] WASD movement works in all four directions
- [ ] Wall collision blocked correctly with status message
- [ ] `move north/south/east/west` and `go up/down/left/right` work
- [ ] `help` command opens help screen and returns to game
- [ ] `q` quits cleanly

**Combat and Items**
- [ ] `pickup` only works when standing on item tile
- [ ] `shoot` without weapon returns correct message
- [ ] Blaster fires single shot — range 5, damage 1, wall stopping works
- [ ] Shotgun fires 3-pellet cone — range 2, damage 3, spread correct for
      all four directions
- [ ] Bullet travel animation renders before resolving
- [ ] Bot takes damage correctly per shot
- [ ] Bot displays `X` after death
- [ ] Bots move toward player when within chase range
- [ ] Bots patrol randomly when out of chase range
- [ ] Bots shoot and deal damage to player when in line of sight
- [ ] Player HP decreases correctly on bot hit
- [ ] Game over screen displays when player HP reaches 0

**Room Progression**
- [ ] Room cleared condition triggers after all bots defeated
- [ ] Room transition advances to next room with new layout
- [ ] Player position resets on room transition
- [ ] Player weapon carries over between rooms
- [ ] Boss room loads with `BossBot` and open arena layout
- [ ] Boss cross-blast animation renders in all four directions each turn
- [ ] Boss defeated message displays correctly
- [ ] Win screen and ending screen display after Room 5 is cleared

---

## Branching & Release

**Approach used:** Single `main` branch throughout — appropriate for a solo project
with sequential sprint development.

**Release tags:**
- `v0.1-sprint1` — Alpha: single room, parser, movement, shooting, pickup
- `v0.2-sprint2` — Beta: bot AI, player HP, game over, room transitions
- `v0.3-sprint3` — Final: shotgun, boss room, graphics overhaul, test suite

**Recommended branching strategy for future development:**
- `main` — stable, always runnable
- `dev` — active development
- Feature branches: `feature/weapon-shotgun`, `feature/boss-room`, etc.
- Merge to `main` only when feature is complete and all tests pass

---

## Code Review

As a solo project, formal peer review is not applicable.

- Each feature is self-reviewed against the manual test checklist and automated
  test suite before committing
- Commits are made per feature, not per session, to keep history reviewable
- User Acceptance Testing was conducted in Sprint 3 by a classmate playing through
  the full game cold — findings were logged and addressed before final submission

---

## CI/CD

No automated pipeline was implemented. All testing is manual and via the
`unittest` suite run locally before each commit. A future team could integrate
GitHub Actions to run `python -m unittest test_game` automatically on every push
to `main`.