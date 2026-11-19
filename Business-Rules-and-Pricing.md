# Business FSD — Rules and pricing

**CONFIRMED from the released source (`main` 34cf0b6)** unless marked otherwise. These are the rules in the code, not promises of service.

| Area | Business rule |
|---|---|
| Reference price | CardKingdom dollar reference × the chosen factor gives the ringgit price; there is no separate currency step. Round to the nearest RM 0.50. |
| Price choices | Single offers use factor 2.5, 2.8 or 3.0. Claim Sale offers are created at 3.0. Normal, foil and etched prices are distinct; a missing reference is unavailable, never zero. |
| Checkout price | The current positive price is re-checked at checkout and copied onto the order line. A collection estimate is not a sale price. |
| Owned vs offered | Owned copies belong to the library; offered copies belong to the offer. Buyers see offered copies. |
| Who may sell | Complete payment details and a real condition photo are required before creating an offer. Withdrawing an offer is not blocked. |
| Single offer duration | 1, 3, 6, 12 or 24 hours. |
| Claim Sale duration | Whole hours from 1 to 24; pickup only. |
| Auction rules (server only) | Whole-ringgit bids 1 to 99999; durations 1, 3, 6, 12, 24 hours; one manual extension of 15, 30 or 60 minutes; optional soft close up to 15 minutes in total; winner has 24 hours to claim; no seller cancellation of a published auction. |
| Conflicting offers | An active single offer or another active sale's offer is never silently taken over. |
| Stock | No sale of more copies than are currently available; stock and ownership are rechecked in the deciding transaction. |
| Imports | A collection-file import always creates a new binder; some rows can be skipped; part of an import can fail while the rest stays. |
| Payment | The buyer pays the seller directly. The seller records the payment and each fulfilment step. The buyer completes; the buyer may request cancellation and the seller cancels. |
| Waiting times for no-show reports | By default 24 hours after the order is created (unpaid buyer) and 48 hours after payment was marked (stale seller). These are source defaults, not a service promise (assumption A3 in [[Open-Decisions]]). |
| Pickup | Only active pickup locations can be chosen; there is one default location in the data, and payment is arranged outside DBB. |
| Scanner (not released) | In progress; no rules are claimed. |

**UNKNOWN:** final time promises, whether seller details will be verified, whether buyers may revisit payment instructions later. These are recorded as assumptions in [[Open-Decisions]].

See also [[Business-Glossary]] and [[Business-Requirements-Selling]].

## Sources
- `nextjs/src/lib/pricingCache.js:54-67`
- `nextjs/src/app/api/listings/route.js:12-14,311-423`
- `nextjs/src/app/api/claim-sales/route.js:11-12,261-346`
- `nextjs/src/app/api/orders/route.js:8-9`
- `nextjs/src/app/api/import/manabox/route.js:39-88`
- `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:310-352,439-459`
- `supabase/migrations/20260803000000_phase45c_auction_idempotency_contract.sql:93-165`
