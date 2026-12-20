# Plan: catalog

**Goal:** find a piece by type and by size.

## Build
1. Filter bar before the list: category and size.
2. 20 pieces in a 4×5 grid. One category per row: jackets, shirts, pants, footwear, accessories.
3. Two columns on mobile, three on tablet, four on desktop.

## Decisions
- The filters must really filter. They are radio buttons, and CSS `:has()` hides the cards that do not match.
- Some combinations have no pieces, such as boots in size M. The page says so instead of showing an empty space.
- The client's document lists four categories. Jackets are a fifth one, because a workwear brand sells them first.

## Check
- Every category and size combination shows exactly the pieces it should.
- The number of pieces shown changes with the filter.
