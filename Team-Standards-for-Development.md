# Team Standards for Development

**Note:** This is a solo project. Nicholas Vu holds all roles (Scrum Master, Product Owner, Developer). Standards are written to reflect professional practices as if working within a team.


## Team Communications Standards
- All project decisions, blockers, and progress updates are tracked on the GitHub Task Board
- Sprint planning is conducted asynchronously and documented in Sprint Planning Reports through MS Word
- The instructor is treated as the primary stakeholder as deliverables are submitted via Canvas + email per course policy
- All significant design decisions are recorded in the Decision Log wiki page


## Coding Standards
**Language:** Python 3.7+ 

**Style Guide:**
- Singluar tab for indentation
- Descriptive variable and function names (`player_row`, `player_col`, ...)
- Constants in `UPPER_SNAKE_CASE`
- Classes in `PascalCase`
- Functions and Variables in `snake_case`

**Comments:**
- Files contain a docstring at the top describing their purpose
- Incline comments are used for non-obvious logic or whenever it is necessary

** File Organization:**
- One class per file
- `main.py` is the ONLY game entry point


## Testing Plan & How to Run Tests

**Current Approach:** Manual testing per feature before moving to the next stage.

**Manual Test Checklist (run after each change):**
1. Game launches and title screen displays
2. Player spawns at center of grid
3. Bot and item spawn at random floor tiles (not on walls or player)
4. WASD movement works in all four directions
5. Wall collision blocked correctly
6. `move north/south/east/west` and `go up/down/left/right` work
7. `pickup` only works when standing on item tile
8. `shoot` without weapon returns correct message
9. `shoot north/south/east/west` with weapon fires correctly
10. Shot blocked by wall returns correct message
11. Bot takes damage correctly per shot
12. Bot displays `X` after death
13. Room cleared win condition triggers after all bots defeated
14. `help` command opens help screen and returns to game
15. `q` quits cleanly


## Branching & Release
**Current:** Single `main` branch — appropriate for solo Sprint 1 development.

**Going Forward (Sprint 2+):**
- `main` — stable, always runnable
- `dev` — active development branch
- Feature branches named: `feature/weapon-shotgun`, `feature/second-room`, etc.
- Merge to `main` only when feature is complete and manually tested
- Tag releases at each sprint milestone: `v0.1-sprint1`, `v0.2-sprint2`


## Code Review

As a solo project, a formal peer review is not applicable
- Each feature is self-reviewed against the manual test checklist before committing
- Commits are made per feature, not per session, to keep changes reviewable


## CI/CD

**Current:** No automated pipeline. Manual run before each commit.
