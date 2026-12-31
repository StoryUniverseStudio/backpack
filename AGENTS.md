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
- **Position turns the whole bag,** and the empty stays level. The straps are worked out for those four positions only. If you tip the empty yourself, they don't fall any further.
- **Main open runs the zip in its first quarter,** then folds the front down. **Pocket open** does the same.
- **It's hollow.** Put books in as separate objects. Leave about 10 mm all round for the lining, the facing behind the straps and the creases.

## Known traps

- **Its lowest point is on the ground,** to within 1 mm in most settings and 3 mm in all of them. Don't lift it.
- **Hanging needs a hook,** which isn't included. Put the empty where the hook meets the wall. The bag faces -Y.
- **Ready-made versions aren't stored here.** Build them with `--make`, and don't commit them.
- **Unused pieces are hidden, not deleted.** In `Backpack.blend`, drivers set `hide_render` and `hide_viewport`.

## Change it

Edit `Backpack.json` and build it again. Look at the tops of the straps and the buckles at the smallest and largest sizes, in every position. The rest line for lying on its front is worked out both here and in Backpack body, so change them together.
