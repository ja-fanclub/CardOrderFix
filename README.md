# CardOrderFix

A [Lovely](https://github.com/ethangreen-dev/lovely-injector) mod for Balatro that keeps card order the same after you quit and continue a run. Based on SortIdFix, which is the first commit here.

- **`sort_id` (from SortIdFix):** new cards always get higher IDs than the cards in the save.
- **`unique_val` (added here):** identical cards in hand stay in creation order instead of swapping places.

## Installation

1. Install [Lovely](https://github.com/ethangreen-dev/lovely-injector).
2. Put this folder in the game's `Mods` folder.
3. Remove SortIdFix if you have it; this replaces it.
