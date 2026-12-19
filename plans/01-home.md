# Plan: home

**Goal:** in one screen, understand what Aubrelin sells and how to start buying.

## Build
1. Navbar, reused on every page: logo, search bar, catalog, cart, account menu.
2. Hero: the chore jacket campaign. The drawing has numbered parts, explained next to it.
3. New arrivals: four pieces. Best sellers: four different pieces.
4. Footer, reused on every page: categories, legal, contact.
5. `Organization` structured data.

## Decisions
- The account menu is a `<details>` element: it opens without JavaScript. It only offers things that exist in the prototype.
- The search bar opens the catalog but cannot search. Plain HTML has no way to do it, and the README says so.
- Tailwind is compiled into one CSS file instead of loading the browser version, which makes every visitor download and run the compiler.

## Check
- The account menu opens with mouse and keyboard.
- The eight cards open the right product.
- Navbar fits at 320 px.
