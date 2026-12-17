# Havit Professional Pool

A pixel-art pool game in a **single HTML file** (`havit-pool.html`, no build step, no dependencies, no assets).
You play as **Havit**, seen from behind while lining up shots, against the rival NPC **Afek**.
Modes: **8-ball vs Afek**, **9-ball vs Afek**, **9-ball solo practice**. Hebrew commentary in speech bubbles.

## Run it
Open `havit-pool.html` in a desktop browser (Chrome/Edge/Safari). Best in its own tab: the first click captures the mouse (pointer lock), Esc releases it.

## Controls
- Aim: move the mouse left/right, or Left/Right arrows (or Z/X); Shift = fine aim. Click the mini-map (bottom right) to point at a spot.
- Shoot: **left click locks the aim**, then **hold and drag down for power, release to strike**. Right click cancels a pull / unlocks the aim. Space: lock, then hold to charge the power bar.
- Spin W/A/S/D (or click the spin ball; works on any keyboard layout), R resets, Q/E elevation, B ball in hand, C call pocket (8-ball), M sound, H help, Esc pause.
- Title menu: 8-BALL, 9-BALL (vs Afek / solo practice), difficulty, graphics HIGH/STANDARD, sound.

## Repo contents
- `havit-pool.html` – the whole game.
- `CHANGELOG.md` – rebuild-grade change log from v1.0.0 to the current version: every system, constant and design decision, so a model can recreate or extend the game.
- `CLAUDE.md` – orientation for Claude Code (file map, conventions, test hooks, gotchas).
- `legacy/havit-pool-2d-v1.1.0.html` – the original top-down 2D version.

## Modding with Claude Code
Clone the repo, run `claude` in it, and ask for changes ("add a 10-ball mode", "make Afek harder", "new cloth colour"). Keep appending to `CHANGELOG.md` after each change (the project convention).
