# Aubrelin online store

Prototype of an online store for Aubrelin, a fictional French workwear brand. HTML and Tailwind CSS, no JavaScript.

**Live site:** https://4geeksacademy.github.io/aubrelin-store-rafaelcrego/

The client has to be able to make a complete purchase: find a piece, read about it, check the cart, pay and see the confirmation. Everything else came second.

## Pages

| View | File |
|---|---|
| Home | `index.html` |
| Catalog | `catalog.html` |
| Product | `product.html`, and the other 19 pieces in `products/` |
| Cart | `cart.html` |
| Payment | `checkout.html`, then `order-confirmed.html` |
| About and legal | `about.html` |

`plans/` has the direction of the project and one plan per view, with the decisions and what was set aside.

## Run it

```bash
python3 -m http.server 3000
```

Open http://localhost:3000. The compiled CSS is in the repository, so nothing needs installing to look at the site.

To change the styles:

```bash
npm install
npm run build
```

## How it works without JavaScript

- **Filters:** the category is the end of the address (`catalog.html#shirts`) and the size is a radio button. CSS `:target` and `:has()` hide the rest. The rules are in `src/input.css`.
- **Account menu:** a `<details>` element.
- **Payment form:** the browser checks the fields. They have no `name`, so nothing typed is sent anywhere.

## What it does not do

- The search bar opens the catalog, but it does not search. The catalog page says so.
- The cart always shows the same four pieces, whatever is added.
- Quantities in the cart cannot be changed, because the total could not follow.
- There is no sign-in, and no order is placed.

All four need JavaScript or a server, which the brief leaves out.

## PageSpeed

100 in performance, accessibility, best practices and SEO for the home page on mobile, measured on 20 December 2026 on the public address: [screenshot](pagespeed-result.png). The performance score can move a few points between runs.

## Repeated code

The navbar and the footer are copied into every page, because plain HTML cannot include one file in another. A change to either one has to be made in all 26 files.

## Credits

The drawings were made for this project. The fonts are Barlow and Barlow Condensed, under the [SIL Open Font License](assets/fonts/OFL.txt).
