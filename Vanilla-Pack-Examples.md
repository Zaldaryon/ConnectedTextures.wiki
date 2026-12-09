# Vanilla Pack Examples

These are real rules from ConnectedTextures' built-in vanilla pack. Copy any of them into your own pack under `assets/<domain>/config/connectedtextures/*.json`, change `priority` to `100` (or remove `priority` to use the external default of `100`), and point `overlay` to your own PNG to customize how vanilla blocks look.

## 1. Full glass blocks (`border` + `replaceBase` + `seamlessBase`)

Vanilla glass uses a two-slot JSON shape (`frame` for the dark lead border and `material` for the glass pane). Two separate rules let each slot do its job:

- The `frame` rule replaces the lead border with a transparent `2x2` overlay (`replaceBase: true`) and connects to matching glass blocks and slabs. The built-in pack leaves `innerSeams` off by default (set `"innerSeams": true` if you want corner lines on concave glass corners).
- The `material` rule uses `"mode": "fixed"` with `"seamlessBase": true` (and no `tile` path) to smooth out opposite-edge color jumps on the vanilla glass texture itself.

```json
[
  {
    "targets": ["game:glass-*"],
    "texture": "frame",
    "mode": "border",
    "overlay": "connectedtextures:vanilla/glass-frame-2x2",
    "replaceBase": true,
    "connect": {
      "match": ["game:glass-{color}", "game:glassslab-{color}-*"],
      "innerSeams": false
    },
    "priority": 100
  },
  {
    "targets": ["game:glass-*"],
    "texture": "material",
    "mode": "fixed",
    "seamlessBase": true,
    "priority": 100
  }
]
```

## 2. Glass slabs (`border` on wide faces + `simple` on narrow edges)

Glass slabs use `frame2` for the two wide faces and `frame` for the four narrow 8-voxel edges. Because the narrow edges only sample the bottom half of the texture (`uv: [0, 8, 16, 16]`), they use `"mode": "simple"` with a `4x4` (16-tile) overlay so all four sides (`N`, `E`, `S`, `W`) can connect independently. Coplanar geometry checks prevent non-flush orientations from connecting.

```json
[
  {
    "targets": ["game:glassslab-*"],
    "texture": "frame2",
    "mode": "border",
    "overlay": "connectedtextures:vanilla/glass-frame-2x2",
    "replaceBase": true,
    "connect": {
      "match": ["game:glassslab-{type}-*", "game:glass-{type}"],
      "innerSeams": false
    },
    "priority": 100
  },
  {
    "targets": ["game:glassslab-*"],
    "texture": "frame",
    "mode": "simple",
    "overlay": "connectedtextures:vanilla/glass-slab-edge-4x4",
    "replaceBase": true,
    "connect": {
      "match": ["game:glassslab-{type}-*", "game:glass-{type}"],
      "innerSeams": false
    },
    "priority": 100
  }
]
```

## 3. Polished rock blocks (targeting outer faces only)

Vanilla polished rock blocks have extra `inside-*` texture slots used by chiseling. Listing only `["north", "east", "south", "west", "up", "down"]` keeps chisel interiors untouched. Setting `base` to `game:block/stone/polishedrock/{rock}-inside` replaces the pre-baked vanilla outer bevel with the clean stone interior before compositing the connected `2x2` bevel overlay, and `seamlessBase: true` smooths out edge jumps on strongly veined rocks such as suevite, travertine, and granite.

```json
[
  {
    "targets": ["game:rockpolished-*"],
    "texture": ["north", "east", "south", "west", "up", "down"],
    "mode": "border",
    "overlay": "connectedtextures:vanilla/polished-rock-bevel-2x2",
    "base": "game:block/stone/polishedrock/{rock}-inside",
    "blendMode": "Normal",
    "replaceBase": false,
    "seamlessBase": true,
    "connect": {
      "match": ["game:rockpolished-{rock}", "game:polishedrockslab-{rock}-*"]
    },
    "priority": 100
  }
]
```

## 4. Polished rock slabs (wide faces + horizontal and vertical narrow edges)

Polished rock slabs split into wide faces (`border` mode) and narrow edges (`simple` mode). Horizontal 8-voxel bands use `polished-rock-slab-edge-4x4`, while vertical 8-voxel bands (side faces of standing slabs and top/bottom of `east`/`west` slabs) use `polished-rock-slab-edge-v-4x4`.

```json
[
  {
    "targets": ["game:polishedrockslab-*-up-*", "game:polishedrockslab-*-down-*"],
    "texture": ["up", "down"],
    "faces": ["up", "down"],
    "mode": "border",
    "overlay": "connectedtextures:vanilla/polished-rock-bevel-2x2",
    "base": "game:block/stone/polishedrock/{rock}-inside",
    "blendMode": "Normal",
    "replaceBase": false,
    "seamlessBase": true,
    "connect": {
      "match": ["game:polishedrockslab-{rock}-*", "game:rockpolished-{rock}"]
    },
    "priority": 100
  },
  {
    "targets": ["game:polishedrockslab-*-up-*", "game:polishedrockslab-*-down-*"],
    "texture": ["north", "east", "south", "west"],
    "faces": ["north", "east", "south", "west"],
    "mode": "simple",
    "overlay": "connectedtextures:vanilla/polished-rock-slab-edge-4x4",
    "base": "game:block/stone/polishedrock/{rock}-inside",
    "blendMode": "Normal",
    "replaceBase": false,
    "seamlessBase": true,
    "connect": {
      "match": ["game:polishedrockslab-{rock}-*", "game:rockpolished-{rock}"]
    },
    "priority": 100
  }
]
```

## 5. Riveted metal blocks (ordered `base` fallbacks + corroded variants)

Not every vanilla metal has a `sheet-plain/{metal}1` texture (for example, bismuth only ships `bismuth3` and `plate/bismuth`). Passing an ordered array to `base` lets ConnectedTextures pick the first texture that exists for each metal automatically. Corroded riveted blocks (and `game:metalblock-corroded-sheet-copper`) use `tarnished/{metal}` as their base.

```json
[
  {
    "targets": ["game:metalblock-new-riveted-*"],
    "texture": ["north", "east", "south", "west", "up", "down"],
    "mode": "border",
    "overlay": "connectedtextures:vanilla/riveted-metal-2x2",
    "base": [
      "game:block/metal/sheet-plain/{metal}1",
      "game:block/metal/sheet-plain/{metal}3",
      "game:block/metal/plate/{metal}"
    ],
    "blendMode": "Normal",
    "replaceBase": false,
    "seamlessBase": true,
    "connect": "sameBlock",
    "priority": 100
  },
  {
    "targets": ["game:metalblock-corroded-riveted-*"],
    "texture": ["north", "east", "south", "west", "up", "down"],
    "mode": "border",
    "overlay": "connectedtextures:vanilla/riveted-metal-2x2",
    "base": "game:block/metal/tarnished/{metal}",
    "blendMode": "Normal",
    "replaceBase": false,
    "seamlessBase": true,
    "connect": "sameBlock",
    "priority": 100
  }
]
```
