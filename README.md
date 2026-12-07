# Impossible Lynch's Blue Rose

A zero-dependency, single-file 3D WebGL procedural visualization of a bouquet of blue roses blooming in dark space.

## Running It

Open [`LynchRose.html`](LynchRose.html) directly in any modern browser with WebGL support (Chrome, Safari, or Firefox)—no build step, package manager, or local server required. You can also host it as-is on any static host (such as GitHub Pages).

## Controls

| Input | Action |
| --- | --- |
| **Drag** | Orbit / rotate the bouquet |
| **Scroll** | Zoom in and out |
| **Move pointer** | Subtle camera parallax |
| **`Space`** | Pause / resume animation |
| **`R`** or **Double-click** | Reset camera & zoom and replay the bloom animation |

## How It Works

Everything—geometry generation, GLSL shaders, WebGL setup, and interaction—lives inside [`LynchRose.html`](LynchRose.html).

### 1. Deterministic Procedural Scene (`buildScene`)

Using a seeded linear congruential generator (`rand()`, seed `20261110`), the script populates four flat vertex buffers (`11` floats per vertex: position, color, auxiliary vector, seed, and layer/size flag):

- **Roses & Buds (`PTS`)**: 6 open roses (26 petals each across `sapphire`, `azure`, and `cobalt` palettes) and 2 buds (11 petals each). Petals are placed using golden-angle phyllotaxis (`GOLDEN`) and shaped parametrically by `rosePetalSurface` with cup curvature, outer curl, and edge ruffling, finished with a 5-sepal calyx (`addCalyx`).
- **Stems, Leaves, Ribbon & Baby's Breath (`PTS`)**: Quadratic Bézier stems with thorns converging at a tied waist (`addStem`), a silk ribbon wrap with trailing tails (`addRibbon`), 10 serrated veined leaves (`addRoseLeaf`), and 12 white gypsophila clusters (`addGypsophilaCluster`).
- **Filaments (`HAIR`)**: Fine luminous hairs along petal rims, sepals, leaf edges, and ribbon tails.
- **Gossamer Connections (`CONN`)**: Up to 6,000 subtle cross-strands linking nearby surface samples across horizontal bands.
- **Ambient Particles (`PARTICLES`)**: 600 drifting elements split between golden firefly/pollen glow, ice-blue stardust, and falling blue micro-petals.

### 2. Vertex & Fragment Shaders (`VS` / `FS`)

- **Bloom Morphing**: Every rose petal point stores `aVec = W_closed - W` (the offset back to its closed-bud position) and its normalized petal layer (`0..1`). Over the first 4.4 seconds (`bloomT`), `uBloom` smoothly unfurls the bouquet from inner to outer petals.
- **Organic Sway**: A 3D trigonometric `flow()` field applies gentle wind sway and breathing micro-motion weighted by height (`smoothstep(-2.1, 0.25, p.y)`), keeping the lower stems anchored while upper blooms and filaments drift.

### 3. Four-Pass Rendering Pipeline (`frameLoop`)

Each animation frame renders four passes controlled by `uMode`:

1. **`uMode = 0` — Surface Points (`PTS`)**: Opaque circular points (`gl.POINTS`) with depth testing/writing enabled and soft radial core brightening.
2. **`uMode = 1` — Gossamer Strands (`CONN`)**: Alpha-blended `gl.LINES` fading in as the bouquet opens (`depthMask(false)`).
3. **`uMode = 2` — Filaments (`HAIR`)**: Alpha-blended `gl.LINES` with a small depth bias (`uBias = 0.004`) and animated tip sway.
4. **`uMode = 3` — Floating Particles (`PARTICLES`)**: Additive-blended (`SRC_ALPHA, ONE`) `gl.POINTS` with exponential glow falloff and twinkling alpha.

## Customizing

All tunable parameters are near the top and middle of the `<script>` in [`LynchRose.html`](LynchRose.html):

- **Colors & Palettes**: `C` and `PALETTES`
- **Bouquet Composition**: `roses`, `buds`, `leaves`, and `gypSpots` inside `buildScene()`
- **Particle Count**: `addFloatingParticles(600)` inside `buildScene()`
- **Bloom Duration**: `dt / 4.4` in `frameLoop()`
