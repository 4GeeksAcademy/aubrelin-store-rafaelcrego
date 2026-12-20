# Plan: cart

**Goal:** see what is being bought and what it costs, with sums that can be checked by hand.

## Build
1. Full page with three sample pieces: thumbnail, unit price, quantity, total per piece.
2. Summary: subtotal, tax, total and the "Purchase" button.

## Decisions
- Shops in France show prices with VAT included. So the total is what the customer saw in the catalog, and the summary splits it into the amount before VAT and the 20% VAT.
- Sums: 145 + 2 × 85 + 45 = 360. Before VAT: 300. VAT: 60.
- Quantities are fixed. Without JavaScript the total cannot follow a change, and a wrong total is worse than a fixed one. The page says that it is a sample order.

## Check
- The sums above, on the cart and on the payment page.
