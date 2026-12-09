# Modes and Sprite Sheets

ConnectedTextures supports 14 modes. Every mode compiles into full single-quad atlas tiles on the CPU when the game loads, so connected faces work normally with mipmaps, shadows, and shaders, with no mipmap seam lines between tiles.

## Which mode should I pick?

- **Fastest way to make connected borders, frames, rivets, or bevels:** use `border` (only 4 tiles in a `2x2` PNG).
- **Opaque 5-tile CTM art:** use `compact` (5 tiles, stitched into 47 full single-quad tiles).
- **Full hand-drawn control over every corner and junction:** use `full` (47 tiles) or `simple` (16 tiles, 4-way cardinal).
- **Beams, logs, columns, or trim strips:** use `pillar` (follows block axis automatically), `horizontal`, or `vertical`.
- **Grass, moss, or sand spilling onto neighboring blocks:** use `overlay`.
- **Large murals or natural variety:** use `repeat` (world-aligned grid) or `random` (weighted deterministic variants).

## Overview of all 14 modes

| Mode | Texture field | Tile count / sheet layout | Behavior |
| --- | --- | --- | --- |
| `border` | `overlay` | `2x2` PNG (4 tiles) | Composites onto the block's base texture (or transparency when `replaceBase: true`). Collapses 47 states to 16 when tile 3 is empty. |
| `compact` | `tiles` | `5x1`, `1x5`, `3x2`, or 5 files | `[0: isolated, 1: horizontal, 2: vertical, 3: interior, 4: inner corners]`. |
| `full` | `tiles` | `12x4` sheet or 47 files | Full 47-tile 8-way connected textures (`0..46`, slot `47` unused). |
| `simple` | `tiles` or `overlay` | `4x4` sheet or 16 files | 4-way cardinal connected textures (`N=1, E=2, S=4, W=8`). Supports `overlay` + `base` compositing. |
| `horizontal` | `tiles` or `overlay` | `4x1`, `2x2`, or 4 files | Connects left and right: `[0: isolated, 1: leftEnd, 2: middle, 3: rightEnd]`. Supports `overlay` compositing. |
| `vertical` | `tiles` or `overlay` | `4x1`, `1x4`, `2x2`, or 4 files | Connects up and down: `[0: isolated, 1: topEnd, 2: middle, 3: bottomEnd]`. Supports `overlay` compositing. |
| `pillar` | `tiles` or `overlay` | `4x1`, `1x4`, `2x2`, or 4 files | Follows block axis (`axis`: `"auto"`, `"x"`, `"y"`, `"z"`). Leaves end caps untouched when `faces` is omitted. |
| `horizontal+vertical` | `tiles` | `7x1` or 7 files | Horizontal joins take priority; falls back to vertical. |
| `vertical+horizontal` | `tiles` | `7x1` or 7 files | Vertical joins take priority; falls back to horizontal. |
| `top` | `tile` | 1 PNG | Replaces side faces (`faces` defaults to `"sides"`) when the block directly above matches `connect`. |
| `repeat` | `tiles` + `width` + `height` | `width * height` tiles | World-coordinate repeating mural on cubes and JSON shapes. |
| `random` | `tiles` + optional `weights` | Any count >= 1 | Deterministic `MurmurHash3(x, y, z)` weighted variant selection. |
| `fixed` | `tile` (or omitted with `seamlessBase: true`) | 1 PNG | Static slot replacement, or seamless-filters the block's own base texture when `tile` is omitted and `seamlessBase: true`. |
| `overlay` | `overlay` + `overlaySource` | `2x2` PNG (4 tiles) | Neighbor spill overlay baked into single-quad tiles; composes before vanilla 1.22 texture bleeding. |

---

## Visual Layouts

### `border` and `overlay` (`2x2`, 4 tiles)

Draw 4 equal square tiles (even width and height, such as `32x32` tiles on a `64x64` PNG). ConnectedTextures stitches all 47 connected states automatically.

![border and overlay 2x2 layout](images/layout-border-2x2.png)

### `compact` (`5x1`, `1x5`, `3x2`, or 5 files)

Use `compact` when your art is opaque and you want a dedicated interior tile (`3`) instead of compositing an overlay over a base texture.

![compact 5-tile layout](images/layout-compact-5.png)

