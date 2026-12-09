# Modes and Sprite Sheets

ConnectedTextures supports 14 modes. Every mode compiles into full single-quad atlas tiles on the CPU when the game loads, so connected faces work normally with mipmaps, shadows, and shaders, with no mipmap seam lines between tiles.

## Which mode should I pick?

- **Want the fastest way to make connected borders, frames, rivets, or bevels?** Use `border` (just 4 tiles in a `2x2` PNG).
- **Have opaque 5-tile CTM art?** Use `compact` (5 tiles, stitched into 47 full single-quad tiles).
- **Want full hand-drawn control over every corner and junction?** Use `full` (47 tiles) or `simple` (16 tiles, 4-way cardinal).
- **Connecting beams, logs, columns, or trim strips?** Use `pillar` (follows block axis automatically), `horizontal`, or `vertical`.
- **Want grass/sand/moss to spill onto neighboring blocks?** Use `overlay`.
- **Want large murals or natural variety?** Use `repeat` (world-aligned grid) or `random` (weighted deterministic variants).

## Overview of all 14 modes

| Mode | Texture field | Tile count / sheet layout | Behavior |
| --- | --- | --- | --- |
| `border` | `overlay` | `2x2` PNG (4 tiles) | Composites onto the block's base texture (or transparency when `replaceBase: true`). Collapses 47 states to 16 when tile 3 is empty. |
| `compact` | `tiles` | `5x1`, `1x5`, `3x2`, or 5 files | `[0: isolated, 1: horizontal, 2: vertical, 3: interior, 4: inner corners]`. |
| `full` | `tiles` | `12x4` sheet or 47 files | Full 47-tile 8-way connected textures. |
| `simple` | `tiles` or `overlay` | `4x4` sheet or 16 files | 4-way cardinal connected textures (`N=1, E=2, S=4, W=8`). Supports `overlay` + `base` compositing. |
| `horizontal` | `tiles` or `overlay` | `4x1`, `2x2`, or 4 files | Connects left/right: `[0: isolated, 1: leftEnd, 2: middle, 3: rightEnd]`. Supports `overlay` compositing. |
| `vertical` | `tiles` or `overlay` | `4x1`, `1x4`, `2x2`, or 4 files | Connects up/down: `[0: isolated, 1: topEnd, 2: middle, 3: bottomEnd]`. Supports `overlay` compositing. |
| `pillar` | `tiles` or `overlay` | `4x1`, `1x4`, `2x2`, or 4 files | Follows block axis (`axis`: `"auto"`, `"x"`, `"y"`, `"z"`). Leaves end caps untouched when `faces` is omitted. |
| `horizontal+vertical` | `tiles` | `7x1` or 7 files | Horizontal joins take precedence; falls back to vertical. |
| `vertical+horizontal` | `tiles` | `7x1` or 7 files | Vertical joins take precedence; falls back to horizontal. |
| `top` | `tile` | 1 PNG | Replaces side faces (`faces` defaults to `"sides"`) when the block directly above matches `connect`. |
| `repeat` | `tiles` + `width` + `height` | `width * height` tiles | World-coordinate repeating mural on cubes and JSON shapes. |
| `random` | `tiles` + optional `weights` | Any count >= 1 | Deterministic `MurmurHash3(x, y, z)` weighted variant selection. |
| `fixed` | `tile` (or omitted with `seamlessBase: true`) | 1 PNG | Static slot replacement, or seamless-filters the block's own base texture when `tile` is omitted and `seamlessBase: true`. |
| `overlay` | `overlay` + `overlaySource` | `2x2` PNG (4 tiles) | Neighbor spill overlay baked into single-quad tiles; composes cleanly before vanilla 1.22 texture bleeding. |

## Tile indexing (`tileOrder`)

By default (`"tileOrder": "default"`), **tile `0` is always the isolated tile** across every mode:

- **`border` (`2x2`)**: `0 = isolated`, `1 = horizontal` (top/bottom edges), `2 = vertical` (left/right edges), `3 = inner corners`.
- **`compact` (5 tiles)**: `0 = isolated`, `1 = horizontal`, `2 = vertical`, `3 = interior`, `4 = inner corners`.
- **`horizontal` / `vertical` / `pillar` (4 tiles)**: `0 = isolated`, `1 = start end`, `2 = middle`, `3 = finish end`.
- **`simple` (`4x4`, 16 tiles)**: index equals the 4-bit cardinal mask `N=1, E=2, S=4, W=8` (`0` = isolated, `15` = all 4 neighbors connected).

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
