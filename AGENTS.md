# Tape dispenser: notes for AI agents

One adjustable desk tape dispenser for Blender, with a roll of clear tape that runs down. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Tape dispenser.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Tape dispenser.blend", link=False) as (src, dst):
    dst.objects = ["Tape dispenser"]
tape_dispenser = dst.objects[0]
bpy.context.scene.collection.objects.link(tape_dispenser)

modifier = tape_dispenser.modifiers["Tape dispenser"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Tape left"]).value = 0.3
getattr(modifier.properties.inputs, ids["Roll turned"]).value = 1.0
tape_dispenser.update_tag()
```

## What to rely on

- **Origin:** under the middle. The cutter is at the front, towards -Y.
- **Material slots:** `Body`, `Hub`, `Tape`, `Cutter`, `Pad`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **The two tape settings are separate.** To animate pulling tape, key **Roll turned** and **Pulled out** together.

## Change it

The script is `tape-dispenser/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render a full, half-used and empty roll, at all three detail levels.
