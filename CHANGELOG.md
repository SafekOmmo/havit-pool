# Havit Professional Pool — Change Log & Rebuild Specification

This file serves two purposes:

1. **Rebuild spec.** A model reading only this file should be able to recreate the game in high detail.
2. **Change log.** Every later change and tweak gets an entry at the bottom.

Each entry records:
- What was changed (functions, constants, data structures).
- The exact values used.
- Why it was changed.

Source of truth: `havit-pool.html`. It is a single file of plain JS + Canvas with no dependencies and no external assets. Section numbers below match the `// ====== N.` banners in the file.

---

## v1.0.0 — 2026-12-08 — Initial build

**Request:** "make a 2D high quality-pixel game about american pool. Game name is 'Havit Professional Pool' … a top down billiard simulator built on accurate pool based physics. Make a detailed log for each change…"

**Decisions confirmed with the user:**
- Mode: 8-ball vs computer.
- Tech: a single HTML file.
- Photos: they appear on the title screen and as a commentator who reacts to shots.

### 0. Architecture overview

| # | Section | Responsibility |
|---|---------|----------------|
| 1 | CONFIG & PALETTE | resolution, scale, palette, helpers, persisted settings |
| 2 | FRAMEBUFFER & FONT | software renderer (Uint32 framebuffer) + 5×7 bitmap font |
| 3 | AUDIO | WebAudio-synthesized SFX (no files) |
| 4 | PHYSICS | table geometry, balls, CCD stepper, friction, cue strike, simulation |
| 5 | RULES | WPA 8-ball shot evaluation (pure function) |
| 6 | AI | geometric candidate generation, simulation-verified choice, safeties |
| 7 | HAVIT CHARACTER SPRITE | (v1.1.0) procedural pixel-art likeness |
| 8 | COMMENTARY | (v1.1.0) Havit-Cam slide-in pop-ups + frequency control |
| 9 | TABLE BACKGROUND | one-time cached table image (quantized + textured) |
| 10 | RENDERING | table, balls, cue, guides, HUD, overlays, title |
| 11 | GAME FLOW | state machine, shot resolution, turn logic |
| 12 | INPUT | mouse/keyboard |
| 13 | MAIN LOOP | `requestAnimationFrame`, scaling, init, `window.HPP` debug API |

**Main loop:**
- `dt = min(0.05, frameDelta)`.
- On the title scene it calls `renderTitle(dt)`. Otherwise it calls `updateGame(dt)` then `renderGame()`.
- Every frame ends with `ctx.putImageData(FB,0,0)`.

### 1. Display & palette

**Display**
- Internal resolution **640×400**. CSS-scaled by the largest integer factor that fits the window, or by a fractional factor if the window is smaller than 640×400.
- Canvas uses `image-rendering: pixelated`. Page background `#07070c`, with the canvas centered by flexbox.
- Table scale **S = 200 px/m**. The playing-surface origin (x=0, y=0) is at pixel **(PX0, PY0) = (66, 70)**.
- Conversions: `tx(x)=66+200x`, `ty(y)=70+200y`.

**Palette `HEX` (packed into `COL` as ABGR Uint32)**

| Group | Colors |
|---|---|
| UI neutrals | ink `#0b0b12`, navy `#1a1a2a`, slate `#2e2e44`, steel `#4a4a68`, mist `#8a8aa8`, silver `#c8c8dc`, white `#f4f4f0` |
| Felt | feltD `#0d4f2c`, feltM `#157a40`, feltL `#1f9a52`, feltH `#2bb866` |
| Cushion | cush `#11643a`, cushD `#0a3d22` |
| Wood | woodD `#3b1f0f`, woodM `#6b3a1c`, woodL `#9a5a2c`, woodH `#c8874a` |
| Gold | gold `#e8b84a`, goldL `#fff0a0`, goldD `#a8701a` |
| Table details | ivory `#f0ece0`, hole `#050505`, leather `#5a3a22`, chalk `#3a8ad8` |
| UI accents | cyan `#48d8e8`, uired `#ff4a4a`, uigreen `#5aff7a` |
| Old placeholder face (removed in v1.1.0) | skin `#e0ac69`, skinD `#b07a40`, hair `#2a1a10` |

**Ball colors (index = ball number)**

| Ball(s) | Color |
|---|---|
| 0 (cue) | ivory `#f0ece0` |
| 1 / 9 | yellow `#f2c21b` |
| 2 / 10 | blue `#1f4fc8` |
| 3 / 11 | red `#d42828` |
| 4 / 12 | purple `#6a2fa8` |
| 5 / 13 | orange `#f07a1a` |
| 6 / 14 | green `#138a3c` |
| 7 / 15 | maroon `#7a1a24` |
| 8 | black `#141414` |

**Helpers**
- `BAYER4 = [0,8,2,10,12,4,14,6,3,11,1,9,15,7,13,5]`; `bayer(x,y) = BAYER4[(y&3)*4+(x&3)]/16`.
- `hash2(x,y)`: integer hash built from `Math.imul` with constants 374761393, 668265263 and 1274126177, mapped to [0,1).
- `gauss()`: Box–Muller.
- `ease`: easeInOutQuad.

**Settings** `{diff:1, sound:true}` are persisted in `localStorage['havitSettings']`.

### 2. Software renderer & font

- `FB = ImageData(640,400)`; `fb32 = Uint32Array` view.
- All drawing writes to the global target `TGT`. This is normally `fb32`; it is temporarily the background buffer while `buildBackground` runs.
- Primitives:
  - `pset` and `fillRect`: rounded and clipped.
  - `frameRect`.
  - `shadePx(x,y,f)`: multiplies RGB by f.
  - `dimAll(f)`.
  - `line`: Bresenham with optional dash period and phase.
  - `circleFill`.
  - `ring(cx,cy,r,c,dash)`: pixels where `|dist−r|<0.5`.
  - `bevelBox(x,y,w,h,fill,hi,lo)`: 1 px highlight on the top/left edges, 1 px shadow on the bottom/right edges.
- **Font:** 5×7 bitmap. Each glyph is 7 row values; bit 16 is the leftmost pixel. Advance is 6 px × scale.
  - Covers A–Z, 0–9 and `. , ! ? : ; ' " - + / ( ) % & # = < > _ * [ ] | ° ·`. Lowercase text is upper-cased.
  - `text(str,x,y,col,scale,shadowCol)`, `textC` (centered), `textW = len·6·sc − sc`, `wrap(str,maxChars)`.
  - Glyph rows, e.g. `A=[14,17,17,31,17,17,17]`, `0=[14,17,19,21,25,17,14]`. The full table is in the file.

### 3. Audio (WebAudio, created on the first user gesture)

- Master gain 0.6. White-noise buffer of 0.5 s.
- Per-type throttle of 22 ms. Everything is muted when `Settings.sound` is false.

| Type | Sound |
|---|---|
| `ball` | sine 2300–2800 Hz, 45 ms + sine 4800–5200 Hz, 20 ms + highpass noise (3.5 kHz), 18 ms; volume `0.04+0.55x`, where x = impact speed / 4 |
| `cush` | sine 150→80 Hz, 90 ms + lowpass noise (900 Hz), 50 ms |
| `cue` | bandpass noise (1.8 kHz, Q 1.5), 35 ms + triangle 1100 Hz, 30 ms |
| `pocket` | sine 95→60 Hz, 180 ms + three lowpass noise "rattles" at +40/110/170 ms |
| `ui` / `select` | square blips at 880 Hz / 660+990 Hz |
| `win` | square arpeggio 523-659-784-1046 Hz |
| `lose` | 392-330-262 Hz |
| `foul` | sawtooth 200→120 Hz |

### 4. Physics

**Frame**
- Right-handed: x runs right along the table length, y runs down the screen, z points **into** the table. Up is (0,0,−1).
- SI units throughout.

**Constants `P`**

| Name | Value | Meaning |
|---|---|---|
| L, W | 2.54, 1.27 | 9 ft playing surface (m) |
| R, M | 0.028575, 0.17 | ball radius (m), mass (kg) |
| G | 9.81 | gravity |
| MU_S | 0.20 | sliding friction, ball–cloth |
| MU_R | 0.013 | rolling resistance |
| MU_SP | 0.022 | spin (z) friction; z-spin decays at `5·MU_SP·G/(2R)` rad/s² |
| E_BB, MU_BB | 0.95, 0.06 | ball–ball restitution and friction (throw) |
| E_C, MU_C | 0.75, 0.20 | cushion restitution and friction |
| DT | 1/240 s | fixed step |
| CORNER | 0.081 | jaw point distance from the corner along each rail (mouth ≈114 mm) |
| SIDE | 0.0635 | side-pocket jaw half-opening (mouth 127 mm) |
| CUSH_W, WOOD_W | 0.045, 0.075 | cushion and wood widths (m) |
| SQUIRT | 0.035 | cue-ball deflection: rad per unit of side offset |
| VMIN, VMAX | 0.2, 11.0 | cue-ball speed range (m/s) |

- Moment of inertia I = 2/5·M·R². Impulses are computed per unit mass.
- Power mapping: `V = VMIN + (VMAX−VMIN)·p²`, with the inverse `vToPower`.
- `BALL_PX = R·S ≈ 5.715 px`.

**Table geometry (`buildTable`)**

Six cushion pieces, each running from jaw point A to jaw point B along a rail line, with an outward normal:
- Top rail: `(C,0)→(L/2−SIDE,0)` and `(L/2+SIDE,0)→(L−C,0)`. Bottom rail: the same at y=W.
- Left rail: `(0,C)→(0,W−C)`. Right rail: `(L,C)→(L,W−C)`.

Jaw segments start at A and B:
- **Corner jaws** make 142° with the rail: direction (cos 142°, ±sin 142°) = (∓0.7880, ∓0.6157), mirrored per corner. Short rails use the transposed direction (∓0.6157, ∓0.7880).
- **Side jaws** make 104°: direction (±0.2419, ∓0.9703).
- Each jaw runs until it reaches the cushion's outer line (depth CUSH_W): `t = CUSH_W/|d·out|`.

Segment records and normals:
- Each segment is stored as `{ax,ay,bx,by,ux,uy,nx,ny,len,jaw}`.
- The normal faces a reference point: the table center for rails, or a point in the pocket throat for jaws (`A − railDir·0.03 − out·0.01`).
- The cushion polygon `[A,B,jawEndB,jawEndA]` is used for drawing.

**Pockets** `{id,name,type,x,y,r(drop radius),ax,ay(AI aim point),bis(inward bisector),hole(visual radius)}`:

| id | name | center | drop r | aim point | visual hole |
|---|---|---|---|---|---|
| 0 | TOP LEFT | (−0.012, −0.012) | 0.048 | (0.02, 0.02) | 0.057 |
| 1 | TOP SIDE | (L/2, −0.026) | 0.045 | (L/2, −0.01) | 0.054 |
| 2 | TOP RIGHT | (L+0.012, −0.012) | 0.048 | (L−0.02, 0.02) | 0.057 |
| 3–5 | BOTTOM LEFT / SIDE / RIGHT | mirrored in y | | | |

A ball drops when its center is inside a drop circle. As a safety net, any ball more than 0.07 m outside the table bounds goes into the nearest pocket.

Verified acceptance:
- Corner at 45°: center-line error ±30 mm accepted, ±40 mm rejected.
- Fast balls at shallow angles rattle out more.
- Side pocket straight in: ±20 mm accepted.

**Ball state:** `{n,x,y,vx,vy,wx,wy,wz,on,ori(3×3 row-major, local→world),cush,hit,hx,hy}`.

**Rack (`rackBalls`)**
- Apex on the foot spot (0.75L, W/2). Rows advance by `(2R+0.00012)·cos30°`.
- The 8 sits in the center of row 3. The back corners are one solid and one stripe (random side). The rest is shuffled.
- The cue ball starts at (0.2L, W/2).
- (Tuned during this build, see v1.0.1) Each ball is jittered ±0.5 mm in x and y, then 40 relaxation passes push apart any pair closer than `2R+0.05 mm`.

**Stepper `stepWorld(w,dt)`: event-driven CCD inside each fixed step**
1. Up to 200 iterations. Find the earliest event within the remaining time:
   - **Ball–ball** (at least one ball moving): solve `|d+vt| = 2R` with the half-b quadratic. Separating pairs (`d·v ≥ 0`) are ignored; already-overlapping approaching pairs give t=0.
   - **Ball–segment** (moving ball): first the line part, one-sided — only if `v·n<0` and the signed distance `d0 > −R/2`; `t=(R−d0)/(v·n)`, or 0 if `d0≤R`; the projection must lie on the segment. Then both endpoint circles of radius R.
2. Advance all balls linearly to the event and resolve it. Repeat.
3. Then for each ball: rotate its orientation (main world only), apply cloth friction, orthonormalize every 120 steps, and run the pocket test.

**Ball–ball response (`collideBB`)**
- Normal n from a to b; `vrel=(va−vb)·n`.
- `Jn=(1+E_BB)·vrel/2`; `va −= Jn·n`, `vb += Jn·n`.
- Contact slip, with ω×(±Rn) giving the surface velocities:
  - `sx = (vax − R·waz·ny) − (vbx + R·wbz·ny)`
  - `sy = (vay + R·waz·nx) − (vby − R·wbz·nx)`
  - `sz = R(wax·ny − way·nx) + R(wbx·ny − wby·nx)`
- Remove the normal component, then `Jt = min(MU_BB·Jn, |s|/7)` and `f = −Jt·ŝ`.
- `va += f`, `vb −= f`. Both balls get the same `Δω = 5/(2R²)·(R n × f) = 5/(2R²)·(R·ny·fz, −R·nx·fz, R(nx·fy − ny·fx))`.
- This produces cut-induced and spin-induced **throw**.
- The record captures the first hit (ball number) and the cut angle (acos of the cue velocity against the normal), plus the first-contact position of each ball.

