# Brawl Stars: Text Edition — Project Wiki

**Course:** CS 46X — Capstone Series
**Developer:** Nicholas Vu
**Repository:** [Text-Adventure-Solo-Project-CS46X](https://github.com/nickkvu/Text-Adventure-Solo-Project-CS46X)
**User Guide:** [PDF](https://github.com/nickkvu/Text-Adventure-Solo-Project-CS46X/blob/main/documents/user_guide.pdf)
**Task Board:** [GitHub Projects](https://github.com/users/nickkvu/projects/1)

---

## About

Brawl Stars: Text Edition is a Python-based terminal arena combat game inspired by
the mobile game Brawl Stars. The player navigates a grid-based arena, picks up
weapons, and eliminates enemy bots across five rooms of escalating difficulty —
culminating in a boss fight — entirely through typed commands. The game renders
using multi-line ASCII sprites and requires no external dependencies beyond Python
3.7+.

---

## Quick Start

```bash
git clone https://github.com/nickkvu/Text-Adventure-Solo-Project-CS46X.git
cd Text-Adventure-Solo-Project-CS46X
python main.py
```

To run the test suite:

```bash
python -m unittest test_game -v
```

---

## Wiki Pages

| Page | Description |
|---|---|
| [[Home]] | This page |
| [[Project Overview and Goals]] | Summary, user stories, and full feature checklist |
| [[Requirements and Scope]] | Functional requirements, risks, and out-of-scope items |
| [[System Design]] | Architecture, class hierarchy, and component descriptions |
| [[Assumptions, Dependencies, and Constraints]] | Environment assumptions, runtime dependencies, technical constraints |
| [[Decision Log]] | Key design decisions made during development |
| [[Developer Setup and Project Conventions]] | Setup, project structure, configuration reference |
| [[Team Standards for Development]] | Coding standards, testing standards, branching, CI/CD |
| [[Release Plan and Notes]] | Sprint-by-sprint release notes and known issues |
| [[Demo Script]] | Step-by-step walkthrough for demonstrating the final build |
| [[Handoff, Reflection, and Future Work]] | Current state, reflection, and prioritized future work |
| [[GenAI Usage Log and Citations]] | Generative AI usage log per course policy |

---

## Project Status — All Sprints Complete ✅

| Sprint | Focus | Status |
|---|---|---|
| Sprint 1 | Parser, movement, shooting, pickup, single room | ✅ Complete |
| Sprint 2 | Bot AI, player HP, game over, room transitions | ✅ Complete |
| Sprint 3 | Shotgun, boss room, graphics overhaul, full test suite | ✅ Complete |

### Final Metrics
| Metric | Value |
|---|---|
| Total rooms | 5 |
| Weapon types | 2 (Blaster, Shotgun) |
| Unit tests | 111 |
| Test classes | 13 |
| Logic coverage | 83% |
| External dependencies | 0 |