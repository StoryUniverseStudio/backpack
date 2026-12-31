# Backpack: notes for AI agents

An assembly of separate objects that follow one control object. The pieces come from other repositories. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Backpack.json` | The recipe: every setting, part and position. **This is the master** |
| `Backpack.blend` | The adjustable assembly, built from the recipe. Don't edit it by hand |
| `asset.json` | The version, its settings, and which other repositories it needs |

## What to rely on

- **Origin:** the **Backpack** empty is on the ground, in the middle of the back edge. The back faces +Y, and the pocket -Y.
- **Pieces:** `Backpack, <part>`, such as `Backpack, body`, `Backpack, main zip` and `Backpack, left shoulder strap`.
- **The straps are stiff curves.** They don't fall by themselves when you tip the bag.

## Known traps

- **Stand it about 3 mm up.** The cord round the base dips just below the origin.
- **The bag is solid to look at, and doesn't open.** The zips only show where the sliders are.
- **Ready-made versions aren't stored here.** Build them with `--make`, and don't commit them.
- **Unused pieces are hidden, not deleted.** In `Backpack.blend`, drivers set `hide_render` and `hide_viewport`.

## Change it

Edit `Backpack.json` and build it again. Look at the tops of the straps and the buckles at the smallest and largest sizes.