**Cushion response (`collideCush`)**
- `vn=v·n<0`; `Jn=−(1+E_C)·vn`; `v += Jn·n`.
- Slip at contact `r=−R n`: `s = (vx + R·wz·ny, vy − R·wz·nx, R(wy·nx − wx·ny))`, normal part removed.
- `Jt = min(MU_C·Jn, |s|/3.5)`; `f=−Jt·ŝ`; `v += f.xy`.
- `Δω = 5/(2R²)·(r×f) = k·(−R·ny·fz, R·nx·fz, R(ny·fx − nx·fy))`.
- Sidespin therefore changes the rebound angle, and rails impart running english.
- The record notes: `railAfter` (any rail contact after the first hit), `railBalls` (object balls that touched a rail), `jaw` set, and `b.cush++` (non-jaw contacts only since v1.1.0).

**Cloth (`cloth(b,dt)`)**
- Contact velocity `u = (vx + R·wy, vy − R·wx)`.
- **Sliding** (`|u|>1e-4`):
  - `dv = MU_S·G·dt`; `k = min(1, |u|/(3.5·dv))` prevents overshoot.
  - `v += −û·dv·k`; `wx += −(5/2R)·(−ûy)·dv·k`; `wy += (5/2R)·(−ûx)·dv·k`.
  - u decays at 7/2·μg.
- **Rolling:** speed −= `MU_R·G·dt`; below 0.004 m/s the ball stops. Then the rolling constraint is enforced: `wx = vy/R`, `wy = −vx/R`.
- **z-spin** decays linearly toward 0. A stopped ball with |ω_xy| < 0.05 is zeroed; |wz| < 1 is zeroed.

**Orientation:** Rodrigues rotation by |ω|·dt about ω̂, left-multiplied onto `ori`.

**Cue strike `strike(ball, angle, V, a, b, elevDeg)`**
- a = right-english offset and b = top/bottom offset, both as fractions of R, clamped to radius 0.5 by the UI.
- Directions:
  - Cue direction `d = (cosθ·f, sinθ)`, where z points into the cloth.
  - Side `s = (−fy, fx, 0)`.
  - Face-up `u = −(d×s)`.
- Contact point `P = R(−d·c + s·a + u·b)`, with `c = √(1−a²−b²)`.
- Spin `ω = 5V/(2R²)·(P×d)`. This gives follow and draw (natural roll at b=0.4), side spin, and masse/swerve when elevated.
- Velocity is `V·d_xy`, rotated by the squirt angle `−a·SQUIRT`.

**AI simulation**
- `cloneWorld` creates a lightweight copy with `sim=true` and no orientation.
- `simulate(w, cuePos, shot)` runs at most 14 s of game time. A full break simulation takes about 30 ms.

**Aim ray**
- `castRay` reuses the TOI functions with a unit-velocity probe and t ≤ 10.
- (v1.1.0) If the ray escapes through a pocket, the guide stops at the table edge ±0.05 m.

Verified numbers (console tests):

| Test | Result |
|---|---|
| Stun shot from 0.15 m at 3 m/s | cue ball keeps 0.079 m/s; object gets 2.86 m/s |
| 30° cut at 2 m/s | separation 84°; object thrown ≈3° |
| Rolling ball at 1 m/s straight into a rail | rebound ratio 0.685 |
| Rolling ball at 1 m/s | ≈3.9 m of travel without rails |

### 5. Rules (`evaluateShot(state, rec)`, WPA 8-ball)

`state = {groups[2], shooter, isBreak, cleared, called}`. Returns `{foul, reason, win, lose, cont, assign, respot8, rerack}`.

**Break**
- Scratch → foul ("SCRATCH ON THE BREAK").
- 8 pocketed → `respot8`.
- Legal = any object ball pocketed **or** ≥4 distinct object balls touched a rail.
- Illegal → `rerack`, and the opponent breaks. (Simplification: the incoming player always chooses to re-rack.)
- Shooter continues if the break was legal, there was no foul, and a ball was pocketed.
- The table is always open after the break.

**Normal shot**
- Fouls:
  - No ball hit.
  - Open table: hitting the 8 first.
  - Groups assigned: the first contact must be your group (or the 8 once your group is cleared).
  - No ball pocketed and no rail touched after contact.
  - Scratch (this reason overrides the others).
- 8 pocketed:
  - Before your group is cleared, or with the table open → lose.
  - Combined with a foul → lose.
  - In a pocket other than the called one → lose.
  - Otherwise → win.
- Open table + legal pot → assign the group of the first ball pocketed; continue.
- Otherwise continue only if you pocketed one of your own balls.

**Penalty:** a foul gives the opponent ball in hand **anywhere** (modern WPA), including after a break scratch.

**8 respot:** foot spot, nudged in 3 mm steps toward the foot rail, then toward the head, until it is free.

Not implemented: three-foul rule, push-out, the incoming player's re-break choice, and calling shots other than the 8.

### 6. AI

**Difficulty table `DIFFS`**

| Level | aimErr° σ | power σ | topN | spins (b) | power multipliers | position weight | banks | guide obj / cue px |
|---|---|---|---|---|---|---|---|---|
| EASY | 1.3 | 12% | 3 | [0] | [1.3] | 0 | no | 150 / 90 |
| MEDIUM | 0.5 | 6% | 5 | [0, 0.25] | [1.1, 1.6] | 0.6 | no | 85 / 50 |
| HARD | 0.2 | 3.5% | 7 | [−0.3, 0, 0.3] | [1.0, 1.5, 2.2] | 1.0 | yes | 45 / 25 |
| PRO | 0.07 | 1.5% | 9 | [−0.35, 0, 0.3] | [0.95, 1.3, 1.8, 2.6] | 1.4 | yes | 26 / 0 |

The "guide" columns also set the **human's** aim-line lengths at that difficulty.

**`geomShot(w, cue, T, pocket, aimPoint)`**
- `u` = unit vector from T to the aim point. Ghost ball `G = T − 2R·u`; it must lie inside the table.
- Cut cosine must be ≥ 0.21 (≤78°).
- Pocket approach `ca = −u·bis`:
  - Side pocket: `ca ≥ 0.6`, factor `0.1 + 0.9·√((ca−0.6)/0.4)`.
  - Corner pocket: `ca ≥ 0.45`, factor `0.55 + 0.45·min(1,(ca−0.45)/0.4)`.
- Obstructions: no other ball within 2R of segment C→G, or of segment T→aim (direct shots only).
- `score = cos^1.5 · exp(−0.3·dCT − 0.55·dTP) · pocketFactor · mult`.

**Banks (HARD/PRO):** mirror the pocket aim point across the line where a ball center meets the rail (y=R, y=W−R, x=R, x=L−R), skipping pockets on that rail. `mult = 0.45`.

**`estSpeed`**
- `vr = √(2·MU_R·G·(dTP+0.25))`; object speed `vo = 1.47·vr`.
- `cueAt = vo / max(0.25, cos) / 0.975`.
- Multiply by 1/0.78 if `dCT > 0.4`, else by 1/0.9; add 0.1; cap at `0.75·VMAX`.

**`aiPlan` generator** (yields after each simulation; the main loop runs it for ≤9 ms per frame)
1. **Break:** place the cue ball in the kitchen at `(0.2L, W/2 ± 0.175 random)`. Aim at the ball nearest the foot spot. `V = VMAX·(0.88..0.98)`, `b = −0.05`.
2. **Ball in hand:** `aiPlaceCue` tries every target × pocket × distance {0.2, 0.35, 0.55} m × angle offset {0, ±0.3 rad} behind the ghost ball, and keeps the best geometric score.
3. **Pot search:** take the top-N candidates. For each power multiplier × spin, simulate and evaluate.
   - Discard fouls and losses, and shots where the target is not pocketed or the turn does not continue.
   - `score = 1 + 2·geom + 3·pos·bestNextGeom(+0.5 if group cleared)`. A win scores 1000.
4. **Safety** if nothing pots: for each legal target, try full-ball and ±(asin(1.5R/d)) thin hits at 0.9 / 1.5 / 2.4 m/s.
   - Keep legal outcomes; `score = −3·opponentBestGeom + 2·(continues)`.
   - Fallback: full-ball hit on the nearest legal target at 2.5 m/s.
5. **Execution noise:** `angle += N(0, aimErr°)`, `V *= 1 + N(0, pwrErr)`. On the break: 0.25° and 3%.
6. **Animation:** the cue turns along the shortest arc over `0.45 + 0.25·|Δ|` s (easeInOut), pulls back over 0.5 s, then strokes.

### 9. Table background (`buildBackground`, built once into `BG`)
1. Using Canvas2D paths:
   - Fill ink.
   - Wood rectangle: the playing area expanded by 0.12 m, in woodM.
   - Felt band: expanded by CUSH_W, in feltM.
   - Pocket leathers (hole + 3 px).
   - Holes.
   - Cushion polygons (cush).
2. **Quantize** every pixel to the nearest of {ink, woodM, feltM, cush, leather, hole}, which removes antialiasing.
3. **Felt pass**:
   - `l = 1 − 0.62·(0.85ex² + ey²) + noise·0.12`
   - `tone = floor(3.1l − 0.45 + bayer − 0.5)`, clamped to 0..3 and mapped to feltD..feltH. This gives a dithered spotlight vignette.
4. **Wood pass**:
   - Grain `g = sin(b·0.9 + 2.4·sin(a·0.035 + b·0.35) + 0.8·sin(a·0.13 + b))`, where a runs along the rail and b across it.
   - `tone = floor(1.45 + 0.9g + noise·0.5 + (bayer−0.5)·0.7)` → woodD..woodH.
5. **Cushions:** 5% of pixels in cushD for speckle.
6. Details:
   - Outer bevel lines: woodH on top/left, woodD on bottom/right; rounded outer corners.
   - feltH nose line along every segment.
   - Dithered 2 px shadow under the top and left cushions.
   - Woodsy highlight arc on the pocket leathers.
   - Diamonds at L·k/8 (k≠4) on the long rails and W·k/4 on the short rails: a 3×3 plus shape.
   - Dotted head string at L/4; 2×2 spots at the foot, head and center.
   - "HAVIT" logo at 3× scale in the felt center, checker-dithered one tone lighter.

### 10. Rendering

**Balls (`drawBall(n, ori, cx, cy, rad, bright)`)**
- Each pixel inside the radius becomes a sphere normal `(dx/re, dy/re, nz)` with `re = rad+0.35`.
- World direction `(nx, ny, −nz)` → local coordinates via oriᵀ → `surface()` color:
  - Cue ball: two red dots at the |lz| > 0.93 poles.
  - |lx| > 0.84: white number spot, with a dark center at > 0.965.
  - Stripes: colored band at |lz| < 0.55, white elsewhere.
- Light `L = norm(−0.45, −0.6, 0.66)`; shade `0.3 + 0.78·max(0, n·L)`; the rim (outer 1.1 px) ×0.8.
- Quantized to levels [0.46, 0.66, 0.85, 1.0] with 0.8×Bayer dithering.
- Specular (half vector): `>0.975` → white pixel; `>0.94` → 35% toward white.
- Shadow: checker-dithered ×0.55, offset (+2, +2).
- Sinking: over 0.32 s the ball lerps to the pocket center, its radius goes to ×0.55 and its brightness to ×0.3.

**Cue stick (`drawCue`)**
- 250 px long, plotted at 0.5 px steps. Width grows from 1.3 to 4.0 px.
- Three tones per section (left highlight / mid / right shade):

| Position along cue (t) | Section |
|---|---|
| 0–0.012 | chalk tip |
| <0.04 | white ferrule |
| <0.6 | maple shaft |
| <0.62 | silver joint |
| <0.95 | wood butt, gold inlay rings at 0.69–0.71 and 0.78–0.80 |
| rest | dark bumper |

- Shadow: dithered, offset (+3, +5).
- Tip position: `cue − dir·(BALL_PX + 2 + pull) + perp·a·BALL_PX`. Pull is `6 + 70·power` while aiming; during the stroke it is `pull·(1−k²) − 4k²` over `0.16 − 0.08p` s.

**Aim guides (human, aim phase)**
- Animated dashed white line to the ghost ball, and a ghost-ball ring.
- Target ring and object-ball line: green if the target is legal, red if not. Length = `guideObj` px.
- Cue tangent line in cyan: `guideCue·|sin|` px.
- Cushion hit: short mirror line, ≤30 px.

**HUD (top 44 px)**
- Player panels at x=4 and x=404 (232×36):
  - Active panel is bevelled gold, with a blinking arrow.
  - Name (CPU shows its difficulty), group / "OPEN TABLE" / "ON THE 8-BALL", `RUN n`.
  - Seven mini ball icons (r 3.8, fixed `ICON_ORI`); potted balls are shown as rings.
- Center: "HAVIT PRO POOL", the status line, and a sub-line (ball in hand / called pocket).

**Side panels**
- Power bar on the left (x 13, y 84, 16×222): 27 segments colored green/gold/orange/red, plus a % readout.
- Spin ball on the right, centered (619, 104), r = 17 representing an offset of 0.55. There is a dotted 0.5 limit ring, crosshairs and a red tip marker.
- Elevation readout with a mini diagram.

**Bottom bar (y 350–400)** — see v1.1.0.

**Other screens**
- Banner: centered at (320, 186); text at 2× scale with an optional sub-line; lasts 1.8 s.
- Called pocket: pulsing dashed gold ring.
- Ball-in-hand: the cue ball follows the mouse with a green/red validity ring; in the kitchen a gold head-string line is shown.
- Pause: Resume / Restart / How to play / Main menu.
- Game over (after 1.2 s): winner, reason, stats table (shots, balls potted, fouls, best run), Play again (alternates the breaker) / Main menu.
- Help overlay: controls and rules.

