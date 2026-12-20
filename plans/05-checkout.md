# Plan: payment

**Goal:** finish the order in three steps, without worrying about where the data goes.

## Build
1. Step 1, personal details. Step 2, shipping address. Step 3, card payment.
2. Order summary next to the form, with the same figures as the cart.
3. Confirmation page after paying.

## Decisions
- The three steps are on one page, numbered. Each one is marked as complete when its fields are valid. Hiding steps would need JavaScript, or would hide the errors with them.
- The fields have no `name`, so the browser sends nothing: no card number in the address, no data on a server. The page asks people not to use a real card.
- The browser checks the format of each field. It cannot know what day it is, so the expired cards it refuses are those from before December 2026.

## Check
- An empty form does not go through, and the first wrong field gets the focus.
- A complete form reaches the confirmation, and the address shows none of the data.