### `horizontal`, `vertical`, and `pillar` (4 tiles)

Use `horizontal` for rails or horizontal trim, `vertical` for stacked walls, and `pillar` for logs or columns that rotate along `x`, `y`, or `z`.

![horizontal, vertical, and pillar 4-tile layout](images/layout-linear-4.png)

### `horizontal+vertical` and `vertical+horizontal` (7 tiles)

Combines both axes into a single 7-tile sheet. Tiles `1..3` handle the primary axis, and tiles `4..6` handle the fallback axis when the primary axis has no neighbors.

![horizontal+vertical and vertical+horizontal 7-tile layout](images/layout-hv-7.png)

### `simple` (`4x4`, 16 tiles)

Connects on the 4 cardinal sides (`N`, `E`, `S`, `W`) with no inner corner dots. Each tile's index equals `N(1) + E(2) + S(4) + W(8)`.

![simple 4x4 16-tile layout](images/layout-simple-16.png)

### `full` (`12x4`, all 47 connected variants)

Provides full artistic control over every 8-way connection state (tiles `0..46`; bottom-right slot `47` is unused). Dark blue marks outer borders where no neighbor connects; red marks inner corner notches where both adjacent cardinal neighbors connect but the diagonal neighbor does not.

![full 12x4 47-tile layout](images/layout-full-47.png)

- **Row 0 (`0..11`)**: `0` isolated, `1..3` horizontal strip (`E`, `E+W`, `W`), `4..5` T-junctions with both inner corners, `6..7` side T-junctions with 1 inner corner, `8..11` open interiors missing 1 or 2 top/bottom corners.
- **Row 1 (`12..23`)**: `12` top cap (`S`), `13..15` clean top edge (`S+E+SE`, `S+E+W+SE+SW`, `S+W+SW`), `16..19` T-junctions with 1 inner corner, `20..23` open interiors missing 1 or 2 corners.
- **Row 2 (`24..35`)**: `24` vertical middle (`N+S`), `25` clean left edge, **`26` full interior (all 8 neighbors)**, `27` clean right edge, `28..31` top T/corners with inner notches, `32..35` interiors with 2 or 3 inner corners.
- **Row 3 (`36..46`)**: `36` bottom cap (`N`), `37..39` clean bottom edge (`N+E+NE`, `N+E+W+NE+NW`, `N+W+NW`), `40..43` L/T junctions with inner notches, `44..45` interiors with 3 inner corners, `46` interior with all 4 inner corners.

### `repeat`, `random`, `top`, and `fixed`

![repeat, random, top, and fixed layouts](images/layout-repeat-random-top.png)

---

## Tile indexing (`tileOrder`)

By default (`"tileOrder": "default"`), **tile `0` is always the isolated tile** across every mode.

If you are porting an older CTM sprite sheet where tile `0` is the start edge or interior instead of isolated, set `"tileOrder": "classic"` (or `"legacy"`) on `compact`, `horizontal`, `vertical`, `pillar`, `horizontal+vertical`, or `vertical+horizontal`. Remapping happens once at load time with zero runtime cost.

## Ways to pass `tiles`

The `tiles` property accepts three formats:

1. **Single spritesheet PNG** (recommended): `"mypack:block/brick/ctm-sheet"`
2. **Wildcard folder path** (natural numeric sort `0.png, 1.png, ..., 10.png`): `"mypack:block/brick/ctm/*"`
3. **Explicit JSON array**: `["mypack:block/brick/0", "mypack:block/brick/1", "mypack:block/brick/2", "mypack:block/brick/3"]`

## Making non-tileable base textures seamless (`seamlessBase`)

Some vanilla or modded base textures have a visible color shift between opposite edges (for example bismuth sheets or veined stone). Setting `"seamlessBase": true` on any compositing rule (`border`, `overlay`, `simple`/`horizontal`/`vertical`/`pillar` with `overlay`, or `fixed`) runs periodic-plus-smooth decomposition on the base bitmap once at bake time:

- Removes only the low-frequency color jump between opposite edges.
- Preserves pixel-level detail, sharpness, brightness, and alpha.
- Leaves already-seamless textures unchanged.
- Never modifies or redistributes vanilla PNG files, so resource packs still apply cleanly.