**Title scene**
- Scrolling 16 px diagonal stripes (navy / `#12121a`).
- "HAVIT" logo at 7× scale, colored per row (goldL ×2, gold ×3, goldD ×2):
  - Drop shadow (+4, +5) and a 2 px ink outline.
  - Per block: a white or goldL top line and a goldD bottom line.
- "PROFESSIONAL POOL" at 2×, with a gold underline.
- Menu at 2× with arrow + Enter or mouse. Left/right changes difficulty.
- Portrait frame at (450, 30) with a gold border, a "HAVIT" plate and "THE FACE OF THE GAME".
- A felt strip with 7 decorative 9 px balls bouncing and rolling.

### 11. Game flow

**Phases:** `aim` → (`place`) → `stroke` → `roll` → `resolveShot` → `startTurn`.
- The CPU goes `think` → `aiAim` → `stroke` → `roll`.
- `over` ends the game.

**`newGame(breaker)`:** rack, open groups, `isBreak`, ball in hand restricted to the kitchen, stats reset.

**`doStrike`**
- Reset the shot record and the per-ball counters.
- Store `shotInfo {shooter, isBreak, called, cleared, safety, sx, sy}`.
- Call `strike()`.

**Roll phase**
- Accumulate dt (≤0.05 s) and step at 240 Hz, at most 60 steps per frame.
- When nothing is moving and no sink animation is playing, zero all velocities and resolve.

**`resolveShot`**
1. evaluate → stats → commentary → apply.
2. Rerack banner, or game over.
3. respot8, assign groups.
4. On a foul: ball in hand anywhere for the opponent, plus a FOUL banner.
5. On continue: add own pots to the run.
6. Otherwise: switch turns with a "YOUR TURN" / "CPU'S TURN" banner.

**8-ball call:** when the shooter's group is cleared, the call is the pocket best aligned with the predicted object-ball direction when the aim ray hits the 8. **C** cycles a manual override. The AI calls its planned pocket.

### 12. Controls

| Input | Action |
|---|---|
| Mouse move | Aim (angle from cue ball to cursor) |
| Shift + mouse | Fine aim: perpendicular mouse delta × 0.0012 rad |
| ← / → | Rotate 0.3° (0.03° with Shift) |
| Drag | Press, drag backwards, release to shoot. Power = backward drag / 100 px. Right-click cancels. |
| Hold Space | Triangle-wave power charge with a 1.6 s period; release to shoot |
| W/S, A/D | Top/bottom and left/right spin ±0.05 (clamped to 0.5) |
| Click / drag spin ball | Set spin |
| R | Reset spin and elevation |
| Q / E | Elevation ∓/± 2.5°, range 0–45° |
| Click cue ball (ball in hand) | Pick it up; click again to place (validated: on the table, no overlap, in the kitchen for the break) |
| C | Cycle called pocket |
| M | Sound on/off |
| Esc | Pause |

### Debug API
`window.HPP = {P, G, SEGS, POCKETS, strike, stepWorld, simulate, evaluateShot, createWorld, makeBall, rackBalls, newRec, castRay, Cam, Commentary, makeHavit, updateGame, newGame, Scene}`.

`HPP.updateGame(1/60)` can be looped synchronously to fast-forward whole games.

---

## v1.0.1 — 2026-12-08 — Break and HUD tuning (found in testing)

**Rack imperfection**
- *Problem:* a perfect rack (0.12 mm gaps) averaged 0.28 balls potted and 6 balls to rails per break.
- *Change:* ±0.5 mm random jitter per ball, plus 40 overlap-relaxation passes.
- *Result:* about 1.0 ball potted and 9.6 balls to rails over 25 trials. This matches real 9-ft breaks.

**Power bar:** an empty bar no longer shows its first segment at 0% (`if (pw<=0.005 || (f>pw && i>0)) continue;`).

---

## v1.1.0 — 2026-12-09 — Havit becomes the face of the game; Havit-Cam comment pop-ups

**Request:**
- Use the reference picture of Havit and put him into a fancy pool player suit.
- For hard shots by the player, pull his face in from the side of the screen to say something, then swoosh back.
- Specific comments will be added later.
- Make separate graphics for those comments.
- A comment should pop up on average every 3rd–4th shot.

### Removed
- Photo upload pipeline: `HAVIT_PHOTOS`, `Photos`, `processPhoto`, the placeholder face, the "LOAD PHOTOS" menu item, the P key, drag-and-drop, the hidden file input.
- The old bottom-bar typewriter `Comment` system.
- The "PRO" text on the foot rail.

### Section 7 — Havit sprite (procedural likeness, from the reference photo)

**Generator**
- `makeHavit(size, expr, mouthOpen, blink)` rasterizes a **64×64 design grid** at any size: pixel center → design coordinates `((x+.5)·64/size, …)`.
- Line half-width scales with resolution: `hl = 0.6·max(1, 64/size)`. Glasses use `gl = max(0.38, 0.55·lw)`.
- A 1 px ink outline is added around the silhouette. Transparent pixels are 0.
- Results are cached in `HAVIT_CACHE` by key.

**Expressions**
- `neutral`: hooded eyes, closed lips.
- `happy`: brows +0.8, smile with teeth.
- `wow`: brows +1.8, wide eyes, O-mouth.
- `sad`: inner brow ends raised, frown.
- `open`: talking mouth frame.
- `blink`: lid line.

**Palette `HV`**

| Feature | RGB values |
|---|---|
| Skin | [201,142,98], shade [168,113,74], dark [132,84,56], highlight [226,174,132] |
| Hair | [20,14,16] / [62,48,54] |
| Beard | [24,18,18] / [58,46,46] |
| Brows | [18,12,12] |
| Glasses frame | [206,210,220] / [126,130,144] |
| Lens tint | 16% toward [225,235,248] |
| Eyes | white [236,232,226], pupil [38,24,18] |
| Mouth | lip [178,100,96], lip line [112,56,56], teeth [246,246,240], inside [48,16,20] |
| Waistcoat | [24,24,32], pinstripe [44,44,60], sheen [62,62,82] |
| Shirt | [242,242,238] / [198,198,210] |
| Bow tie | [206,32,42] / [128,16,24] |
| Gold | [236,188,76] / [164,110,26] |
| Earrings | silver [210,214,224] |

**Layer order (first match wins)**

`sx` = x mirrored about 32, so features are symmetric.

1. **Glasses:** round frames r = 5.2 at (26, 31.2) and its mirror. Bridge at y = 29.6, |x−32| < 1.6. Temples at sx 19.3–21.2, y = 30.
2. **Eyes:** at (26, 32), rx 2.6, ry 1.15 (1.6 for wow). Pupil r 1.15 at (26.3, 32.1). Hooded lid (skin shade) above y = 31.3 except for wow.
3. **Brows:** from sx 21.3 to 29.7.
   - Center line y = 25.0 − lift − 0.4·sin(πt). For sad, +0.6 − 1.6t instead.
   - Thickness 1.0 + 0.25(1−t).
4. **Mouth (per expression):** centered at (32, ~41.6).
5. **Earrings and ears:**
   - Silver hoops: ring r 1.15 at (18.6, 35.6), lower half only.
   - Ears: ellipses at (18.8, 31.6), r 2.4 × 3.7, with an inner shade.
6. **Facial hair**
   - Moustache: ellipse (32, 39.9), r 6 × 1.9, for y > 38.4.
   - Full beard: ellipse (32, 33), r 14 × 17.6.
     - Cheek line `y > 33.2 + (11−|x−32|)·0.42` when |x−32| < 11; otherwise sideburns from y > 31.
     - Texture `sin(3.1x+0.7y)·sin(2.3y−0.4x) > 0.6` → highlight.
7. **Nose:** nostrils y 37.3–38.5, |x−32| 0.7–2.5. Right-side shade strip. Tip highlight at (31.6, 36.6).
8. **Curly hair**
   - Bumpy ellipse (32, 21), r 16.6 × 12.8, scaled by `1 + 0.07·sin(11θ+0.5) + 0.04·sin(23θ)`, for y < 31.
   - Over the face only above the hairline `y < 20.8 + 0.03·(x−32)²`.
   - Curl texture `sin(1.7x + 2.2·sin(1.2y))·sin(1.6y + 2·sin(0.9x)) > 0.45` → highlight.
9. **Face:** ellipse (32, 30), r 12.6 × 15.5. Right-side shade when `x−32 > 6.5 + 0.12(y−30)`. Forehead highlight ellipse at (27.5, 22).
10. **Neck:** |x−32| < 5.6, y 40–52.
11. **Suit:** ellipse (32, 75), r 31.5 × 27, for y > 46.5.
    - Bow tie at y = 52.4: knot |x−32| < 1.3; wings |x−32| < 5.8 with height 0.45|x−32| + 0.7; outer tips dark.
    - Collar wings.
    - Shirt V with half-width `6.8 − 0.42(y−49)`, a center placket and buttons at y = 56 / 60.5.
    - Gold piping along the V.
    - White shirt sleeves beyond `23 + 0.35(y−48)`.
    - Gold pocket square: two peaks at x 42 / 44.2, x 40.8–45.4, y 53–56.
    - Gold buttons beside the V at y = 57 / 61.5.
    - Satin sheen within 2.4 of the V.
    - Pinstripes every 3.4 units.
    - Armhole sheen.

### Section 8 — Havit-Cam pop-ups (the separate comment graphics)

**`LINES`** — **placeholder text, to be replaced by the user's specific comments.**

Keys: `welcome, hard, breakBig, breakOne, breakDry, breakScratch, illegal, pot, cut, long, bank, combo, multi, run, helped, rattle, miss, safety, scratch, foul, win, lose`.

Template tokens: `{P}` player name, `{K}` count, `{R}` foul reason. `lineFor(key, vars)` avoids repeating the previous line immediately.

**`Cam`** — one pop-up at a time, with a one-slot queue.
- Item fields: `{text, mood, hard, side, t, shown, dur}`.
- `dur = 0.3 + max(2.6, 1.0 + 0.055·chars)`.
- Typewriter speed: 50 chars/s after the slide-in.

**`renderCam()` layout**
- Card 300×92 at y = 238.
- Swoosh in over `IN = 0.3 s` with easeOutBack (overshoot 1.70158) from off-screen to x = 8 (left) or VW−308 (right). Swoosh out over `OUT = 0.25 s` with a cubic ease-in.
- While moving, 10 dashed speed lines trail behind the card (white, every 3rd gold, lengths 40–110 px).
- Card: navy bevel box, gold outer border, goldD inner frame.
- **Portrait window** 76×76 next to the screen edge the card came from:
  - Spotlight background: radial and dithered — steel/slate/navy, or blue/gold for hard shots.
  - `makeHavit(76, expr, mouthOpen)`. The mouth flaps at 9 Hz while text types, with a 1 px bob.
  - Gold frame, and a gold "HAVIT" name plate (44×11) overlapping the bottom.
- **Speech bubble:** ivory, 1 px ink outline with cut corners, and a 7-step tail pointing at the face. Ink text wraps at `floor((bw−12)/6)` characters, up to 6 lines at 11 px.
- **Hard shots:**
  - Red "HARD SHOT!" ribbon (120×15, goldL border) above the card.
  - "wow" expression.
  - 8 rotating gold sparkle rays around the portrait.
- **Side:** the card enters from the **left** when the cue ball ends on the right half, otherwise from the right. This keeps the action visible.

**Expression from mood:** hard → wow, good → happy, bad → sad, else neutral.

**`Commentary` frequency control**
- Each resolved shot calls `offer(key, vars, mood, {force, hard, side})`. `since` increments.
- A line is shown only if `force` is set or `since ≥ due`. `due` is randomly 3 or 4, re-rolled after every shown comment → about one comment per 3.5 shots.
- **Forced:** your hard shots, game win/loss, and the welcome line at game start.
- Measured over 4 auto-played games: 5/17, 10/41, 3/18 and 4/18 non-forced pop-ups per shots.

**Hard-shot rule (human only, in `resolveShot`)**

A hard shot is a non-break shot with no foul and no loss that pots at least one of your own balls, **and** at least one of these is true:
- The potted ball banked off a cushion (non-jaw).
- It was a combination (the potted ball is not the first ball hit).
- Two or more balls were potted.
- The cut angle was over 50°.
- The object ball traveled more than 1.4 m.
- Cue travel to contact plus object travel is more than 2.1 m.

**Comment-key priority:** win > lose > hard > break variants > foul/scratch > pot variants (helped, multi, combo, bank, cut, long, run, pot) > rattle / safety / miss.

### Other changes in this version
- **Bottom bar:** a 40 px idle Havit with a spotlight and a blink every 4.3 s, "HAVIT IS WATCHING...", and two lines of control hints.
- **Title:** 128 px Havit on a spotlight. He blinks every 3.7 s and smiles (talking) for 1.6 s in each 7 s cycle.
- **Game-over card:** 40 px Havit, happy if you win, sad if you lose.
- **`collideCush`:** only non-jaw contacts increment `b.cush`, so pocket rattles no longer count as banks.
- **Aim guide:** a ray that exits through a pocket mouth stops at the table edge ±0.05 m and draws no reflection.
- The "X IS ON THE 8" announcement is now a banner instead of a comment.

**Verification**
- 4 full auto-played games (scripted random human vs Medium CPU) finished with no errors; the CPU won each one by legally potting the 8.
- Pop-up and sprite checked visually in the browser.

**Release**
- Added a `<meta name="claude:search">` description after `<title>`.
- Published as a private artifact, "Havit Professional Pool", version `1796809040-bbf1`.

---

## v2.0.0 — 2026-12-09 — 3D revamp: you play as Havit, every shot from behind his back

**Request:** "revamp the game from a top down pool game to a game where the player plays as Havit. make the game into a 3D game with pixelated 2D elements, each shot is taken from Havit's back." Then: "start the revamp, ask questions if unclear and log everything."

