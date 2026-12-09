# JSON Rule Reference

External rules live in `assets/<domain>/config/connectedtextures/*.json` (as a JSON array of rule objects or a single rule object). Inline rules live inside `attributes.connectedTextures` on a blocktype JSON.

## Rule fields

| Field | Default | Description |
| --- | --- | --- |
| `targets` | Block code (inline) | Wildcard block code or array of codes (for example `["game:glass-*"]`). Required in external packs. |
| `exclude` | `[]` | Wildcard block codes excluded from `targets`. |
| `texture` | `"*"` | Target texture slot name or array of names (`"frame"`, `["north", "east", "south", "west", "up", "down"]`, or `"*"` for all slots). |
| `mode` | Required (unless `disable: true`) | One of the 14 modes in [Modes and Sprite Sheets](Modes-and-Sprite-Sheets). |
| `overlay`, `tiles`, `tile` | Mode-dependent | Asset path, wildcard path, or array of paths. Omit `textures/` and `.png`. |
| `base` | Block's own texture | Optional base texture override or ordered fallback array (for example `["primary", "fallback"]`) for compositing modes. |
| `blendMode` | `"Normal"` | Vintage Story `EnumColorBlendMode` (`Normal`, `Overlay`, `Multiply`, `Screen`, etc.). |
| `replaceBase` | `false` | In `border` and overlay-set modes, composites onto a transparent canvas instead of the block's base texture. |
| `seamlessBase` | `false` | Removes opposite-edge color discontinuities from the base texture at bake time while preserving interior detail and alpha. |
| `preserveAlternates` | `false` | In `border` and `overlay` modes, bakes connected variants separately for each vanilla alternate texture on the block. |
| `tileOrder` | `"default"` | `"default"` (`0 = isolated`) or `"classic"` / `"legacy"`. |
| `faces` | `"all"` (`"sides"` for `top`) | `"all"`, `"sides"`, `"horizontal"`, `"vertical"`, or any array of `"north"`, `"east"`, `"south"`, `"west"`, `"up"`, `"down"`. |
| `connect` | `"sameBlock"` | Connection predicate (string shorthand or predicate object). |
| `connectGroup` | None | Cross-mod group name that matching target blocks join automatically. |
| `overlaySource` | Required for `overlay` | Predicate describing which neighbor blocks spill onto `targets`. |
| `axis` | `"auto"` | Pillar axis for `pillar` mode: `"auto"`, `"x"`, `"y"`, or `"z"`. |
| `width`, `height` | Required for `repeat` | Grid dimensions for `repeat` mode. |
| `weights` | Equal weights | Optional integer weight array for `random` mode. |
| `priority` | `0` inline / `25` vanilla / `50` API / `100` external | Higher values win per `(block, texture, face)`. |
| `disable` | `false` | Suppresses lower-priority rules for matching targets, texture slots, and faces. |

## Variant placeholders

Any string in `base`, `overlay`, `tiles`, `tile`, `connectGroup`, or `connect.match` can use Vintage Story variant placeholders such as `{rock}`, `{color}`, `{type}`, `{metal}`, or `{rot}`. Placeholders are expanded per matched block variant during compilation:

```json
{
  "targets": ["game:glass-*"],
  "texture": "frame",
  "mode": "border",
  "overlay": "mypack:block/glass/frame-2x2",
  "replaceBase": true,
  "connect": {
    "match": ["game:glass-{color}", "game:glassslab-{color}-*"],
    "innerSeams": true
  }
}
```

## Connection predicates (`connect` and `overlaySource`)

### String shorthands

- `"sameBlock"` (default): connects only to blocks with the exact same `BlockId`.
- `"sameBaseCode"`: connects to any variant sharing the same base code prefix (for example `glass-plain` and `glass-blue`).
- `"sameMaterial"`: connects to any block with the same `EnumBlockMaterial`.

### Predicate object fields

Combine any of the fields below inside `"connect": { ... }`:

- `match`: array of wildcard block codes (for example `["game:glass-*", "mymod:window-*"]`).
- `exclude`: array of wildcard exclusions.
- `group`: cross-mod connection group name (blocks join via `connectGroup`, `block.Attributes["connectedTextureGroup"]`, or `IConnectedTexturesAPI.RegisterConnectionGroup`).
- `tag`: Vintage Story collectible tag name.
- `attribute` (and optional `value`): matches `block.Attributes`.
- `predicate`: custom C# predicate ID registered with `IConnectedTexturesAPI.RegisterPredicate` (supported on `connect`).
- `innerSeams`: when `true`, breaks connections to a neighbor if the block directly in front of that neighbor also matches `connect`. Useful for recessed glass windows and concave corners.

All JSON predicates compile once into dense `BlockId` bitsets for O(1) neighbor checks.

## Coplanar geometry check (slabs and partial blocks)

When rules allow different shapes or orientations to connect (such as full blocks with slabs, or perpendicular slabs at an L-corner), ConnectedTextures automatically checks each face's bounds from `CollisionBoxes` / `SelectionBoxes`:

- Two faces only connect when they lie on the exact same plane, touch physically with no air gap, and the neighbor covers the full shared edge (so wider faces never lose borders on exposed halves).
- For standing slabs that meet a perpendicular standing slab at an L-corner, the top and bottom cap quad splits automatically into two halves: the overlapping half opens its border cleanly into the neighbor, while the exposed half keeps its full outer border.
- For `MergeMaterial` transparent blocks (such as glass slabs), internal divider faces are culled when 100% covered by a flush neighbor, or clipped along the shared axis when half-covered (for example where a glass slab meets a full glass block or a perpendicular slab).
- Full cubes take a single bitmask fast-path with zero overhead.

## Priority layering

When multiple rules target the same `(block, texture slot, face)`, the highest `priority` wins:

| Source | Default priority |
| --- | --- |
| Inline `blocktypes/*.json` attributes | `0` |
| Built-in vanilla pack | `25` |
| C# API (`IConnectedTexturesAPI.RegisterRule`) | `50` |
| External JSON packs (`assets/*/config/connectedtextures/*.json`) | `100` |
