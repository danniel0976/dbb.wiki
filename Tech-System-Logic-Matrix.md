# Technical FSD — Cross-module logic matrix

**Released version (`main` 34cf0b6).** CONFIRMED from the linked module pages; this is source reasoning, not an executed test result. Scanner and catalog-refresh rows from earlier drafts are removed because they are not in this version.

| # | Trigger or condition | Modules | Data involved | Result and side effects |
|---|---|---|---|---|
| 1 | Account created | Accounts, Library | profiles, binders | Trigger creates the profile and a default binder named General. |
| 2 | Seller payment details incomplete | Accounts, Listings, Claim Sales, Auctions | profiles | Creating offers is refused (422; 503 if columns missing); collection use is unaffected. |
| 3 | Catalog search with no filter | Catalog | card_index | Empty result; nothing written. |
| 4 | Manual add confirmed | Add, Library | binders, card_index, library_cards | Owned-binder check, then add or merge copies; repeating the request adds again. |
| 5 | Import file | Import, Library | binders, card_index, library_cards | New binder, enrichment, chunked adds; a failed chunk is skipped while the response stays successful. |
| 6 | Condition photo confirmed | Photos, Listings | card_photos, storage, fb_export_snapshots | Reference swapped first; old bytes removed afterwards; remembered sale-image details removed. |
| 7 | Condition or finish edited | Library, Photos | library_cards, fb_export_snapshots | Atomic update that also removes the remembered sale-image details. |
| 8 | Single offer created | Listings, stock | listings, reservations | Upsert on the card; trigger writes the reservation; photo and payment gates apply. |
| 9 | Claim Sale created | Claim Sales, stock | claim_sales, listings, reservations | Parent saved, then child offers; existing active offers cause a conflict, never a takeover. |
| 10 | Claim Sale cancelled or expired | Claim Sales, Follows, stock | claim_sales, listings, reservations, follows | Child offers expire, reservations released; on cancel the follows are deleted. |
| 11 | Add to cart | Cart | cart_items, listings | Non-reserving intent; re-validates stock, expiry, ownership. |
| 12 | Cart opened | Cart, Operations | listings, claim_sales, reservations | A bounded expiry sweep runs first (a GET with writes). |
| 13 | Checkout with the full current cart | Checkout, Orders, stock | orders, order_items, checkout_requests, reservations | Seller-grouped orders; prices and stock locked; cart rows removed; reservations move from listing to order. |
| 14 | Same checkout key and cart | Checkout | checkout_requests | Original orders returned. |
| 15 | Same key, changed cart | Checkout | checkout_requests | 409 IDEMPOTENCY_KEY_REUSED. |
| 16 | Seller advances an order | Orders | orders, order_events | preparing, payment received, dropped off; each with event. |
| 17 | Buyer completes after drop-off | Orders, Library | orders, reservations, library_cards | Reservations released; sold copies subtracted from the seller's library rows; row deleted at zero. |
| 18 | Seller cancels | Orders, stock, Auctions | orders, listings, auctions | Reservations released; listing copies restored (active again only if still valid); auction orders return the auction to relist_available. |
| 19 | No-show report | Orders | order_no_show_reports | Allowed after 24 or 48 hours by default; refusals surface as a generic failure. |
| 20 | Auction published | Auctions, stock | auctions, auction_items, reservations | Lot reserved in the shared ledger. No screen reaches this. |
| 21 | Auction bid, buyout, claim | Auctions, Orders | bids, auctions, order family | Lazy settlement; whole-lot order with split prices; idempotent keys. No screen reaches this. |
| 22 | Follow | Follows | follows | A bookmark only; own, ended or expired targets are refused. |
| 23 | Expiry sweep (scheduler or cart read) | Operations | claim_sales, listings, reservations | Expired sales and singles closed in batches of 200. |
| 24 | Seller deactivates | Accounts | profiles | Sign-out and a flag; offers and orders untouched; enforced on six path prefixes only. |
| 25 | Binder merge | Library | binders, library_cards | Cards moved (destination-owner guard), then the source binder is deleted; large binders at risk. |

## Stock and reservation invariants (all CONFIRMED in the cart-hardening migration)
- A card's total reserved copies across listings, auctions and orders must not exceed its owned copies; triggers refuse changes that break this (`supabase/migrations/20260726000000_phase45c_cart_hardening.sql:761-805,890-908`).
- Lock order: buyer, claim-sale children, claim-sale parent, library cards, reservations, cart rows, order rows (`supabase/migrations/20260726000000_phase45c_cart_hardening.sql:57-97`).
- A reserved listing cannot be edited or deleted by its owner while a non-final order references it (`supabase/migrations/20260727000001_phase45c_protect_reserved_listing_identity.sql:36-65`).

## Discrepancies reconciled
- **Auction reachability:** no component or page outside the API folder refers to an auction. Earlier notes claiming a shipped auction interface are not supported by the pinned source ([[Tech-Module-Auctions]]).
- **Claim Sale title:** the route accepts any non-empty title; the database requires 3 to 60 trimmed characters; Auctions apply stricter filters ([[Tech-Module-Claim-Sales]]).

## Known gaps
Hosted behaviour, load behaviour and every error code are not covered by this matrix; see [[COVERAGE]].

## Sources
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:57-97,362-604,761-805,890-908`
- `supabase/migrations/20260803000001_phase45c_transition_order_reconciliation.sql:8-114`
- `supabase/migrations/20260727000001_phase45c_protect_reserved_listing_identity.sql:36-65`
- `nextjs/src/app/api/cart/route.js:41-81`
- `nextjs/src/app/api/binders/merge/route.js:12-86`
- `nextjs/src/app/api/profile/deactivate/route.js:8-29`