**Decisions confirmed with the user:**

| Question | Answer |
|---|---|
| Opponent | A rival NPC. The user will provide the design later; for now, "the simplest replacement" (a placeholder). |
| Who comments | Havit reacts, to his own shots and to the rival's. |
| Moving to the next shot | Instant cut: no walking, no camera glide. |
| Overview | A tiny top-down view in the corner of the screen. |
| The 2D version | Not answered, so kept by default as **`havit-pool-2d.html`** (an untouched copy of v1.1.0). |

**Unchanged and still valid:** sections 1–6 of v1.0.0/v1.0.1 (config, framebuffer and font, audio, the complete physics, rules, AI) and the Havit face sprite (section 7 of v1.1.0). The physics frame is untouched: x right, y down in the top view, z into the table.

**Replaced:** the v1.0.0 sections "9. Table background" and "10. Rendering" (`buildBackground`, `BG`, `renderTable`, 2D `renderAimGuides`, `cueTipPos`, `renderCueStick`, `renderPlace`, `ballShadow`, the 2D `drawCue`). Also removed the bottom bar with the idle Havit, and the title's 2D felt strip with bouncing balls (`initTitleBalls`).

**Tech note:** the earlier estimate suggested Three.js. Instead, the 3D is a **small software rasteriser written into the file**. It keeps the game a single file with no dependencies, works offline, and gives exact control over the pixel look. Measured: about 11.5 ms per frame on average during auto-play.

### New section layout of `havit-pool.html`

1 CONFIG & PALETTE · 2 FRAMEBUFFER & FONT · 3 AUDIO · 4 PHYSICS · 5 RULES · 6 AI · 7 HAVIT FACE SPRITE (front view: title, pop-ups, wall portrait) · 8 COMMENTARY · **9 3D ENGINE** · **10 3D SCENE** · **11 PLAYER SPRITES (3D paper dolls)** · **12 RENDERING (3D view, HUD, mini-map)** · 13 GAME FLOW · 14 INPUT · 15 MAIN LOOP

### Section 9 — 3D engine (software rasteriser)

**Buffers**
- `R3`: Uint32 colour buffer, **320×200** (`RW`, `RH`).
- `ZB`: Float32 depth buffer storing **1/depth** (larger = nearer). Both are cleared every frame; `R3` is cleared to `#020203`.
- `upscale()` copies each R3 pixel into a 2×2 block of the 640×400 `fb32`. The HUD is then drawn at full 640×400, so the 3D has chunky pixels and the UI stays crisp.

**Render frame:** X = physics x, Y = physics y, **Z = up** (metres above the felt). The felt is Z=0, ball centres are at Z=R.

**Camera:** `setCam(px,py,pz, tx,ty,tz, F, cy=RH/2)`
- `f = normalize(target − pos)`.
- `r = normalize(−f.y, f.x, 0)`: horizontal, the shooter's right, consistent with the top-down view.
- `u = r × f`, negated if `u.z < 0`.
- Projection: `sx = 160 + F·(d·r)/(d·f)`, `sy = cy − F·(d·u)/(d·f)`.
- `cy` is a vertical lens shift (principal point), used to frame Havit low on the screen.
- `NEAR = 0.03`.

**Helpers**
- `toCam(x,y,z)` writes `Tx,Ty,Tz`. `proj()` returns `{x,y,iz,k=F·iz}`, where `k` converts metres to pixels at that depth.
- `rayDir(sx,sy) = f + r·(sx−160)/F − u·(sy−cy)/F`. Its forward component is 1, so the ray parameter t equals depth.
- `rayPlane(sx,sy,z)` picks a point on a horizontal plane (used for placement). `raySphere` hit-tests the cue ball.

**Polygons**
- `drawPoly`: transform the vertices, clip against z ≥ NEAR (Sutherland–Hodgman, single plane), project, reject if off-screen, then fan-triangulate.
- `rasterTri`: bounding box plus barycentric edge functions (pixel centres, epsilon −1e−6). It interpolates 1/z and world/z linearly in screen space, giving perspective-correct world coordinates. It depth-tests `iz > ZB`, then calls the **surface shader** `sh(wx,wy,wz,px,py)` and writes colour and depth. No back-face culling.

**Lines:** `line3D(a,b,col,dash,phase,bias=0.004)` clips to the near plane, uses DDA with 1/z interpolated along the line, and passes when `iz·(1+bias) ≥ ZB`. It never writes depth. `circle3D` is built from 32 segments.

