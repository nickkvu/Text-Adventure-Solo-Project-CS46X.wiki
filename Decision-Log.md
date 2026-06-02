# Decision Log

Short entries recording key design decisions made during development.

## Decision 1 — Enter-to-confirm input instead of real-time keypresses
**Sprint 1**

**Question:** Should movement require pressing Enter after each key, or respond in real-time?

**Options:**
- Real-time input
- Standard `input()` requiring Enter after each command

**Decision:** Standard `input()` with Enter

**Reason:** Fits the text adventure style better and requires no external dependencies.
`curses` or `readchar` would be needed for real-time input, violating the zero-dependency
constraint.

---

## Decision 2 — JSON layout strings instead of procedural grid generation
**Sprint 1**

**Question:** Should room layouts be generated procedurally in code or defined as strings
in `data.json`?

**Options:**
- Procedural generation (border walls only, computed from width/height)
- Layout strings in JSON (`"####################"` etc.)

**Decision:** Layout strings in JSON

**Reason:** Layout strings allow completely custom room designs — corridors, pillars, open
arenas — without any code changes. Procedural generation would be limited to rectangular
rooms. This decision proved its value in Sprints 2 and 3 when four additional rooms with
distinct wall patterns were added purely through `data.json` with no code changes.

---

## Decision 3 — Single `data.json` for all game data
**Sprint 1**

**Question:** Should game data be split into multiple JSON files (one per room, one per
entity type) or kept in a single file?

**Options:**
- Single `data.json` for everything
- Separate files: `rooms.json`, `entities.json`, etc.

**Decision:** Single `data.json`

**Reason:** With one room and a small number of entities, a single file is simpler to
manage and read. The file has grown across three sprints to include five room layouts,
two weapon types, a boss bot, ASCII glyphs, screen text, and direction aliases — and
remains readable as a single file. Splitting is noted as a future option if the project
expands significantly.

---

## Decision 4 — BossBot as a subclass of Bot rather than a separate entity
**Sprint 3**

**Question:** Should the boss be implemented as an entirely new class or as a subclass
of `Bot`?

**Options:**
- Standalone `BossBot` class independent of `Bot`
- `BossBot` subclasses `Bot`, overriding only the differing behavior

**Decision:** `BossBot` subclasses `Bot`

**Reason:** The boss shares all core bot behavior — movement, chase/patrol AI, HP
tracking — and only differs in its `shoot()` and `take_damage()` methods. Subclassing
avoids duplicating ~60 lines of shared logic and keeps the class hierarchy clean.
`Room.__init__()` detects the `is_boss` flag in the layout and spawns a `BossBot`
instance instead of `Bot` automatically.

---

## Decision 5 — Bottommost center tile as player spawn instead of fixed coordinates
**Sprint 2**

**Question:** Should the player always spawn at a fixed coordinate (e.g. row 8, col 10),
or should the spawn point be computed dynamically from the layout?

**Options:**
- Fixed hardcoded spawn coordinates
- Dynamic spawn via `bottom_spawn()` scanning for the lowest floor tile at the center
  column

**Decision:** Dynamic spawn via `bottom_spawn()`

**Reason:** Fixed coordinates would break if a room layout placed a wall at that position.
The dynamic approach guarantees a valid floor tile in every current and future room layout
without requiring manual spawn point configuration in `data.json`.