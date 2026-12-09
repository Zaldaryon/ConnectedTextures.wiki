# Mod Author Guide

ConnectedTextures is designed so content mods can support connected textures with **zero hard dependency** and **zero C# code**, while code mods have a clean client API when they need custom logic.

## Option 1: Inline rules in `blocktypes/*.json` (soft dependency)

Vanilla Vintage Story syncs `block.Attributes` from server to client automatically. Add a `connectedTextures` block inside `attributes` in your blocktype JSON:

```json
{
  "code": "polishedstone",
  "variantgroups": [
    { "code": "rock", "states": ["granite", "marble", "slate"] }
  ],
  "textures": {
    "all": { "base": "mymod:block/stone/polished/{rock}" }
  },
  "attributes": {
    "connectedTextures": {
      "all": {
        "mode": "border",
        "overlay": "mymod:block/stone/polished/bevel-2x2",
        "blendMode": "Normal",
        "seamlessBase": true,
        "connect": "sameBlock"
      }
    }
  }
}
```

- Players **with** ConnectedTextures installed get connected borders automatically.
- Players **without** ConnectedTextures installed see your normal `base` texture with no errors and no server requirement.
- For multi-texture JSON shapes (such as framed windows), target only the texture slot that should connect (for example `"frame"` instead of `"all"`). All other texture slots on the shape stay untouched.

## Option 2: Cross-mod connections with `connectGroup`

Two unrelated mods can connect their blocks to each other without depending on each other by sharing a group name.

Either set `connectGroup` in a rule:

```json
{
  "targets": ["mymod:window-*"],
  "texture": "frame",
  "mode": "border",
  "overlay": "mymod:block/window/frame-2x2",
  "replaceBase": true,
  "connectGroup": "framed-glass",
  "connect": {
    "group": "framed-glass",
    "innerSeams": true
  }
}
```

Or tag your block in `blocktypes/*.json` via `attributes`:

```json
"attributes": {
  "connectedTextureGroup": "framed-glass"
}
```

## Option 3: C# API (`ConnectedTextures.Api`)

Reference `ConnectedTextures.dll` (optional/soft reference or dependency) and fetch `IConnectedTexturesAPI` during `StartClientSide`:

```csharp
using ConnectedTextures.Api;
using ConnectedTextures.Mod;
using Vintagestory.API.Client;
using Vintagestory.API.Common;

public class MyModSystem : ModSystem
{
    public override void StartClientSide(ICoreClientAPI capi)
    {
        IConnectedTexturesAPI? ctmApi = capi.ModLoader
            .GetModSystem<ConnectedTexturesModSystem>()?.Api;

        if (ctmApi == null)
        {
            return;
        }

        // 1. Register a cross-mod connection group
        ctmApi.RegisterConnectionGroup(
            "framed-glass",
            block => block.Code?.Domain == "mymod" && block.Code.Path.StartsWith("window-"));

        // 2. Register a custom C# neighbor predicate (referenced in JSON as "predicate": "mymod:same-tint")
        ctmApi.RegisterPredicate("mymod:same-tint", new SameTintPredicate());

        // 3. Register a rule programmatically (default priority: 50)
        ctmApi.RegisterRule(new ConnectedTextureRuleSpec
        {
            Targets = new[] { "mymod:framedpane-*" },
            TextureSlot = "frame",
            Mode = ConnectedTextureMode.Border,
            Overlay = "mymod:block/window/frame-2x2",
            ReplaceBase = true,
            Connect = new ConnectPredicateSpec
            {
                Group = "framed-glass",
                InnerSeams = true
            }
        });
    }
}
```

### Resolving connected tiles in custom tesselators

If your mod builds custom meshes inside `BlockEntity.OnTesselation` or `Block.OnJsonTesselation`, you can resolve the active connected texture sub-ID directly:

- `ctmApi.TryResolveTextureSubId(block, sourceTextureSubId, worldFace, blockAccessor, pos, uvRotationSteps, out int resolvedTextureSubId)` for `BlockEntity.OnTesselation`
- `ctmApi.TryResolveTextureSubId(block, sourceTextureSubId, worldFace, chunkBlocksExt, extIndex3d, posX, posY, posZ, uvRotationSteps, out int resolvedTextureSubId)` for `Block.OnJsonTesselation`
- `ctmApi.RequestRebuild()` if your mod registers rules or groups dynamically after startup

## Debugging and testing tips

- **`.ctm inspect`**: aim at any face of your block in-game to see the winning rule source, active bitmask, tile index, and resolved texture sub-ID.
- **`.ctm stats`**: prints total compiled blocks, rules, baked tiles, deduplicated tiles, and bake time.
- **`.ctm reload`** (or `/reload textures`): reloads JSON rules and PNGs live without restarting the game.
- **Common mistakes to check:**
  - Texture paths must omit `textures/` and `.png` (write `"mymod:block/glass/frame-2x2"`, not `"mymod:textures/block/glass/frame-2x2.png"`).
  - For `border` mode, tile width and height must be even numbers (for example `32x32` tiles on a `64x64` PNG).
  - Check `client-main.log` for `[ConnectedTextures]` warnings whenever a rule does not show up.
