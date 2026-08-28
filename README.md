# Total Needed for ZERO Sievert

Adds a **Total Needed** row to item tooltips. Total Needed sums every tracked quest and crafting requirement for the hovered item.

For requirements of 1, 6, and 10, it displays:

```text
In Stash: 8
Total Needed: 17
```

The individual requirement rows remain unchanged.

## Important: manual installation

ZERO Sievert tooltip mods replace the same `ZS_vanilla/ui/tooltip_item.ui` file. Installing another complete tooltip file afterward would overwrite earlier changes, so this project intentionally provides both the `ZS_vanilla/ui/tooltip_item.ui` and the `in_stash_and_total_needed_snippet.ui` blocks so you can add it onto your existing `ZS_vanilla/ui/tooltip_item.ui`.

To use it on it's own:

1. Copy the ZS_Vanilla folder into your ZERO Sievert install folder.
2. When it asks you if you want to overwrite the current file, say yes.
3. That's it!

To use it alongside another tooltip mod:

1. Install your other tooltip mods first.
2. Open the resulting `ZS_vanilla/ui/tooltip_item.ui` file.
3. Copy everything from `in_stash_and_total_needed_snippet.ui`.
4. Paste it inside the main `UiModalBack` block, at the same nesting level as the other left-side `build UiText` blocks.
5. Change the `y` value to consecutive unused text rows in your layout. The supplied value is `216`.
6. Move later left-side content down enough to prevent overlap. The standard row spacing is 38 pixels.

This requires a direct file merge because tooltip layouts and coordinates can differ between mods.

## Scope

This repository contains the **Total Needed** addition as a overwrite option and manual-merge snippet.

## Compatibility

The snippet uses ZERO Sievert's existing `ItemIsTracked`, `ItemTrackedGetArrayLength`, and `ItemTrackedGetTrackReqAmount` UI functions. It was written against ZERO Sievert 1.2.92.
