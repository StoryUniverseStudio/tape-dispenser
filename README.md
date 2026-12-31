# Tape dispenser

One adjustable desk tape dispenser for Blender, with a roll of clear tape that runs down.

![Two tape dispensers: a black one with a nearly full roll and a grey one with little tape left](images/preview.jpg)

- **The roll runs down,** from full to an empty hub
- **The tape is real:** it leaves the roll, crosses the cutter and can stick out past it
- **The roll turns,** and can be animated
- **A toothed steel cutter** and a soft pad under the base
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Tape dispenser.blend`, or append the **Tape dispenser** object to your scene. Select it and change the settings in its **Tape dispenser** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Body** and **Hub** with [Plastic](https://github.com/StoryUniverseStudio/plastic), **Tape** with [Sticky tape](https://github.com/StoryUniverseStudio/sticky-tape), **Cutter** with [Steel](https://github.com/StoryUniverseStudio/steel), and **Pad** with [Foam rubber](https://github.com/StoryUniverseStudio/foam-rubber).

It stands on the table, and the origin is under its middle. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Length | Front to back |
| Tape width | Tape width |
| Tape left | 0 is an empty hub, and 1 is a new roll |
| Pulled out | How far the tape sticks out past the cutter |
| Roll turned | Roll turned |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Body, Hub, Tape, Cutter, Pad | The materials |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "tape-dispenser:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Tape dispenser | 34 × 156 × 63 mm | A nearly full roll |
| Tape dispenser low | 34 × 164 × 53 mm | Little tape left |
| Tape dispenser wide | 40 × 169 × 63 mm | For 25 mm tape |

Sizes are X × Y × Z.

Names, sizes and origins match at every level, so you can swap one level for another.

## Where the design comes from

The normal size follows a [desktop dispenser](https://www.staples.com/product_24514182) that is about 6 in (152 mm) long. The curves are an estimate, and it isn't a copy of any maker's. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Foam rubber](https://github.com/StoryUniverseStudio/foam-rubber), [Plastic](https://github.com/StoryUniverseStudio/plastic), [Steel](https://github.com/StoryUniverseStudio/steel) and [Sticky tape](https://github.com/StoryUniverseStudio/sticky-tape).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
