# Business FSD — Glossary

| Term | Plain meaning |
|---|---|
| Binder | A named container of an owner's collection rows. Every account has a default binder called General. |
| Card printing | One particular edition of a card, identified by set and collector number, not only by name. |
| Finish | Normal, foil or etched treatment. |
| Condition | The seller's description of wear: M (Mint), NM (Near Mint), LP (Lightly Played), MP (Moderately Played), HP (Heavily Played), DMG (Damaged). |
| Library row | Copies that share a printing, binder, finish, condition and language. |
| Listing or offer | A timed offer of a chosen number of owned copies. |
| Singles | Individual marketplace offers. |
| Claim Sale | A named, timed group of offers that buyers can purchase one by one. |
| Price factor | The multiplier (2.5, 2.8 or 3.0) applied to the dollar reference to get the offered ringgit price. |
| Dollar reference | The CardKingdom price used as the starting point. |
| Condition proof | The seller's photograph of the actual physical card; not reference artwork. |
| Sale image | A promotional picture made in the browser; DBB remembers only the price and photo version it used. |
| Cart | The buyer's intended purchases; it does not hold the cards. |
| Checkout | The step that rechecks everything and creates one pickup order per seller. |
| Order | A seller-specific record with agreed line prices and the pickup location. |
| Pickup location | An active store point where orders are dropped off and collected. |
| Reservation | A hold on copies so the same card cannot be promised twice; created by offers, auctions and orders. |
| Idempotency key | A one-time identifier that makes a retried request return the earlier result instead of repeating it. |
| Auction | A timed bid or buyout sale of a whole lot; exists on the server only in this version. |
| Soft close | An auction setting that adds a few minutes to the end when a bid arrives near the end. |
| Scanner shelf | The temporary review list planned for the camera scanner; **not released**. |
| Built / partial / not released | Present in the released version / incomplete or without a reachable screen / still in progress elsewhere. |
| CONFIRMED / INFERRED / UNKNOWN | Source-inspected / reasoned or proposed / not established. |

See [[Business-Rules-and-Pricing]] and [[Business-Requirements-Breakdown]].

## Sources
- `supabase/migrations/20260101000000_dbb_baseline.sql:49-105,198-220,618-652`
- `nextjs/src/app/api/library/add/route.js:12-13`
- `supabase/migrations/20260716000000_phase39_orders.sql:83-141`
- `supabase/migrations/20260724000000_phase45_auctions_expand.sql:32-40,139-183`
