# Direction for the whole store

## The job
A French clothing brand wants a prototype of its online store: home, catalog, product, cart and payment. They will use it to decide whether the full store gets built. HTML and Tailwind CSS only.

## Decisions made before building
| Question | Decision | What was set aside |
|---|---|---|
| Brand name | **Aubrelin** | Valombrel, Garrivelle |
| Style | **French workshop clothes** | Sober Paris tailoring in black and beige |
| What has to convince the client | **The complete purchase** | A bigger, more detailed home page |

**Name.** The first draft was called Maison Valois and used an email address at maisonvalois.fr. That domain already belongs to somebody. Aubrelin returned no results as a brand on 19 December 2026, and its .com and .fr domains were not registered. The French trademark register was not checked, so a real launch would still need that. Contact details use an address and a phone range reserved for fiction.

**Style.** Chore jackets, heavy shirts, wide trousers, boots. Workshop blue, raw paper and red thread. Every piece gets its own technical drawing, as in an old trade catalogue, so there are no borrowed photos. The cost: nobody is shown wearing the clothes.

**The complete purchase.** A visitor must get from the home page to the order confirmation without hitting something that lies. A filter filters. The sums add up. A link goes where it says. When HTML cannot do something, the page or the README says so.

## What was rejected from the first draft
- A name and an email address whose domain belongs to somebody else.
- VAT charged twice: prices said "VAT included" and the cart added another 20%.
- Hero text cut off at the edge of the image.
- An "Account" button that opened the payment page.
- Card details sent by GET, which would leave them in the page address.
- Two drawings repeated over 20 products, and filters that did nothing.

## How the work is split
`develop` starts from `main`. Each view has its own branch and its own pull request into `develop`. One last pull request takes `develop` to `main`. It is a one-person project, so there is no second reviewer.

## How we know it is right
- The whole route works: home, catalog, product, cart, payment, confirmation.
- No horizontal scroll from 320 to 1440 px.
- No accessibility errors in an automated check, and everything reachable by keyboard.
- PageSpeed at 80 or more on the public address.
