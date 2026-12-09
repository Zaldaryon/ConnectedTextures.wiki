# Creating a Texture Pack

You do not need to write any C# code to make a connected texture pack. A client-only pack is just a folder (or `.zip`) with a `modinfo.json`, one or more JSON rule files, and your PNG textures.

## Step 1: Create the folder layout

Create a new folder inside your Vintage Story `Mods` directory (you can develop directly in an unzipped folder while testing):

```text
my-ctm-pack/
├── modinfo.json
└── assets/
    └── mypack/
        ├── config/
        │   └── connectedtextures/
        │       └── glass.json
        └── textures/
            └── block/
                └── glass/
                    └── frame-2x2.png
```

Replace `mypack` with your own lowercase domain name.

## Step 2: Add `modinfo.json`

Mark the pack as a client-only theme mod with `connectedtextures` as a dependency:

```json
{
  "type": "theme",
  "modid": "myctmpack",
  "name": "My Connected Textures Pack",
  "authors": ["YourName"],
  "description": "Custom connected glass and stone borders.",
  "version": "1.0.0",
  "side": "Client",
  "requiredOnServer": false,
  "dependencies": {
    "game": "1.22.0",
    "connectedtextures": "0.2.0"
  }
}
```

## Step 3: Draw your `2x2` border PNG

The easiest way to start is **`border` mode**, which only requires **4 tiles** arranged in a single `2x2` transparent PNG (for example `64x64` total = four `32x32` tiles). ConnectedTextures stitches all 47 connected states automatically on the CPU when the game loads.

```text
+-------------------+-------------------+
| 0: isolated       | 1: horizontal     |
| (all 4 outer      | (top + bottom     |
|  edges drawn)     |  edges only)      |
+-------------------+-------------------+
| 2: vertical       | 3: inner corners  |
| (left + right     | (4 small inner    |
|  edges only)      |  corner dots)     |
+-------------------+-------------------+
```

**Tips for crisp textures:**
- Each tile must have even width and height (such as `16x16`, `32x32`, or `64x64`).
- Keep the middle transparent so the block's base texture shows through (or use `"replaceBase": true` for transparent glass frames).
- If you leave tile `3` (inner corners) completely transparent, the mod automatically collapses 47 states down to 16 atlas tiles to save atlas space.
- Make sure pixels along horizontal bars wrap cleanly from left (`x = 0`) to right (`x = width - 1`) so there is no light/dark jump between adjacent blocks.

## Step 4: Write your first JSON rule

Create `assets/mypack/config/connectedtextures/glass.json`:

```json
[
  {
    "targets": ["game:glass-*"],
    "exclude": ["game:glass-quartz"],
    "texture": "frame",
    "mode": "border",
    "overlay": "mypack:block/glass/frame-2x2",
    "replaceBase": true,
    "connect": {
      "match": ["game:glass-{color}"],
      "innerSeams": true
    },
    "priority": 100
  }
]
```

Notice how `overlay` omits `textures/` and `.png`: `"mypack:block/glass/frame-2x2"` loads `assets/mypack/textures/block/glass/frame-2x2.png`.

### Example: Beveled stone blocks over vanilla textures

If you want to composite a subtle bevel or mortar border onto solid blocks (keeping each stone's own texture underneath), set `"replaceBase": false` and choose a `blendMode` such as `"Normal"` or `"Overlay"`:

```json
[
  {
    "targets": ["game:rockpolished-*"],
    "texture": ["north", "east", "south", "west", "up", "down"],
    "mode": "border",
    "overlay": "mypack:block/stone/bevel-2x2",
    "base": "game:block/stone/polishedrock/{rock}-inside",
    "blendMode": "Normal",
    "replaceBase": false,
    "seamlessBase": true,
    "connect": "sameBlock",
    "priority": 100
  }
]
```

Setting `"seamlessBase": true` removes opposite-edge color jumps from the base texture at bake time while keeping all interior pixel detail sharp.

## Step 5: Test and reload live in-game

You do not need to restart Vintage Story while editing PNGs or JSON rules:

1. Enable your pack in the Mod Manager and enter a Creative world.
2. Edit your PNG or JSON file and save it.
3. Run **`.ctm reload`** in chat to recompile rules, re-bake the atlas, and redraw loaded chunks.
4. Look at any block and run **`.ctm inspect`** in chat to see which rule matched, the active neighbor mask, and which tile index is being rendered.
5. Check `~/.config/VintagestoryData/Logs/client-main.log` (or `%AppData%\VintagestoryData\Logs\client-main.log` on Windows) if a rule did not apply; any JSON typo or missing texture path is logged with a `[ConnectedTextures]` warning.

## Overriding or disabling built-in vanilla rules

Built-in vanilla pack rules run at `priority: 25`, while external packs default to `priority: 100`.

- To **replace** a built-in rule, just target the same block and texture slot in your pack (default `priority: 100` wins automatically).
- To **disable** a built-in rule without replacing it (for example, turning off connected textures on granite only), add a disable rule:

```json
[
  {
    "targets": ["game:rockpolished-granite"],
    "texture": "*",
    "disable": true,
    "priority": 100
  }
]
```

## Packaging for release

Zip the contents of `my-ctm-pack/` so that `modinfo.json` and `assets/` are at the top level of the archive (not nested inside an extra subfolder).
