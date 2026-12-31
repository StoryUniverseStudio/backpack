# Backpack

An adjustable school backpack for Blender, with padded straps, zips and a front pocket.

![Two navy backpacks with tan bases, one from the front and one from the back](images/preview.jpg)

- **Everything is there:** padded straps, buckles, webbing, a carrying loop, zips and a front pocket
- **Any size,** from a child's bag to a big one. The straps and pocket follow
- **Full or empty,** upright or slouched
- **Five colours,** with or without a suede base
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds, built when you need them
- **CC0:** free for anything, with no credit needed

## Quick start

The parts and materials come from other repositories, so those folders have to sit beside this one. This gets everything, at the right versions:

```
git clone https://github.com/StoryUniverseStudio/asset-format
git clone https://github.com/StoryUniverseStudio/backpack
python3 asset-format/asset_tool.py fetch backpack
```

Then link or append the **Backpack** collection from `Backpack.blend`. It has no scripts inside.

It starts at about 36 × 32 × 44 cm with its straps. Move or turn it with its **Backpack** empty, on the ground in the middle of the back. Made and tested in Blender 5.3. Older versions haven't been tested.

## Changing it

Open `Backpack.blend`, select the **Backpack** empty and change its custom properties:

| Setting | Starts at | Range |
|---|---|---|
| Width | 0.33 m | 0.24 to 0.42 m |
| Height | 0.43 m | 0.32 to 0.56 m |
| Depth | 0.165 m. At the bottom, without the pocket | 0.09 to 0.26 m |
| Fullness | 0.55 | 0 to 1 |
| Slouch | 0.35. How much the top sinks | 0 to 1 |
| Colour | 0 | 0 is navy, 1 is black, 2 is red, 3 is green, 4 is grey |
| Suede base | 1 | 0 is off, 1 is on |
| Wear | 0.35 | 0 to 1 |

![Close-up of the shoulder straps and carrying loop](images/straps.jpg)

![Close-up of the zips, seams and stitches](images/zips.jpg)

![Three more backpacks, in black, red and green](images/kinds.jpg)

## Where the design comes from

The overall size is close to shop listings of a classic 25 litre school pack, about 42 × 33 × 22 cm. The rest is estimated. It has no logo and isn't a copy of any brand.

**For a scene in about 2005,** this simple shape is right, and so it is for decades before and since.

## What it's made from

| Part | Repository |
|---|---|
| Bag, pocket and zips | [Backpack body](https://github.com/StoryUniverseStudio/backpack-body), which uses [Zipper](https://github.com/StoryUniverseStudio/zipper) |
| Shoulder straps | [Padded strap](https://github.com/StoryUniverseStudio/padded-strap) |
| Buckles | [Strap adjuster](https://github.com/StoryUniverseStudio/strap-adjuster) |
| Webbing and loop | [Leather strap](https://github.com/StoryUniverseStudio/leather-strap), in webbing |
| Materials | [Coated fabric](https://github.com/StoryUniverseStudio/coated-fabric), [Nylon webbing](https://github.com/StoryUniverseStudio/nylon-webbing), [Plastic](https://github.com/StoryUniverseStudio/plastic), [Suede](https://github.com/StoryUniverseStudio/suede) and [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel) |

## Rebuilding it

You only need this if you change the design. Everything is described in one file, `Backpack.json`, which lists its settings, its parts and where each piece goes. There are no scripts here. The shared compiler in [asset-format](https://github.com/StoryUniverseStudio/asset-format) builds the Blender files from it:

```
python3 asset-format/asset_tool.py fetch backpack --build
blender -b --factory-startup --python-exit-code 1 -P asset-format/compile.py -- "backpack/Backpack.json" --make adjustable
```

## Ready-made versions

These are plain meshes that can't be adjusted, for finished scenes. They aren't stored here. Build one with `--make`, such as `--make "Backpack:Standard"`, or leave out `--make` to build everything.

| Name | What it is | Faces: Hero, Standard, Background |
|---|---|---|
| Backpack | Navy, with a tan base | 577,000, 113,000, 3,300 |
| Backpack black plain | All black | 573,000, 113,000, 3,100 |
| Backpack red | Less full, and slouched | 568,000, 111,000, 3,300 |
| Backpack small green | 27 × 36 cm | 526,000, 101,000, 3,200 |

How recipes work is explained in [RECIPES.md](https://github.com/StoryUniverseStudio/asset-format/blob/main/RECIPES.md).

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the recipe and the program that builds it, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
