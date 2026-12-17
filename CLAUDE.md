# CLAUDE.md – Havit Professional Pool

Single-file browser game: `havit-pool.html` (~2300 lines, plain JS in one `<script>`, no build/deps). Read `CHANGELOG.md` for the full history and rationale of every system; **append a new entry for every change** (project rule: detailed enough that a model could rebuild the game from it).

## Running / testing
- Open the file in a browser. `window.HPP` exposes internals for tests: `P, G, SEGS, POCKETS, strike, stepWorld, simulate, evaluateShot, createWorld, rackBalls, newGame(breaker,mode,solo), updateGame(dt), Cam, ACam, Commentary, makeHavit, makeAfek, aiPlan, applyQuality, Settings, Scene, CAM, setCam, render3D, renderGame, proj, buildEmb, HFONT, lincAt ...`.
- Scripted test: `HPP.Scene.name='game'; HPP.newGame(0,'9',false);` then loop `HPP.updateGame(1/30)`; drive Havit with synthetic `mousedown/mousemove/mouseup` events on the canvas (lock aim click, then press + drag down + release).
- Syntax check without a browser: `node -e "new Function(require('fs').readFileSync('havit-pool.html','utf8').split('<script>')[1].split('</script>')[0])"`.

## File map (section banners `// ===== n. NAME =====`)
1 Config & palette · 2 Framebuffer & FONT (5x7 Latin; Hebrew via runtime-rasterised system font `hebGlyph`, fallback `HFONT`) · 3 Audio (WebAudio synth) · 4 Physics (ball/ball, cushions with jaws, spin, throw, pockets; `P` constants) · 5 Rules (`evaluateShot` 8-ball, `evaluateShot9` 9-ball, `shooterTargets`) · 6 AI (`aiPlan` generator: shot list → simulated scoring → safeties; 9-ball combo attempts) · 7 Havit/Afek front-view sprites · 8 Commentary (Hebrew `LINES`, `Cam` = Havit bubble, `ACam` = Afek bubble) · 9 Software 3D rasteriser (`R3` colour, `ZB` 1/depth, `setCam`, `proj`, `Q` render scale) · 10 Scene (room, table, shaders, Lincoln Billiard logo, cloth emblem, ball impostors) · 11 Player paper-doll sprites in 3D · 12 Rendering (camera rigs, HUD, mini-map, menus) · 13 Game flow (`newGame`, `startTurn`, `doStrike`, `resolveShot`) · 14 Input (mouse/keys, pointer lock, aim lock → power drag) · 15 Main loop.

## Conventions and gotchas
- Logical screen 640x400; the 3D buffer is `320Q x 200Q` (`Q` 1.5 HIGH / 1 STANDARD, auto-fallback on slow frames), nearest-neighbour scaled. `setCam(…,F,cy)` takes F/cy in 320x200 units. HUD/text draw at native 640x400.
- Modes: `G.mode` `'8'|'9'`, `G.solo`. 9-ball: lowest ball first, a legally potted 9 wins (direct, combo or break), 9 on a foul is re-spotted, fouls give ball in hand.
- Shot flow: left click locks `G.aimLocked`; then hold + drag down sets power; right click unlocks.
- Letter shortcuts use `e.code` (physical key) so they work on non-Latin layouts.
- Hebrew is drawn right-to-left by reversing the string (`rtl`) and needs a system Hebrew font.
- Top-level `const`s defined later in the file (e.g. `G`) are only safe to use inside functions called after init.
