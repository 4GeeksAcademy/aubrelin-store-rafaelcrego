# Plan: catalog

**Goal:** find a piece by type and by size.

## Build
1. Filter bar before the list: category and size.
2. 20 pieces in a 4×5 grid. One category per row: jackets, shirts, pants, footwear, accessories.
3. Two columns on mobile, three on tablet, four on desktop.

## Decisions
- The filters must really filter. The category is part of the address, as in `catalog.html#shirts`, and the size is a radio button. CSS hides the cards that do not match.
- Changed after review: categories were radio buttons too. The category links in the footer could not press them, so they opened the full catalog. Now they open it filtered.
- Some combinations have no pieces, such as boots in size M. The page says so instead of showing an empty space.
- The client's document lists four categories. Jackets are a fifth one, because a workwear brand sells them first.

## Check
- Every category and size combination shows exactly the pieces it should.
- The number of pieces shown changes with the filter.