**Balls:** `drawBall3D(n, ori, x, y, z, bright, ghost)` draws an exact ray–sphere impostor per pixel:
- Per-pixel depth.
- Normal N → physics-frame vector `(N.x, N.y, −N.z)` → ball-local coordinates via `ori`ᵀ → `surface()` (stripes, number disc and the cue ball's red dots, as in 2D).
- Light direction: towards the lamp at (L/2, W/2, 1.0).
- Diffuse term `0.3+0.78·max(0,N·L)`, multiplied by ×0.8 where `N·V < 0.35`; quantised to `SHADE_LV` with Bayer dithering.
- Specular from the half vector: above 0.985 → white; above 0.95 → +35% towards white.
- Ghost ball: checkerboard white/mist pixels with no depth write.

**Shadows:** `ballShadows` draws a decal on the felt plane for each ball.
- Centre offset 5% away from the table centre; radius 0.95R; the outer 30% is checkerboard.
- A pixel is darkened ×0.55 only where the depth buffer shows the Z=0 plane (`|ZB − 1/t| < 0.4%`).

**Cue stick:** `drawCue3D(cg)` draws a tapered capsule, radius 6.5 mm at the tip to 14.5 mm at the butt, length 1.47 m.
- The segment is clipped to depth ≥ NEAR+0.02 and then projected.
- Each pixel's screen parameter t is converted to the 3D parameter as `u = t·izB/iz`, which gives the radius and the colour band `cueCols(s/len)`. The bands are the same as the v1 cue: chalk, ferrule, maple shaft, joint, butt wood with gold rings, bumper.
- Cross-section shading: light / mid / dark by signed perpendicular distance, with a dark rim.

### Section 10 — 3D scene

**Shaders:** surfaces are shaders that choose a tone from a ramp with `dith(ramp, l, x, y)` = `ramp[round(l·(n−1) + (bayer−0.5)·0.85)]`. Lighting model: `lampL(x,y) = 1 − 0.55·(ex²·0.85 + ey²)` with `ex = (x−L/2)/(L/2+0.05)`, `ey = (y−W/2)/(W/2+0.05)` (the same pool of light as the 2D felt).

**Ramps (hex)**

| Ramp | Colours |
|---|---|
| FELT | #06301a #0d4f2c #157a40 #1f9a52 #2bb866 |
| CUSH | #04200f #0a3d22 #11643a #157a40 #22a058 |
| WOOD | #1a0c05 #3b1f0f #6b3a1c #9a5a2c #c8874a |
| LEATH | #140b05 #2e1c0e #4e321c #6e4a2a |
| CARPET | #0a0406 #170810 #260c18 #381224 #4c1a30 |
| PAT | #120c06 #22180a #3a2a10 #5a4418 |
| WALL | #05050a #0a0a16 #121224 #1a1a34 #242446 |
| PANEL | #0a0604 #160c06 #24140a #341e10 #4a2c18 |
| LAMP | #03140a #08301c #10502e #1a7444 #2a9a60 |
| BRASS | #5a3a0e #a8701a #e8b84a #fff0a0 |
| NEON | #2a0a20 #5a1a44 #a02a78 #ff4fb0 #ffd0ee |
| CYAN | #06202a #0e4050 #1a8aa0 #48d8e8 #d0faff |

Pocket hole: #050505 with a 7 mm rim of #1c120a.

**Heights**
- Cushion top `HC` = 0.037 and rail top `HR` = 0.040.
- Floor Z = −0.79 (table height) and ceiling Z = 2.4.
- Apron bottom Z = −0.20; `OW = CUSH_W + WOOD_W` = 0.12.

**Geometry (`buildScene` → `MESH` of quads)**
- **Room:** x ∈ L/2 ± 4.5, y ∈ W/2 ± 3.5. Floor, ceiling and 4 walls.
- **Legs:** 6 boxes, 0.13 m square, at the 4 corners and the 2 mid-sides (±0.03 outside the playing area), from the floor to −0.2.
- **Aprons:** 4 outer faces from −0.2 to HR, with face brightness 0.7 / 1.0 / 0.55 / 0.85 for −y, +y, −x, +x. A dark underside.
- **Rail tops:** 4 quads at HR. The long rails span x ∈ [−OW, L+OW]; the short rails span y ∈ [−CW, W+CW].
- **Inner rail faces:** dark, from −0.06 to HR. They are seen only through the pocket mouths and show as a 3 mm seam above the cushions.
- **Felt:** one quad at Z=0 over [−CW, L+CW] × [−CW, W+CW].
- **Cushions:** each `CUSH_POLYS` piece [A, B, eb, ea] becomes a top at HC, a vertical nose face A–B and two vertical jaw faces. These match the physics segments exactly.
- **Lamp:** box x L/2±0.85, y W/2±0.21, z 0.95–1.08 (flag `lamp`), plus 2 rods to the ceiling. The lamp is drawn **only in the orbit shots** (title and game over), because in play it would block the view.

**Shaders**
- **`shFelt`:**
  - Pocket holes: `p.hole` radius, with a rim.
  - Lamp light, normalized `(lampL−0.2)/0.85`, plus hash noise ±0.045 (300 cells/m).
  - Dithered "HAVIT" felt logo, 0.022 m cells centred on the table, adding +0.22 on a checkerboard.
  - Foot and head spots: ±9 mm squares, +0.3.
- **`mkCushTop`:** 0.8 × light, plus +0.3 within 8 mm of the nose line.
- **Nose face:** a highlight on the top 7 mm.
- **Jaws:** 0.35 × light.
- **`mkRailTop`:**
  - Pocket hole, then a 16 mm leather ring with a gradient.
  - Mother-of-pearl diamonds (|dx|+|dy| < 12 mm; white core < 5 mm) at L·k/8 (k ≠ 4) on the long rails and W·k/4 on the short rails, centred on the rail.
  - Wood grain `sin(b·180 + 2.4·sin(a·7+b·70) + 0.8·sin(a·26+b·200))`.
  - Inner-edge highlight (6 mm) and outer-edge shade.
- **Apron:** grain plus a brass inlay strip at z ∈ (−0.058, −0.045).
- **Floor:** burgundy carpet with a gold diamond lattice (period 0.5 m on x±y, line 5%). Light `0.18 + 0.62·e^(−0.8·r)` from the table edge, ×0.45 under the table.
- **Walls:**
  - Wainscot panels below 0.95 m (panel pitch 0.83 m, bevel highlights), then a brass chair rail to 1.0 m.
  - Wallpaper above, with stripes of 1/7 m.
  - Decorations by wall. In each wall's coordinate `a`, left→right is as seen from inside the room:
    - **+x wall:** pink neon "HAVIT" (0.06 m font cells, top at 2.02 m, with a flicker `0.82 + 0.12·sin(2.3t)` and a glow halo) above a cyan "PRO POOL" (0.03 m cells).
    - **−y wall:** a gold-framed **portrait of Havit**, 0.8×0.84 m. It samples `makeHavit(64,'happy')` and has a brass plaque.
    - **+y wall:** a cue rack with 7 cues and 2 brass bars.
    - **−x wall:** a framed 8-ball poster.

### Section 11 — Player sprites (HD-2D paper dolls)

**Construction**
- Havit and the rival are **2D pixel sprites built from flat parts** whose anchor points live in 3D around the cue ball. Each part is projected, sized by perspective (`k = F/depth`) and depth-tested, so the figure sits correctly in the scene for every camera.
- Primitives: `pEllipse(cx,cy,rx,ry,iz,fn)` and `pCapsule(a,b,ra,rb,fn)` (tapered, depth interpolated along the axis).
  - Each has a 1 px ink outline written slightly farther away (`iz·0.9985`), so a nearer part draws its outline over farther parts.
  - Fill functions receive normalized coordinates. Ellipses get (u,v); capsules get (t along the axis, s = −1..1 across).
- Parts are sorted far → near before drawing.

**Pose (`POSE`)**
- Each entry is metres [f, r, u]: f = forward along the aim, r = shooter's right, u = height above the felt. The origin is the cue ball centre on the felt.
- Right-handed stance: the body sits left of the cue line, the head is over the cue and the cue arm hangs over the cue.
- A breathing bob of ±3 mm, `sin(1.7t)`, is applied to everything.

| Part | Position | Size (m) |
|---|---|---|
| bridge hand | [−0.215, −0.03, 0.016] | ellipse 0.05 × 0.034 |
| left wrist → elbow | [−0.27, −0.07, 0.03] → [−0.47, −0.22, 0.09] | r 0.03→0.037, cuffed sleeve |
| left elbow → shoulder | → [−0.68, −0.29, 0.18] | r 0.038→0.046 |
| head | [−0.53, −0.05, 0.27] | rx 0.10, ry 0.116 |
| neck | [−0.58, −0.06, 0.22] → [−0.66, −0.09, 0.2] | r 0.042/0.046 |
| collar | [−0.665, −0.09, 0.205] | ellipse 0.075 × 0.04 |
| back (waistcoat) | [−0.74, −0.1, 0.18] → [−1.06, −0.1, 0.1] | r 0.165→0.14 |
| shoulders (white shirt) | at the two shoulder points | ellipses 0.052 × 0.05 |
| right shoulder → elbow | [−0.72, 0.08, 0.2] → [−0.96, 0.05, 0.44] | r 0.046→0.04 |
| right elbow → hand | hand = the point 1.0 m from the cue tip along the cue | r 0.038→0.032 |
| right hand | at the hand point | ellipse 0.045 × 0.04 |

**Back of Havit's head (`drawHeadBack`)**
- **Hair:** curly, using `hairTex((u+3)·14, (v+3)·14, curly)`. Lit curls `hairH`, a dark rim where u²+v² > 0.8, and extra highlights on top (v < −0.5).
- **Nape:** skin where v > 0.74 and |u| < 0.55.
- **Ears:** at ±0.97 rx.
- **Silver hoop earrings:** 12-dot rings at (±0.99 rx, +0.42 ry).
- **Silver glasses temple arms:** lines from (±0.95 rx, −0.02 ry) to (±0.88 rx, −0.48 ry).
- **Beard:** patches at the jaw line, (±0.72 rx, +0.6 ry), drawn behind the head.

**Clothes**
- Waistcoat back: black satin with a sheen band at s ∈ (−0.6, −0.25), a centre seam, **gold piping** where |s| > 0.84, and a strap with a gold-checker buckle at t ∈ (0.55, 0.62).
- Sleeves: white shirt with fold lines and a shaded side. Cuffs with a gold cufflink.

**Rival (PLACEHOLDER until the user supplies the design)**
- The same doll with a different palette: short brown hair (#583a1e / #80562f), grey suit (#424450), pale-blue shirt (#d0deee).
- No glasses, no earrings, no beard.
- Name "RIVAL".

### Section 12 — Rendering

**Camera rigs (`RIG`)**
- Each rig is applied relative to the **anchor** (cue ball x,y and aim angle a):
  - Position = anchor − f·back + r·side at height `up`.
  - Target = anchor + f·ahead at Z=0.
  - Then focal length `F` and lens shift `cy`.

| Rig | back | side | up | ahead | F | cy |
|---|---|---|---|---|---|---|
| aim | 2.4 | 0.2 | 1.45 | 0.8 | 430 | 70 |
| roll | 2.6 | 0.1 | 2.0 | 1.2 | 300 | 88 |

- The **aim** rig uses a long lens from well behind so Havit reads at true proportions (closer rigs made his back fill the screen; see the tuning notes below).
- **Roll:** after the strike the camera eases (`ease`, 1.1 s) from the aim rig to the roll rig, a higher overview, while Havit **stays down** in his follow-through.
- **Instant cut:** the rig is rebuilt from the anchor every frame. The anchor is re-synced each frame in aim, think, aiAim and stroke, and frozen at the strike.
- **Safety clamp:** the camera position is clamped inside the room with a 0.2 m margin.
- **Place (ball in hand):** a 3D overhead view, `setCam(L/2, W/2+0.75, 2.25 → L/2, W/2+0.02, 0, F=200)`.
- **Title and game over (after 0.8 s):** an orbit, `θ = 0.12·t + 0.6`, position (L/2 + 3.0·cos θ, W/2 + 2.1·sin θ, 1.25), looking at (L/2, W/2, −0.1), F=230.

**Cue geometry (`cueGeom`)**
- Visual elevation is max(elev, 4°).
- Tip = ball centre + d·(R + 4 mm + pull) + right·a·R + up·b·R, where d is the unit vector tip → butt.
- `pull` by phase:
  - aim: 0.015 + power·0.22
  - think: 0.04 ± 0.015 sin
  - stroke: `pullM·(1−k²) − 0.012·k²`
  - roll: −0.012 − 0.07 (follow-through over 0.12 s)

**Frame order (`render3D`)**
1. Mesh, then lamp rods.
2. Ball shadows, then the called-pocket ring (rail height, pulsing).
3. Sinking balls (sink 2.4R below the felt in 0.32 s, so the hole hides them), then balls.
4. Human aim guides and the ball-in-hand ring.
5. Place ghost.
6. Player doll, then the cue (after the doll, so the head correctly hides the part of the cue under his chin).

**Aim guides (3D)**
- Drawn on the felt at Z = 3 mm, as a dashed white line to the contact point.
- Ghost-ball impostor plus a ring.
- Target ring (green if legal, red if not) and object path, length `guideObj/200` m.
- Cue tangent path (cyan), length `guideCue/200·sin`.
- Rail reflection (mist) when no ball is hit.
- These are the same difficulty-based lengths as v1.

**Mini-map (the user's "tiny top-down view on the corner")**
- At (40, 52), 48 px/m, 132×72 px, with a gold bevel frame.
- Shows wood, cushions, felt, pockets, diamonds, every ball (1.7 px discs; stripes get white pixels), the aim line to the first contact with a ghost ring, the called pocket, the kitchen line while placing, and a dot where the shooter stands (gold = Havit, mist = rival).
- Clicking or dragging on it aims the cue at that point.

**HUD changes**
- Names are "HAVIT" and "RIVAL · <DIFF>". Status lines are "YOUR SHOT, HAVIT", "RIVAL THINKING…" and so on.
- The spin/elevation panel now has a dark backing box.
- A "MOVE CUE BALL (B)" button appears under the map when you have ball in hand.
- One hint line at y=389. The banner moved up to y≈150.
- The game-over card reads "HAVIT WINS!" / "RIVAL WINS" with columns HAVIT / RIVAL.
- **Title:** the orbiting 3D room dimmed ×0.6 behind the logo and menu ("PLAY AS HAVIT", …). The portrait caption reads "YOU PLAY AS HAVIT"; the version reads "V2.0 3D".

### Section 8 / 13 — Commentary and game flow changes
- `LINES` is now `{me:{…}, rival:{…}}`. Havit speaks in the first person about his own shots (`me`) and reacts to the rival's (`rival`). **The text is still placeholder; the user will supply the real lines.**
- `lineFor(key, vars, who)`. `Commentary.offer(…, {who})`.
- Mood is computed from the shooter's view, then **inverted for rival shots**. Havit looks happy when the rival misses and sad when the rival pots.
- The hard-shot rule is unchanged and applies only to Havit's shots.
- Pop-up side: the card enters from the side opposite the cue ball's final **screen** x position.
- `autoAim()`: at the start of each turn the cue points at the nearest legal ball (on the break: the ball nearest the apex spot), so the behind-the-back view always opens on something useful.
- **Ball in hand:**
  - `B`, the button, or clicking the cue ball in 3D opens the overhead place view (`enterPlace`). The original position is kept in `placeFrom`.
  - Click to drop (validated as before); Esc cancels.
  - Placement uses `rayPlane(mouse/2, Z=R)`.
- `G` gains `anchor {x,y,a,elev,sa,sb}`, `shooter`, `rollT` and `placeFrom`. `doStrike` calls `syncAnchor()` and sets `rollT=0`.

### Section 14 — Controls (new for the behind-the-back view)

| Action | Control |
|---|---|
| Aim | Mouse **movement** left/right (relative): 0.0032 rad/px, or 0.00035 rad/px with Shift. Arrow keys: 0.4°, or 0.03° with Shift. |
| Aim from the map | Click or drag on the mini-map. |
| Shoot | Hold the left button and pull the mouse **back (down)**: power = Δy/130 px, capped at 1. Release to shoot. Space charge still works. Right-click cancels. |
| Spin / elevation / call pocket | Unchanged: WASD or the spin ball, R, Q/E, C. |
| Ball in hand | B |
| Help | H |

Moving over the HUD (top bar, power bar, spin panel, mini-map, ball-in-hand button) does not swing the aim. Deltas larger than 80 px, and the first move after re-entering the canvas, are ignored.

### Tuning notes (what was tried, for anyone rebuilding)
- **Rig (back 1.3, up 1.0, F 270):** his back filled the bottom third and the head covered the cue ball.
- **Rig (back 1.45, cy 48):** perspective made the torso huge and the cue-hand forearm a giant tube.
- **Final rig (back 2.4, up 1.45, F 430, cy 70):** long lens, natural proportions. The cue ball sits at about 45% of the screen height and the table is visible to the far rail.
- **Body placement:** the first pose had the torso centred on the cue line and the upper back covering the head. The body was then moved left of the cue line (r −0.1), the torso shortened, the head enlarged and raised, and the right elbow put above the cue so the forearm hangs down to the grip.
- **Shoulder caps:** they started as gold ("piping"), which read as yellow blobs, so they became white shirt.
- **Room size:** grew from 8×6 m to 9×7 m after the camera clipped into the +y wall when the cue ball was at the side rail and the shot aimed straight away from it.

### Verification
- 3 full auto-played games (scripted Havit shots and ball-in-hand placements vs Medium AI) with a render every 15 physics steps. They covered title, aim, place, think, aiAim, stroke, roll and over, with **0 errors**. Average `renderGame` was 11.5 ms.
- Mouse controls tested with synthetic events: 40 px of movement → 7.33° of aim; dragging 80 px down gives power 0.62 with no aim change; release → stroke.
- Visually checked:
  - Title orbit with lamp, neon and portrait.
  - Break view from behind the head rail.
  - Mid-table shot with guides.
  - Roll camera and the break spread.
  - Rival placeholder turn.
  - Overhead ball-in-hand with the kitchen line.
  - Hard-shot pop-up over the 3D view.
  - Cue ball frozen on the side rail (Havit leaning over the rail from outside the table).

**Release:** republished the same artifact ("Havit Professional Pool") as version `1796813133-020a` (label "v2.0.0 3D play-as-Havit"). The 2D v1.1.0 stays available locally as `havit-pool-2d.html`.

---

## v2.1.0 — 2026-12-09 — Unbounded aiming, key aiming, blue cloth, clearer balls

**Request:** "when turning the mouse to aim the mouse clips out the edge of the app screen, it makes a wonky experience. player should be able to aim with both mouse and keys. in addition, carpet on the pool table should be blue, in addition to being in the size of american pool (with the blue carpet), balls should be a tiny bit more recognizable on the game screen and on the top left top down view."

Interpretation: "carpet on the pool table" = the felt cloth (the floor carpet is unchanged, burgundy).

### 1. Mouse aiming that can't leave the screen (section 14)
- **Pointer lock.** The first left click on the game screen calls `canvas.requestPointerLock()` (`grabMouse`). While locked (`locked()`), the cursor is hidden and the game reads raw `movementX/movementY`:
  - Aim: `angle += movementX · 0.0032` rad (0.00035 with Shift). Unlimited turning, no screen edge.
  - Shooting: left button down starts a stroke (`Lock.dragDY = 0`); `power = clamp(ΣmovementY / 130, 0, 1)`; release shoots (unchanged `mouseup`). Right-click cancels.
  - A single `movementX` jump over 300 px is ignored.
  - Esc first releases the mouse; `Lock.exitAt` makes that same Esc not also open the pause menu (400 ms guard).
  - `updateGame` calls `freeMouse()` whenever `wantLock()` is false (paused, help, ball-in-hand place view, game over, title), so menus and placement use the normal cursor.
- **Fallback when the browser refuses the lock** (e.g. some embedded previews: the Browser pane here rejects it with `WrongDocumentError`; `Lock.ok` becomes false). Aiming stays relative, plus **edge turning** (`edgeTurn()`):
  - Cursor within 40 px of the left edge turns the cue left, or within 40 px of the right edge (below the spin panel) turns it right. Speed `0.15 + 0.85·(depth/40)` of 0.9 rad/s; with Shift ×0.06.
  - Pushing the cursor out past the left/right edge of the game screen (tracked through a document-level `mousemove` into `mouse.out`) keeps turning at full speed.
  - A small gold arrow is drawn at the edge while it is active.
- The bottom hint line reports the mode: "CLICK THE TABLE TO GRAB THE MOUSE …" (lock available), "MOUSE: AIM … ESC: FREE MOUSE" (locked), or the edge-turn text (lock refused). The help screen text was updated to match.

### 2. Aiming with keys (section 14, `keyAim(dt)` in `updateGame`)
- Keys: **Left/Right arrows or Z/X**.
- Tap: one 0.2° step (0.02° with Shift).
- Hold: after 0.15 s the cue keeps turning, accelerating from 8°/s up to 50°/s over about one second. With Shift: a steady 0.6°/s for fine adjustment.
- `keysHeld` (a Set) is updated on keydown/keyup and cleared on window blur. This replaces the old 0.4° per key-repeat step.
- All other keys unchanged (WASD spin, Q/E elevation, R reset, C call, B ball in hand, Space charge, H help).

### 3. Blue cloth, American size
- Cloth ramp `R_FELT` = #08243f #0f3e6a #175a96 #2072b4 #2e8cd0; cushion ramp `R_CUSH` = #05182c #0a2e52 #114672 #175a96 #2470b0. `HEX.feltD/M/L/H` and `cush/cushD` changed to match, so the mini-map cloth is blue too. The HAVIT felt logo, spots, lamp falloff and noise are unchanged.
- **Table size:** already regulation American 9-foot: playing surface 2.54 × 1.27 m (100 × 50 in), ball diameter 57.15 mm (2.25 in), cushions and pockets per v1.0.0. Nothing was changed.

### 4. More recognizable balls
- **3D balls (`drawBall3D`):**
  - A dark silhouette rim (`#06060c`) where the surface faces away from the camera (N·V < 0.17), so balls separate from the cloth.
  - Brighter shading: `SHADE_LV` [0.46, 0.66, 0.85, 1.0] → [0.55, 0.74, 0.9, 1.04].
  - Bigger number disc: radius threshold |lx| > 0.84 → 0.8 (black ring beyond 0.95).
- **Ball colours** (blue shifted so the 2 and 10 stay distinct against the blue cloth): cue #f6f2e6, 1/9 #ffcc1a, 2/10 #2a36d8, 3/11 #e02a2a, 4/12 #7a32c0, 5/13 #ff7a12, 6/14 #16a046, 7/15 #8a1a2a, 8 #141414 (unchanged).
- **Mini-map:** scale 48 → 62 px/m (the window is now 163 × 90 px). Each ball is a 2.4 px disc with a 3.1 px dark outline. Stripes are white with a colour band; the 8 has a white dot; solids have a highlight pixel. The aim ring is 2.6 px.

### Verification
- Held keys: right arrow for 1 s → 40.9°; Z tap → −0.20°; Shift+left for 1 s → −12.8° (fine). Hold, tap and Shift all behave as specified.
- Pushing the cursor past the right edge turned the cue at ~53°/s; leaving the window stopped it.
- The Browser pane rejects pointer lock, so locked mouse look itself is **not verified here**. It uses the standard `requestPointerLock` + `movementX/Y` mechanism; please try it in a normal browser tab.
- Scripted regression: 6 shots, 1000 rendered frames including the AI's turns, 0 errors. Visually checked the blue table in the aim, break and overhead views and the larger mini-map.

**Release:** republished as the next version of the same artifact.

---

## v2.1.1 — 2026-12-09 — Correction: no edge-turning

**Request:** "I was not clear about the keys and aiming. you can either move your mouse around to aim, or use right and left keys to move them too. having your mouse at the edge of the screen should not move the aim."

**Removed from v2.1.0:** the edge-turn zones, the "push past the screen edge keeps turning" tracking (`edgeTurn()`, `mouse.out`, the document-level mousemove/mouseleave listeners), the gold edge arrow, and the edge-turn hint and help text.

**Behaviour now**
- Aiming is by mouse movement (raw movement under pointer lock, ordinary relative movement if the browser refuses the lock) **or** by keys (Left/Right arrows, Z/X; tap, hold-to-accelerate, Shift = fine, as in v2.1.0). The two work together at any time.
- A cursor resting at any screen edge does nothing. The captured mouse (first click on the table, Esc to release) is kept because it is what stops the cursor from hitting the edge while turning.
- Hint line: "MOUSE OR LEFT/RIGHT ARROWS: AIM   HOLD LEFT BUTTON + PULL BACK: SHOOT   H: HELP" (the locked-mouse hint is unchanged).

**Verified:** cursor parked near the left edge for 0.8 s → 0.00° turn; 40 px of mouse movement → 7.36°; Right arrow held 0.8 s → 16.7°.

**Release:** republished as the next version of the same artifact.

---

## v2.2.0 — 2026-12-09 — Afek, the rival NPC (replaces the grey placeholder)

**Request:** a reference photo of Afek, "the new NPC rival for Havit. make a full model like you did for Havit." Havit's and Afek's comment lines will be supplied after the pixel art is approved (so **no Afek pop-up and no new lines yet**).

**Likeness (read from the photo):** dark brown-black short wavy hair with a heavy fringe swept to the right; thick, flat, dark brows; heavy-lidded brown eyes with soft bags; straight nose; wide drooping moustache; small soul patch; light stubble along the jaw and under the chin; fair olive skin; slightly out-set ears; no glasses and no earrings. Wardrobe (invented to match Havit's "fancy pool-player" look, and to contrast with his black/gold): black dress shirt open at the collar, charcoal waistcoat with silver piping and a fine herringbone, slim silver tie.

### Front-face sprite (section 7, new `AF` palette, `afekFace`, `afekSuit`, `makeAfek(size, ex, open, blink)`)
Built exactly like Havit's: 64×64 design grid, rasterised at any size, 1 px ink outline added around the shape, cached per `size|ex|open|blink`. Expressions: `neutral`, `happy` (a lopsided smirk), `sad`, `wow`. `HPP.makeAfek` is exposed for testing.

| Group | Values |
|---|---|
| Skin | skin 224,178,142 · shade 190,142,110 · dark 150,102,76 · highlight 242,200,166 |
| Hair | 34,24,22 · highlight 92,70,60 (wave test `hairWave`: `sin(0.95x+2.6·sin(0.8y))·sin(1.35y+0.38x) > 0.5`) |
| Stubble | 78,56,50 · moustache 34,24,22 / 66,50,44 · brow 26,17,15 |
| Eyes | white 238,232,226 · iris 98,58,36 · pupil 30,18,14 · lash/lid line 42,26,22 |
| Mouth | lip 184,108,102 · dark lip 120,64,62 · teeth 246,246,240 · inside 52,18,22 |
| Shirt (front) | 36,36,46 · shade 24,24,32 · collar highlight 78,78,96 |
| Waistcoat | 66,68,84 · stripe 50,52,66 · highlight 98,100,120 · dark 38,40,52 |
| Silver | tie 196,200,212 / 142,146,164 · piping 214,218,228 / 132,136,152 |

Geometry on the 64 grid (x centre 32; `sx` = distance-folded x):
- **Face** ellipse centre (32,30), rx 13.3, ry 15.6 (a little wider than Havit's 12.6 so the cheeks and jaw match the photo).
- **Eyes** at sx 26.2, y 32.3: socket rx 3.3 × ry 1.45+0.6; white rx 3.1; heavy upper lid at y < 31.3 (dark line above 30.8); iris r 1.5, pupil r 0.8 at (26.5, 32.5). Soft bags: ellipse (26.2, 34.7) 3.5 × 0.75 in skin shade. Blink = a single lash line. `wow` raises the lid to 30.4 and the eye to ry 2.0.
- **Brows:** t = (sx−20.6)/9.6 (outer→inner); centre line `28.3 + 0.8(1−t) − 0.5·sin(πt) − lift`; half thickness `0.95 + 0.3t`. `sad` slopes up at the inner end (`28.6 − 1.5t`).
- **Mouth** at y ≈ 42.3 (lower than Havit's because of the longer moustache); happy = smirk `yc = 42.5 − 0.06·mx² − 0.07·mx` (right side higher) with a teeth row when `open`.
- **Moustache:** centre line `39.7 + 0.052·ax²` for ax < 8.2, half thickness `0.95 + 0.65·max(0, 1−ax/8)`. Soul patch: ellipse (32, 45.9) 1.8 × 1.5.
- **Hair:** top mass = ellipse (32, 22.6), rx 15.8, ry 11.5 with a wobble `1 + 0.06·sin(9·ang+0.5) + 0.04·sin(21·ang)`, clipped to y < 31.2. On the face, the fringe hairline is `min(27, 21.2 + 0.4(x−24)) + 0.9·sin(1.3x)`, which slopes down to the right like in the photo. Sideburns at sx 18.9–20.8, y 27.5–33.6. Ears: ellipse at sx 17.9, y 31.9 (2.5 × 3.9).
- **Stubble:** along the jaw where the face-ellipse value is above 0.74 (Bayer-dithered, density rising to the edge) and a dithered chin-strap band under the jaw (ax < 10.5, y > 38).
- **Suit** (below y 46.8): V of skin from the open collar (half width `5.6 − 0.95(y−46.8)`), collar flaps, silver tie knot y 51.2–54 and a tie with diagonal stripes from y 54, waistcoat V (`6.2 − 0.34(y−50.5)`) with silver piping, black shirt sleeves outside `23 + 0.35(y−48)`, vest highlight near the V and the armholes.

### Back-view figure (3D)
`PAL.rival` is now Afek's palette: his skin/hair colours, shirt (sleeves, collar) 62,62,80 / 38,38,52 (lifted from black so the sleeves show shape on the blue cloth), waistcoat as above, silver trim/piping (`trim` 214,218,228, `trimD` 132,136,152), `beard:null`, `glasses:false`, `hoops:false`. New palette flags read by `drawHeadBack`:
- `wavy`: hair highlights from `sin(11u + 7v + 1.6·sin(10v+3u)) > 0.3` (wavy locks).
- `nape: 0.56`: the nape skin starts higher than on Havit (shorter hair).
- `stub`: dithered stubble on the nape.
- `tufts`: four small hair ellipses on the top of the head (centres (−0.62,−0.86), (−0.12,−0.98), (0.42,−0.92), (0.82,−0.66) of the head radii; sizes 0.3/0.32/0.3/0.26) to break the silhouette.
- The POSE, camera rigs and build are shared with Havit.

### Where Afek appears
- **HUD:** the opponent panel reads `AFEK · <DIFFICULTY>`; both panels now carry a 30×30 portrait (gold frame when it is that player's turn, happy/sad at game over). The RUN counter moved from x+180 to x+142 and the "on the 8" ball to x+172.
- **Banners / status:** "AFEK THINKING", "AFEK SHOOTING", "AFEK'S TURN", "AFEK WINS".
- **Game over:** both faces (40 px) in frames, the winner highlighted and happy, the loser sad; buttons moved to x 212 and 324 (104 wide).
- **Title:** under Havit's portrait, a 64 px Afek with "VS / AFEK / YOUR RIVAL" (he blinks every 4.3 s and smirks for 1.4 s of each 6 s).
- Placeholder comment text that said "THE RIVAL" now says "AFEK" (still placeholders until the real lines arrive). `names:['HAVIT','AFEK']`.
- The debug/test API gained `makeAfek`.

### Verification
- Contact sheet (4 expressions × 128/64 px, 40 and 30 px sizes, blink) rendered in the browser and compared with the photo; two passes: the first had too much curly hair volume (reduced to the cap above), too full a beard (stubble reduced) and a stray silver watch-chain line (removed).
- In-game: HUD with portraits, Afek's back view at the break, title screen, game-over card with Afek winning.
- Scripted regression: 4 shots with AI turns, 834 rendered frames, 0 errors.
- **Known limit:** the head is only about 35 px wide in the 3D view, so the back view mostly reads through silhouette, hair streaks, ears and the black/charcoal/silver outfit; the likeness lives in the front-face portraits.

**Release:** republished as the next version of the same artifact.

---

## v2.3.0 — 2026-12-09 — Sprite refinements from new reference photos (Havit and Afek)

**Request:** the overall look was approved ("general vibe is good"); the user supplied more reference photos of both to refine against. Three photos arrived: one of Havit (round wire glasses, full black beard, voluminous curly hair, small silver earring, silver chain, cream tee) and two of Afek (textured forward fringe over short faded sides, thick flat brows, drooping moustache, soul patch, chin-strap stubble, silver chain, black tank top). Which person is which was inferred from the earlier Havit description (beard, glasses, curls) vs. Afek's earlier photo.

### Havit (section 7)
- **Glasses:** frames changed from bright silver to thin dark metal: `HV.frame` 206,210,220 → 92,94,108 and `HV.frameD` 126,130,144 → 46,48,60; lens tint 232,226,238; line thickness `gl = max(0.34, 0.42·lw)` (was `max(0.38, 0.55·lw)`) so the rims are wire-thin like the photo.
- **Beard:** fuller and rounder, running lower: ellipse (32, 33.6) rx 14.6 ry 17.2 (was (32, 33) 14 × 17.6), cheek-line cut `33.0 + (11−ax)·0.4` (was 33.2/0.42).
- **Face/ears:** face ellipse rx 12.6 → 13.0; ears at sx 18.4 (was 18.8).
- **Hair:** more volume: ellipse (32, 20.6) rx 17.4 ry 13.6 (was (32, 21) 16.6 × 12.8).
- **Silver chain necklace** (new, `chainAt(ax, y, top, sag, half, hl)`): a U-curve from y 50.4 at ax 7.2 sagging 9.6 grid units at the centre, drawn from y > 50.2 over the beard/shirt; alternating `HV.silver` / 150,154,168 pixels.

### Afek (section 7)
- **Hair:** textured forward fringe with a ragged edge: `hairline = min(26.4, 23.2 + 0.2(x−24)) + 1.1·sin(2.1x) + 0.8·sin(4.7x+1)`; hair mass = ellipse (32, 21.8) 14.6 × 10.6 plus a crown ellipse (32, 15.6) 12.6 × 6.4 for top volume (both wobbled by `1 + 0.05·sin(9·ang+0.5) + 0.05·sin(23·ang)`). Hair colours 32,22,20 / highlight 96,68,50 (warmer brown highlight as in the daylight photo).
- **Faded sides:** instead of full hair at the temples, a sparse short-hair mask above the sideburn: `sx < 21.8, y 24.5–29.5` where `hairWave(2.2x, 2.2y)` or `bayer < 0.2`; sideburn narrowed to sx 18.9–20.6, y 27.5–32.6.
- **Silver chain** in the open collar and over the shirt: `chainAt(ax, y, 46.8, 10.4, 6.9, hl)`, alternating `AF.silver` / `AF.silverD`.
- The back-view palette picks up the new hair colours (`PAL.rival` uses `AF.hair`/`AF.hairH`).

### Verification
- Contact sheet (192, 64 and 30 px; neutral and happy) compared against the three photos: Havit's round glasses, dense beard, curls and chain read clearly; Afek's fringe, brows, moustache + soul patch and stubble read clearly. At 30 px (the HUD size) the two are easy to tell apart.
- Scripted regression: 4 shots with AI turns, 834 rendered frames, 0 errors.

**Release:** republished as the next version of the same artifact.

---

## v2.4.0 — 2026-12-09 — Afek: wavier hair, shorter moustache, French beard (no stubble)

**Request:** "havit looks on point. for afek, make hair a tiny bit less curly and a bit wavy with some volume to it, make mustache shorter and remove the pixels which are supposed to represent stubble, replace it with a chin mustache for a total french mustache look." Havit is unchanged.

### Afek (section 7)
- **Hair, wavy not curly:**
  - Highlight pattern `hairWave` changed from the tight curl test `sin(0.95x + 2.6·sin(0.8y))·sin(1.35y + 0.38x) > 0.5` to broad waves `sin(0.5x + 0.42y + 1.5·sin(0.5y)) > 0.5`; it is used unscaled (was ×1.2).
  - Smoother outline: wobble `1 + 0.035·sin(6·ang+0.5) + 0.015·sin(13·ang)` (was `0.05·sin(9·ang+0.5) + 0.05·sin(23·ang)`).
  - More volume: main mass ellipse (32, 21.6) 15.4 × 11.2 (was 14.6 × 10.6) and crown ellipse (32, 15.0) 13.4 × 7.0 (was (32, 15.6) 12.6 × 6.4).
  - Fringe edge less ragged: `0.9·sin(2.1x) + 0.5·sin(4.7x+1)` (was 1.1 / 0.8).
  - Highlight colour calmed from 96,68,50 to 80,58,46 (hair base stays 32,22,20).
- **Moustache shorter:** it now ends at `ax < 6.2` (was 8.2), thickness `0.95 + 0.6·max(0, 1 − ax/6.2)`; the centre line is still `39.7 + 0.052·ax²`, so the ends droop only to y ≈ 41.7.
- **Stubble removed:** both the dithered jaw stubble on the face rim and the dithered chin-strap band under the jaw are gone; the cheeks, jaw and neck are clean skin. (`AF.stub` is now unused in the front sprite.)
- **French beard:** the small soul patch was replaced by a chin beard separate from the moustache (the lip is skin between them): a tapering patch from y 44.7 to 48.2 with half-width `3.9 − 0.45·(y − 44.7)`, textured with `hairWave` in the moustache colours (34,24,22 / 66,50,44). It runs just past the face-ellipse bottom (45.6) so it wraps the chin.

### Back view
- Hair waves loosened to `sin(6u + 5v + 1.2·sin(6v + 2u)) > 0.35` (was `sin(11u + 7v + 1.6·sin(10v + 3u)) > 0.3`); the nape no longer has stubble (`stub` removed from `PAL.rival`).

### Verification
- Sprite sheets rendered headlessly (same game code run in Node with stubbed canvas/DOM, output written as PNG) and compared with the previous version: wavy volume, shorter moustache, clean skin, chin beard.
- In-game: Afek's turn from behind with the HUD portraits; scripted regression 6 shots with AI turns, 757 rendered frames, 0 errors.

**Release:** republished as the next version of the same artifact.

---

## v2.5.0 — Hebrew comments in a speech bubble, Lincoln Billiard logos, Havit emblem on the cloth

### A. Hebrew pixel font (section 2)
- 27 Hebrew glyphs (א–ת incl. final forms ך ם ן ף ץ) added to `FONT` as 5x7 bitmaps from a table `HEBG` = `{letter:[firstRow,[row strings '#'/'.']]}`. Regular letters occupy rows 1–5, `ל` starts on row 0, final forms descend to row 6. The table is converted to the 7-row bit format (16 = leftmost pixel).
- `rtl(s)`: if the string has a Hebrew character (`/[֐-׿]/`) the string is reversed; `text()` calls it, so Hebrew is drawn right-to-left with the normal 6·scale advance. Only pure-Hebrew lines are supported (no mixed text).

### B. Comments (section 8) — replaces the Havit-Cam pop-up card
- `LINES` now holds only Havit's Hebrew lines. `me.hard`/`rival.hard`: `יואוווווו`. `me.pot`: `וייאטנמי אמיתי`, `שלח לדונג את המכה`, `כן כן`. `rival.pot`: `סחתיין בלאד` (Havit's face goes happy), `איזה בולשיט אחי` (face goes sad). Entries may be `[text, mood]`. A line is never repeated twice in a row.
- `Cam` is now a speech bubble: `show(text,mood,hard)`, 0.28 s pop-in (easeOutBack), 2.6 s hold (3.0 s for an impressive shot), 0.25 s pop-out. `renderCam()` draws it under Havit's top-bar portrait (tail pointing up at x=217, top y=50, 24 px high, text scale 2, right edge x=238), ivory with ink edge; impressive shots use a gold bubble, red text and twinkling sparkles.
- `Commentary.offer`: impressive shots (`force`) always speak; normal pots speak with probability 0.65. Unknown keys (misses, fouls, safeties, welcome) say nothing.
- `resolveShot`: the "impressive" rule (bank, kick/combo, 2+ pots, cut > 50°, long > 1.4 m, or travel > 2.1 m) now applies to BOTH players. All legal pots (cut/long/bank/combo/multi/run/break pots) map to key `pot`. Havit's own pots use `me` lines, Afek's use `rival` lines, all spoken by Havit.
- HUD: while a bubble is showing, Havit's portrait changes expression (`wow` for impressive, happy/sad from the line) and the mouth flaps (`open` toggles at 9 Hz).
- Mini-map moved down: `MM.y` 52 → 76, so the bubble does not cover it.
- Afek's own lines: still to come.

### C. Lincoln Billiard Club logo (לינקולן ביליארד)
- Research: the real club (lincoln.co.il) logo = heavy black Hebrew wordmark `לינקולן`, a grey cue stick tapering under it, `ביליארד` in dark red, and a square maroon emblem with a black 8-ball, a gold crescent swoosh, a black crescent and a pale ring.
- `buildLinc()` draws a 124x32 indexed bitmap (cream background with dark border): wordmark at scale 2 bold, advance 12 px, right edge x=92, y=3; cue stick from x=2 to 92 growing 1→3 px thick at y≈21; `ביליארד` scale 1 bold, advance 7, y=22, red; emblem square x95–120, y3–28 maroon, ball radius 9 centered (107.5,16.5) with white number disc and a `8`, gold crescent, black crescent, pale lower-left ring. Palette `LINC_COL`; sampled by `lincAt(u,v)`.
- Wall sign: `wallDeco` returns the logo inside a 1.52 x 0.39 m rectangle centered on `LINC_SIGN[kind]` (x1 a=-1.9 h=1.62, x0 a=1.5 h=1.5, y0 a=1.9 h=1.6, y1 a=-1.9 h=1.6), brightness scaled with wall light.
- Table side: `mkApron(horiz,f,uOf,pw)` gained a plaque: logo 0.5 m wide (0.46 on short sides) centered on each apron, between z=−0.065 and below, shaded by the apron's light factor.

### D. Havit emblem on the cloth
- Replaces the old HAVIT felt text in `shFelt`. `buildEmb()` makes a 160x160 Float32 brightness-offset grid (4 mm cells, radius 0.30 m) centered on the table: a face disc (r<0.215) generated from `makeHavit(64,'happy')` luminance, a light ring (0.215–0.235), dark ring, light ring, then a 32-tick border, and a ribbon below the face with `HAVIT` (mask `LOGO`).
- The shader applies `l = l*0.55 + 0.22 + d`, so the emblem is tone-on-tone blue (woven look), not a bright decal. Balls, aim line and ghost ball stay clearly readable on top, so no white outlines were needed.

### E. Misc
- Title screen version label → `V2.5 3D`. `window.HPP` also exposes `lincAt, LINC_W, LINC_H, buildEmb, EMB_N`.

### Verification
- Bubble rendered under the portrait (Hebrew legible); emblem visible in overhead-place view and behind-the-back view; Lincoln plaque visible on the table side in the title scene; all 6 lines and the impressive line fire for both `me` and `rival`; no console errors.
- Not verified: wall signs seen in a live shot (camera rarely faces them); pointer-lock aiming (browser pane limitation).

---

## v2.5.1 — Cloth emblem revamp: Havit's pixel face + "HAVIT PROFESSIONAL POOL"

- `buildEmb()` rewritten; grid 176x176 cells of 4 mm (`EMB_N=176`), radius `EMB_R=0.34` m. Layout from the centre out:
  - r<0.215: Havit's pixel-art face (`makeHavit(64,'happy')`, sampled 1:1 on a 0.43 m square, shifted 5 mm up). Luminance → brightness offset `clamp((lum-0.30)*0.95,-0.3,0.34)` on a dark disc (-0.16); transparent sprite pixels stay disc-dark.
  - 0.215–0.225: light ring. 0.225–0.305: text band (offset +0.14) with the string `HAVIT PROFESSIONAL POOL ` (24 slots incl. trailing space) running clockwise from the top, 5x7 font pixels of 7.8 mm, baseline radius 0.265, glyphs dark (-0.34). 0.305–0.318: outer light ring. 0.318–0.34: 40 alternating tick segments.
- Shader: `l = l*0.55 + 0.22 + d*1.7` (contrast raised from `d*1.0` so the emblem reads at the 320x200 render size, still tone-on-tone blue; balls and aim line stay readable).
- Title screen label `V2.5.1 3D`.
- Verified: emblem grid dumped to a canvas (face and ring text legible, clockwise reading); in-game behind-the-back view shows the emblem foreshortened without hiding balls or the aim line.

---

## v2.5.2 — Rectangular cloth logo, single cue arm

### Cloth logo is now a rounded rectangle
- `buildEmb()` rewritten again (no ring, no border lines; the overall silhouette is the shape). Grid `EMB_W=232` x `EMB_H=104` cells of 4 mm = 0.93 m across the table (screen u) x 0.42 m along it (screen v). Silhouette = rounded rectangle, corner radius 0.07 m, base tone offset +0.04.
- Left part: Havit's pixel face (`makeHavit(64,'happy')`) in a 0.37 m square centred at u=-0.255, same luminance→offset mapping as v2.5.1 (dark backdrop -0.16, range -0.3..0.34).
- Right part, centred at u=+0.215, drawn as 5x7 font text in offset -0.34 (`EMB_LINES`): `HAVIT` (font pixel 13.5 mm, centre v=+0.123), `PROFESSIONAL` (6.2 mm, v=0), `POOL` (16.8 mm, v=-0.123).
- Shader bounds changed to the rectangle; indexing `EMB[row*EMB_W+col]`, `row=floor(EMB_H/2-ev/cell)`, `col=floor(eu/cell+EMB_W/2)`; blend unchanged `l*0.55+0.22+d*1.7`. `window.HPP` exports `EMB_W, EMB_H` instead of `EMB_N`.

### Cue arm fix (`drawPlayer3D`)
- Problem: the right arm's elbow was a fixed pose point (`POSE.elbowR` = 0.96 m behind, 0.44 up), so the upper arm swung out sideways/back while the forearm also ran to the cue hand, reading as two arms.
- Fix: the elbow is now computed from the cue hand: `RE = hand + 0.045 right − 0.03 back, +0.15 up`. The arm is one clean chain: shoulder → elbow above the grip → forearm down to the hand on the cue butt, and it follows the hand during pull-back and stroke. `POSE.elbowR` is no longer used.
- Title label `V2.5.2 3D`.
- Verified in-game in the aim view (single arm to the cue; logo rectangular, face and text visible). Pull-back and follow-through frames were not inspected visually.

---

## v2.5.3 — Cloth logo turned 90 deg, face built into the word

- Orientation: the logo is rotated 90 deg counter-clockwise. Local frame `a` (reading direction) = +x down the table (reads bottom-to-top from Havit's view), local `b` (glyph-up) = −y (screen-left). Shader lookup: `col=floor(ev/cell+EMB_W/2)`, `row=floor(EMB_H/2+eu/cell)`; bounds `|ev|<EMB_W·cell/2`, `|eu|<EMB_H·cell/2`.
- `buildEmb()` redesigned; grid `EMB_W=250` x `EMB_H=136` cells of 4 mm (1.00 x 0.544 m), rounded rectangle (r=0.085 m), base tone +0.05 with a faint diagonal sheen `0.05·sin((a+b)·60)`.
- Layout: the word is split around the face: `HA` | face | `VIT`. Letters are stretched pixels (0.02 m along, 0.034 m up → 0.24 m tall), offset −0.36, with a drop shadow (offset −0.008 a, +0.012 b, tone −0.12). The face block (0.34 x 0.36 m, centre a=−0.06, b=+0.105) sits in the middle slot, same luminance mapping as before, with a bright frame (+0.42, 16 mm) around it. Below: a dark banner (b −0.205…−0.095, tone −0.30) with `PROFESSIONAL POOL` in light letters (+0.44, font pixel 8.5 mm), and a light underline (+0.30) under the banner.
- Same blend `l*0.55+0.22+d*1.7`; title label `V2.5.3 3D`.
- Verified: flat dump of the grid (reads HA-face-VIT over the banner) and in-game aim view (rotated, readable, balls/aim line unobstructed).

---

## v2.6.0 — Afek speaks (his own bubble)

- New second bubble under Afek's portrait: `mkBubble()` factory → `Cam` (Havit, tail x=217, right edge x=238) and `ACam` (Afek, tail x=617, right edge x=634). `renderCam()` = `drawBubble(Cam,217,238); drawBubble(ACam,617,634)`. Both are updated every frame in `updateGame` and cleared on new game / main menu. Afek's face follows his bubble (happy/sad/neutral from the line's mood; the `wow` face and gold bubble stay Havit-only/impressive-only). `HPP` exports `ACam`.
- `LINES.afek` (entry = `[text, mood]`):
  - `own` (Afek pots, any legal pot; always on an impressive one): `יואווווווו`, `מטורף אחי`.
  - `pot` (Havit pots, ~65 %): `נוחבה`, `חיזבאלון`, `טוב אחי`.
  - `hard` (Havit's impressive shot, always): `טוב בלאד מה שתגיד`.
  - `miss` (Havit misses "an easy shot"): `צריך כחול אחי?`, `צריך כפפה אחי?`, `תחזור לאחמש בלאד`.
- Easy-miss rule (deliberately crude, as requested): any Havit shot that pots nothing and is not a declared safety counts as an easy miss, and Afek comments on 70 % of them. "Hard" reuses the existing impressive-shot rule (bank, kick/combo, 2+ pots, cut > 50°, long > 1.4 m, travel > 2.1 m).
- `Commentary.offer(..., {who:'afek'})` routes to `ACam`. Havit's own bubble lines are unchanged and still fire alongside.
- Title label `V2.6 3D`. Verified all four line groups render in Hebrew under Afek's portrait; the live trigger paths (resolveShot) were not exercised with a real played shot.

---

## v2.7.0 — Readable Hebrew font, two-step shot (lock aim, then power)

### A. New Hebrew font (`HFONT`)
- The 5x7 Hebrew glyphs were too ambiguous (ה/ח/ת/ק, ד/ר, ב/כ/ס/ם, ג/נ, ע/צ). Replaced for all game text by a second font: cells 6 wide x 10 tall (body = rows 2–7, ascender rows 0–1 for `ל`, descender rows 8–9 for ך ן ף ץ ק), advance 7 px (`chAdv()`; Latin stays 6). Source table `HEBTBL` = `{letter:{a:[asc rows],b:[6 body rows],d:[descender rows]}}` of 6-char `#`/`.` strings, packed to `HFONT[letter]` = 10 ints (bit 32 = leftmost).
- Distinguishing choices: `ד` has a top overhang past a left-offset stem, `ר` a rounded corner with a right stem; `ה` has a gap under the bar and a detached left leg, `ח` is closed, `ת` has a foot on the left leg, `ק` a long left leg with descender; `ב` has a flat extended base, `כ` is a rounded "C"; `ם` closed square, `ס` an oval with rounded corners; `ו` has a head hook, final `ן` the same plus a descender; `ג` has a kicking foot, `נ` a base extending left.
- `text()` draws `HFONT` glyphs (body aligned to Latin top, i.e. y−2·scale); `textW()` sums per-glyph advances; the speech bubble text is centred on the 12-px body height for Hebrew. The Lincoln logo's red `ביליארד` now uses `HFONT` (scale 1, y=21); its big black wordmark still uses the old bold 5x7 shapes (`HEBG`). `HPP` exports `HFONT`.
- Not verified beyond visual inspection of an alphabet sheet and two in-game bubbles; some letters at the 2x bubble scale remain small. If specific letters are still unclear, the plan is to offer 2–3 shape options per letter.

### B. Two-step shot
- New `G.aimLocked`. Left click (or Space) with the cue in aim phase **locks the aim path**; the aim then cannot change (mouse, keys, mini-map clicks are ignored; spin/elevation still work). With the aim locked, **hold the left button and drag down** to set power (same 130-unit drag = 100 % as before) and **release to shoot**; releasing below 2 % power cancels the pull and keeps the lock. **Right click** cancels a pull in progress, otherwise unlocks the aim. Space: first press locks, then hold Space to charge the power bar and release to shoot.
- `aimLocked` is cleared in `startTurn()` and `enterPlace()`. The first click still grabs the pointer (pointer lock) as before.
- UI: status sub-line shows `AIM LOCKED - HOLD + DRAG DOWN FOR POWER, RELEASE TO SHOOT`; the bottom hint line and the help screen describe the new flow (help lists the 4 shoot lines).
- Verified with synthetic mouse events: aim follows the mouse → click locks → mouse move leaves the angle unchanged → press + drag gives power 0.46 → release starts the stroke.
- Title label `V2.7 3D`.

---

## v2.8.0 — High-detail Hebrew

- The hand-drawn 6x6 Hebrew shapes (v2.7.0, `HFONT`/`HEBTBL`) were still unreadable (user feedback after the option sheets). Hebrew text is now rasterised at runtime: `hebGlyph(ch,sc)` draws the letter on a hidden canvas with `bold <9·sc>px "Arial Hebrew","Arial","Segoe UI","Noto Sans Hebrew","Helvetica Neue",sans-serif` (baseline at 1.2·size, left aligned), thresholds alpha>120 to hard 1-bit pixels, and caches the point list and advance (`measureText` + max(1,round(0.6·sc))) per `char|scale`.
- `text()` draws those pixels 1x1 with baseline at y+7·sc (so the Hebrew line sits on the Latin baseline, descenders drop below); `textW()`/`chAdv(ch,sc)` use the measured advances. If no font draws (empty glyph) it falls back to the hand-drawn `HFONT` cells. Bubble text scale is unchanged (2).
- The v2.7.0 letter-option picks (ג 2, ה 3, ע 2 applied to `HEBTBL`) now only matter for the fallback and the small red `ביליארד` on the Lincoln logo.
- Look: 1-bit, un-antialiased system-font glyphs, finer than the chunky 2x2-pixel Latin text by design (readability first). Appearance depends on the viewer's installed Hebrew font.
- Verified in-game on all the longest lines (Havit and Afek bubbles, impressive-shot gold bubble). Title label `V2.8 3D`.

---

## v2.8.1 — Game fills the browser tab

- `fit()` snapped the canvas to a whole-number scale (`Math.floor`), so e.g. a 1440x900 window showed the 640x400 game at 1x (~44 % of the width) and a 1920x1080 window at 2x (67 %). Now the scale is `min(innerWidth/640, innerHeight/400)` with no snapping, so the game fills the tab (letterboxed to 8:5); `image-rendering:pixelated` keeps edges hard (pixel sizes can differ by one device pixel at non-integer scales). Mouse mapping already used the canvas rect, so aiming is unaffected. Title label `V2.8.1 3D`.

---

## v2.9.0 — Higher-resolution 3D (table and balls)

- The 3D buffer (`R3` colour, `ZB` 1/depth) is no longer fixed at 320x200. `Q` = 1.5 ("HIGH") gives 480x300; `Q` = 1 ("STANDARD") is the old 320x200 look. `Q, RW, RH, R3, ZB, UPX, UPY` are now `let`, rebuilt by `applyQuality()` (also resets `CAM.cx/cy`). `setCam(..., F, cy)` still takes F and cy in the old 320x200 units and multiplies both by `Q` (`CAM.F=F·Q`, `CAM.cy=cy·Q`), so every rig and the title orbit camera are unchanged.
- `upscale()` now does nearest-neighbour from RW x RH to the 640x400 framebuffer using lookup tables `UPX/UPY` (a straight copy when RW=640). Mouse → scene mapping uses `mouse.x*RW/VW`, `mouse.y*RH/VH` (ball-in-hand placement, cue-ball click).
- Effect: ball impostors (per-pixel ray-sphere, shading, specular, rim) and the cloth/wood shaders get 2.25x the pixels, so balls, numbers, cushions and the cloth logo are crisper. Cost: about 2.5–3x the 3D render time (measured in the browser pane: 22 ms → 61 ms per frame at Q 1.5; Q 2 / native 640x400 was 92 ms and was rejected).
- Setting: title menu `GRAPHICS: HIGH / STANDARD` (saved in `Settings.gfx`, localStorage `havitSettings`). Automatic fallback: in game, after 150 frames, if the smoothed frame time (`perf`) exceeds 48 ms the game switches to STANDARD and saves it.
- Fixed-pixel details (1 px outlines on sprites, dither cells) are not rescaled, so they look slightly finer/thinner in HIGH. `HPP` exports `applyQuality`, `Settings`; `HPP.R3` is now a stale reference (use `CAM`/render output instead). Title label `V2.9 3D`.
- Verified: no errors toggling HIGH↔STANDARD at runtime; aim view renders; balls/table visibly sharper. Not verified: frame rate on the user's machine; non-integer scaling shows slightly uneven pixel sizes by design.

---

## v3.0.0 — 9-ball (vs Afek and solo practice), mini-map moved bottom-right

### Mini-map
- `MM={x:456,y:288,s:62}` (was x=40,y=76): the top-down view sits in the bottom-right corner (172x94 px box, just above the hint line). The "MOVE CUE BALL (B)" button now sits above it (`MM.y-24`) and its hit area in `inHud` moved accordingly. Help text says "BOTTOM RIGHT".

### Game modes
- `G.mode` = `'8'` | `'9'`, `G.solo` boolean. `newGame(breaker, mode=G.mode, solo=G.solo)` sets them (solo forces Havit to break, `G.names=['HAVIT','']`). Title menu: `8-BALL VS AFEK`, `9-BALL VS AFEK`, `9-BALL PRACTICE`, then difficulty / graphics / sound / how to play (item pitch 22 px, y from 128; the hint line moved to y=300). PLAY AGAIN keeps the mode.
- 9-ball rack (`rack9`): diamond rows 1-2-3-2-1 from the foot spot (x=0.75L), 1 at the apex, 9 in the middle, 2-8 shuffled, ±0.5 mm jitter and overlap relaxation like the 8-ball rack; balls 10-15 stay off the table. `rackBalls(w,mode)` dispatches.
- Rules (`evaluateShot9`, used by `evaluateShot` whenever `G.mode==='9'`; `lowestOn(w)` = lowest numbered ball on the table, stored as `shotInfo.lowest` at the strike): must hit the lowest ball first; legal if a ball is pocketed or a rail is touched after contact (break: pot a ball or 4 balls to a rail, else "ILLEGAL BREAK" foul); scratch = foul; any legal pot keeps the turn; the 9 pocketed legally (break, combo, any time) wins; the 9 on a foul is re-spotted at the foot spot (`respotEight(n)` generalised); fouls give the opponent ball in hand anywhere. No groups, no called pocket (`needsCall` is false because groups stay null).
- AI: `shooterTargets` returns only the lowest ball in 9-ball, so the existing planner, safety search, auto-aim and aim-guide legality colouring work unchanged. (The AI only plans direct shots at the lowest ball, not combos on the 9.)
- Solo practice: the turn never passes. A miss shows a `MISS` banner, a foul gives Havit ball in hand anywhere, potting the 9 legally ends the session with `RACK CLEARED!` and the shot count; the right HUD panel shows `PRACTICE - 9-BALL` with SHOTS / POTTED / BEST RUN and a 9-ball icon instead of Afek; Afek's bubble and Havit's comments on Afek are disabled; the game-over card hides Afek's portrait.
- HUD in 9-ball: the active player's panel shows `NEXT BALL: n` and icons for balls 1-9 still on the table; the other shows `9-BALL`. Help screen has two 9-ball rule lines. Title label `V3.0 3D`.
- Verified in the browser pane with synthetic mouse input: 9-ball vs Afek (Afek breaks) and solo ran 12–14 shots each with no errors, fouls/turn handling correct (solo stays on Havit's turn), HUD and mini-map placement checked on screenshots. Not verified: a full solo rack to the end by a human, the "dead break" rule in a live game, commentary lines in 9-ball.

---

## v3.0.1 — 9-ball rack, 9-ball win rule, Afek's rare 9-combos

- Rack: the 2 now sits at the back apex of the diamond (rows: `[1]`, two random of 3-8, `[random, 9, random]`, two random, `[2]`); the 3-8 are shuffled.
- Win rule (`evaluateShot9`): the 9 only wins when it is pocketed with no foul **and the cue ball hit it directly** (`rec.firstHit===9`, which can only be legal when the 9 is the last ball on the table). Any other pot of the 9 (combo, on the break, on a foul) sets `respot=9` and the 9 goes back to the foot spot (`respotEight(9)`; banner `9-BALL RE-SPOTTED` / `NOT POTTED DIRECTLY BY THE CUE BALL` when the shot was otherwise legal). A legal shot that potted the 9 indirectly keeps the turn.
- Afek: in 9-ball, when the 9 is on the table and is not the lowest ball, each turn he has a small chance (`0.05 + 0.05·difficulty` — 5 % easy … 20 % pro) to try a combo: for each pocket he computes where the lowest ball must be to send the 9 into it, where the cue ball must hit the lowest ball, rejects thin cuts (cos < 0.5), and simulates 3 speeds (1.6/2.4/3.2 m/s), taking the first legal shot that pockets the 9. If none works he plays his normal shot. Because of the win rule above, a successful combo only gets the 9 re-spotted. `aiPlan` exported on `HPP`.
- Verified: rack (1 front, 2 back, 9 balls); win/foul/respot cases for `evaluateShot9` (direct last-ball 9 wins, combo/break/foul 9 respots, wrong-first-ball foul); the combo planner returned a 9-pocketing shot in 3 of 6 scattered layouts, no errors. Title label `V3.0.1 3D`.

---

## v3.1.0 — Title menu: one entry per game, 9-ball submenu

- Main menu is now: `8-BALL` (starts 8-ball vs Afek), `9-BALL` (opens a submenu), `DIFFICULTY`, `GRAPHICS`, `SOUND`, `HOW TO PLAY`.
- `9-BALL` sets `Scene.sub='9'` and shows `VS AFEK` / `SOLO PRACTICE` / `BACK` (Esc or BACK returns with the 9-BALL entry selected). `titleMenu()` returns the list for the current level; the Left/Right difficulty adjustment is now keyed on an `adj:true` flag on the item instead of a hard-coded index.
- Verified with key events: 9-BALL → submenu, Esc back, solo → `mode=9 solo=true`, vs → `mode=9 solo=false`, 8-BALL → `mode=8`. Title label `V3.1 3D`.

---

## v3.2.0 — 9-ball: a legal 9 always wins

- `evaluateShot9`: the 9 potted without a foul now wins whether it is hit directly, by a combo, or on the break (reverses the v3.0.1 "direct hit only" rule). A 9 potted on a foul is still re-spotted on the foot spot. Afek's occasional 9-combo attempts (v3.0.1) therefore win him the game when they work. Title label `V3.2 3D`.
- Verified: combo (lowest 5, first hit 5, 9 potted) → win; direct 9 → win; 9 on a wrong-first-ball foul → foul + respot; 9 on the break → win.

---

## v3.2.1 — WASD (and all letter keys) work on non-Latin keyboard layouts

- Bug: spin keys did nothing for players on a Hebrew layout, because `keydown` used `e.key`, which is then a Hebrew character.
- Fix (section 14 keydown/keyup): `const k = /^Key[A-Z]$/.test(e.code) ? e.code[3].toLowerCase() : e.key;` so letter shortcuts (W/A/S/D spin, Z/X aim, Q/E elevation, R, B, C, M, H) use the physical key. Arrows, Space, Esc, Enter still use `e.key`. keyup clears `keysHeld` by the same mapping.
- Verified with synthetic events (`key:'ש', code:'KeyA'` → spin a −0.05; `key:'ס', code:'KeyW'` → spin b +0.05).
