# Decision Log

Short entries recording key design decisions made during development.


## Decision 1 -- Enter-to-confirm input instead of real-time keypresses

**Sprint 1**

**Question:** Should movement require pressing Enter after each key, or respond in real-time? 

**Options:**
- Real-time input
- Standard `input()` requiring Enter after each command

**Decision:** Standard `input()` with Enter

**Reason:** Fits the text adventure style better and is also easier to implement without external dependencies.


## Decision 2 -- JSON layout strings instead of procedural grid generation
**Sprint 1**

**Question:** Should room layouts be generated procedurally in code or defined as strings in `data.json`?  

**Options:**
- Procedural generation (border walls only, computed from width/height)
- Layout strings in JSON (`"####################"` etc.)

**Decision:** Layout strings in JSON  

**Reason:** Layout strings allow completely custom room designs (corridors, pillars, open arenas) without any code changes. Procedural generation would be limited to rectangular rooms. One-line `build_grid()` implementation as a bonus.


## Decision 3 — Single `data.json` for all game data

**Date:** Sprint 1 
 
**Question:** Should game data be split into multiple JSON files (one per room, one per entity type) or kept in a single file?  

**Options:**
- Single `data.json` for everything
- Separate files: `rooms.json`, `entities.json`, etc.

**Decision:** Single `data.json`  

**Reason:** With one room and a small number of entities, a single file is simpler to manage and read. Can be split into multiple files in a future sprint if the data grows significantly.