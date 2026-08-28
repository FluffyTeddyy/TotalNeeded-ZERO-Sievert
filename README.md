# Total Needed for ZERO Sievert

Adds a **Total Needed** row to the bottom of the tooltip's left-side stats. It sums the required amounts for every tracked quest and crafting recipe that uses the hovered item, making it easy to compare the total directly with **In Stash**.

For tracked requirements of 1, 6, and 10, the tooltip displays:

```text
In Stash: 8
Total Needed: 17
```

The individual tracked-requirement rows remain unchanged. Total Needed shows the complete required amount; it does not subtract the number already in your stash.

<img width="1228" height="924" alt="image" src="https://github.com/user-attachments/assets/b42430cd-7a17-4695-b044-4eb1501f7003" />

## Installation

To use the mod on its own:

1. Copy the included `ZS_Vanilla` folder into your ZERO Sievert installation folder.
2. Allow it to overwrite `ZS_vanilla/ui/tooltip_item.ui` when prompted.

The complete tooltip file is based on the Steam-verified ZERO Sievert 1.2.92 vanilla file. Its only functional addition is the Total Needed calculation and row, plus the positioning changes required to make room for that row.

## Using it with another tooltip mod

Tooltip mods commonly replace the same `ZS_vanilla/ui/tooltip_item.ui` file, so installing one complete tooltip file after another will overwrite the earlier mod. To combine Total Needed with another tooltip mod:

1. Install your other tooltip mods first.
2. Open the resulting `ZS_vanilla/ui/tooltip_item.ui` file.
3. Move the existing **In Stash** `UiText` block to the bottom of the left-side stats.
4. Copy the block from `in_stash_and_total_needed_snippet.ui` and paste it immediately after **In Stash** inside the main `UiModalBack` block.
5. Use two consecutive free rows. The included vanilla layout uses `y = 140` for In Stash and `y = 178` for Total Needed.
6. Move later left-side content down enough to prevent overlap. Vanilla rows are spaced 38 pixels apart.

A manual merge is necessary because different tooltip mods can use different rows and coordinates.

## Compatibility

The mod uses ZERO Sievert's existing `ItemIsTracked`, `ItemTrackedGetArrayLength`, and `ItemTrackedGetTrackReqAmount` UI functions. The included complete tooltip was built from ZERO Sievert 1.2.92.
