# Plan: product view

**Goal:** have everything needed to decide, and one clear button.

## Build
1. Two columns: drawing on the left, at about half the width; on the right name, reference, price, size, quantity and "Add to cart".
2. Below: materials, and when to wear it.
3. `Product` structured data with price and availability.
4. `product.html` is the chore jacket. The other 19 pieces get the same view in `products/`.

## Decisions
- One product page would be enough for the brief, but then clicking on a pair of boots would open a jacket. That breaks the purchase, so each piece has its page.
- The 19 pages were filled in from one layout and one product list. Neither is in the repository, because the brief allows only HTML and Tailwind. From now on, a change to the layout has to be repeated in each file.
- Shoes show shoe sizes. Accessories show "One size".

## Check
- Each card leads to its own name, reference and price.
- Price on the page, in the catalog and in the structured data match.
