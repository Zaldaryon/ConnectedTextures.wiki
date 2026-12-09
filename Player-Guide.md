# Player Guide

ConnectedTextures runs strictly on the client (`requiredOnServer: false`). You can use it on vanilla multiplayer servers, and you can add or remove it from an existing save at any time without affecting world data.

## Built-in vanilla pack

When you install the mod, the built-in vanilla pack is on by default. It draws directly on top of your active texture pack, so custom resource packs keep their own colors and style.

- **Glass (`glass`)**: all 11 full glass blocks (`plain`, `quartz`, and 9 colored glass blocks) connect across walls, floors, and ceilings, with smooth frame bars and crisp inside corners.
- **Glass slabs (`glassSlabs`)**: all glass slab orientations connect across wide faces, narrow edges, L-corners, and flush full-block-to-slab joins, with internal glass divider walls hidden.
- **Polished rock (`polishedRock`)**: all vanilla polished stone blocks connect across their 6 outer faces while leaving chisel inside textures untouched.
- **Polished rock slabs (`polishedRockSlabs`)**: all polished stone slabs connect across wide faces, narrow edges, L-corners, and flush full-block-to-slab joins.
- **Riveted metal (`rivetedMetal`)**: all new and corroded riveted metal blocks keep rivets only along the outer edges of a group, with smooth metal interiors.

## Toggling categories in-game

You can change any setting live in chat without restarting Vintage Story:

| Command | What it does |
| --- | --- |
| `.ctm config` | Shows the current config and active toggles. |
| `.ctm toggle glass` | Turns connected full glass blocks on or off. |
| `.ctm toggle glassSlabs` | Turns connected glass slabs on or off. |
| `.ctm toggle polishedRock` | Turns connected polished rock blocks on or off. |
| `.ctm toggle polishedRockSlabs` | Turns connected polished rock slabs on or off. |
| `.ctm toggle rivetedMetal` | Turns connected riveted metal blocks on or off. |
| `.ctm toggle connectDifferentGlassColors` | Lets different glass colors connect to each other (off by default). |
| `.ctm toggle innerSeams` | Turns inner seam lines on concave glass corners on or off (off by default). |
| `.ctm toggle all` | Enables or disables the entire mod live. |
| `.ctm reload` | Reloads `ConnectedTexturesConfig.json`, rules, and textures, then redraws chunks. |

## Config file

All toggles are saved in `ModConfig/ConnectedTexturesConfig.json`:

```json
{
  "Enabled": true,
  "VanillaPack": {
    "Glass": true,
    "GlassSlabs": true,
    "PolishedRock": true,
    "PolishedRockSlabs": true,
    "RivetedMetal": true,
    "ConnectDifferentGlassColors": false,
    "InnerSeams": false
  }
}
```

If you edit the file while the game is running, run `.ctm reload` (or `/reload textures`) in chat to apply your changes immediately.

## Using with other texture packs

- Regular Vintage Story texture packs work automatically because built-in rules composite onto your active base textures.
- Third-party ConnectedTextures packs run at `priority: 100` by default, which overrides the built-in vanilla pack (`priority: 25`) automatically without any manual config changes.
