# Business FSD — Overview

**Based on the released version (`main` 34cf0b6).** CONFIRMED means supported by inspected source; it does not prove anything about the live service. INFERRED marks wording or priorities proposed by this documentation. UNKNOWN means the evidence does not establish it.

## What DBB does
DBB is a marketplace for Magic: The Gathering cards. Owners organise their collection, photograph the real cards, and offer chosen copies for sale for a limited time. Buyers discover cards, pick available copies, pay each seller directly and collect at a store pickup point. DBB records the order steps; it is not a payment processor.

## People and value
- **Owner and seller:** keep binders, add cards by search or by importing a collection file, photograph condition, set a price factor and a time limit.
- **Buyer:** browse single offers and Claim Sales, follow sellers and sales, add individual cards to a cart and check out; one order is created per seller.
- **Operator:** keeps the card list and prices usable and offers expiring on time. There is no administrator screen.

## Modules in scope
Each module has a plain-language landing page and a technical page:
[[Module-Accounts]], [[Module-Catalog]], [[Module-Library]], [[Module-Add-Scanner]], [[Module-Import]], [[Module-Listings]], [[Module-Claim-Sales]], [[Module-Pricing]], [[Module-Cart-Checkout]], [[Module-Orders]], [[Module-Photos-Export]], [[Module-Follows]], [[Module-Auctions]], [[Module-Operations]].

## Boundaries
- Payment is manual, buyer to seller. Fulfilment is store pickup only; there is no shipping.
- A Claim Sale is a grouped display of separately purchasable offers, not an all-or-nothing package.
- The **camera scanner is in progress and not yet released**. Auctions exist only on the server and have no screen. Atomic catalog refresh and batch add are not in this version.
- No escrow, automatic refund, identity verification, mobile app, notifications or payment processing exist in the released source.
- This wiki is documentation, not a release approval.

Next: [[Business-User-Journeys]], [[Business-Requirements-Breakdown]], [[Business-Rules-and-Pricing]], [[Business-Glossary]], [[Open-Decisions]].

## Sources
- `nextjs/src/app/api/checkout/route.js:133-299`
- `nextjs/src/app/api/claim-sales/route.js:242-490`
- `nextjs/src/app/api/orders/[id]/transition/route.js:13-42`
- `supabase/migrations/20260716000000_phase39_orders.sql:39-141`
- `nextjs/src/app/api/auctions/route.js:127-282`
