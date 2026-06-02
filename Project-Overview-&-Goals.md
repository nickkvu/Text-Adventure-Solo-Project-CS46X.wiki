# Project Overview & Goals

## Summary

Brawl Stars: Text Edition is a Python-based terminal game inspired by the mobile game
Brawl Stars. The player navigates a grid-based arena, picks up weapons, and eliminates
enemy bots across five rooms of escalating difficulty — culminating in a boss fight —
entirely through typed commands.

## Problem

This project serves as a capstone solo development exercise demonstrating proficiency in:

- Object-Oriented Programming and class hierarchy design
- Game loop architecture and turn-based state management
- Data-driven design via a centralized JSON configuration file
- Text-based UI rendering and natural language command parsing
- Software testing with `unittest` — black-box, white-box, and integration tests

## Who Benefits

- **The Developer (Nicholas Vu)** — builds and demonstrates software engineering skills
  in a self-directed solo project across three sprints
- **Graders & Instructors** — a clear, runnable demonstration of OOP, JSON-driven
  architecture, command parsing, AI behavior, and a full test suite
- **Players** — a fun, lightweight game playable on any machine with Python 3.7+,
  no installation required

---

## Final Feature Checklist

### Core Gameplay
- [x] Game launches with a title screen
- [x] Player navigates a grid arena using WASD or natural language commands
- [x] Wall collision detection with feedback message
- [x] Enemy bots spawn randomly on floor tiles with no overlaps
- [x] Weapon items spawn randomly on floor tiles with no overlaps
- [x] Player can pick up a weapon from their current tile
- [x] Player can shoot in four directions with range and wall stopping
- [x] Bullet travel animation renders frame-by-frame
- [x] Bot takes damage and is destroyed after enough hits
- [x] Room cleared condition triggers when all bots are defeated
- [x] Help screen displays all available commands
- [x] All game data loads from `data.json` — no hardcoded stats

### Combat and AI
- [x] Blaster weapon — single shot, 5-tile range, 1 damage
- [x] Shotgun weapon — 3-pellet cone spread, 2-tile range, 3 damage
- [x] Bot chase AI — moves toward player when within chase range
- [x] Bot patrol AI — moves randomly when player is out of range
- [x] Bot shooting — directional line-of-sight scan, wall-blocked
- [x] Player HP, damage system, and health bar HUD
- [x] Game over condition when player HP reaches 0

### Rooms and Progression
- [x] Five unique room layouts with escalating difficulty
- [x] Room transitions with player position reset and weapon carry-over
- [x] Boss room with `BossBot` cross-blast mechanic (fires all 4 directions)
- [x] Win screen, game over screen, and ending credits screen

### Polish and Architecture
- [x] 5-line ASCII sprite rendering for all entities and tiles
- [x] Weapon ASCII art displayed in HUD when equipped
- [x] Class hierarchy: `Entity → Player, Bot, Item` and `Bot → BossBot`
- [x] `Room` class handles grid building, spawning, and win condition
- [x] Full unit test suite: 111 tests, 13 classes, 83% logic coverage

---

## Sprint Goals Summary

| Sprint | Goal | Status |
|---|---|---|
| Sprint 1 | Playable single-room game with parser, movement, shooting, and pickup | ✅ Complete |
| Sprint 2 | Multi-room progression, bot AI, player HP, game over condition | ✅ Complete |
| Sprint 3 | Shotgun weapon, additional rooms, boss fight, graphics overhaul, full test suite | ✅ Complete |