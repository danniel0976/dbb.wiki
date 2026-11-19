# Business FSD — Requirements: selling

**Released version (`main` 34cf0b6).** Statuses and wording as in [[Business-Requirements-Breakdown]]. Priorities and acceptance are INFERRED.

Pages: [[Business-Requirements-Breakdown]] · [[Business-Requirements-Selling]] · [[Business-Requirements-Buying]] · [[Business-Requirements-Support]].

## Singles marketplace and discovery
[[Module-Listings]]; technical [[Tech-Module-Listings]].

| ID | Statement | Priority | Status | Business acceptance |
|---|---|---|---|---|
| BR-listings-01 | Offer only owned, photographed copies at a supported price factor and duration. | High | Built | A missing photo or incomplete payment details blocks the offer; offered copies cannot exceed owned copies; factors are 2.5, 2.8 or 3.0. |
| BR-listings-02 | Distinguish "not listed" from "lookup failed". | High | Built | A failed lookup shows unavailable, never an invented unlisted price; expiry removes the offer from the Bazaar. |
| BR-listings-03 | An outage must not look like an empty market. | Medium | Partial | The Bazaar currently returns an empty list on errors (gap). |

## Claim Sales
[[Module-Claim-Sales]]; technical [[Tech-Module-Claim-Sales]].

| ID | Statement | Priority | Status | Business acceptance |
|---|---|---|---|---|
| BR-claim-sales-01 | Create a timed grouped sale without taking over active offers. | High | Built | Every chosen card is owned and photographed; conflicting offers stay unchanged and are listed. |
| BR-claim-sales-02 | Buyers can purchase any subset of the sale's cards. | High | Built | Offered copies, condition and price stay visible per card; no whole-sale purchase is needed. |
| BR-claim-sales-03 | A Claim Sale title follows one clear rule. | Medium | Partial | Today the form accepts titles that the database then rejects (3 to 60 characters); a single rule is needed (gap). |

## Reference prices and collection estimates
[[Module-Pricing]]; technical [[Tech-Module-Pricing]].

| ID | Statement | Priority | Status | Business acceptance |
|---|---|---|---|---|
| BR-pricing-01 | Offered price = finish-specific dollar reference × factor, rounded to RM 0.50. | High | Built | Normal, foil and etched stay distinct; a missing reference is unavailable, not free. |
| BR-pricing-02 | Estimates are clearly separate from committed prices. | High | Built | Checkout uses the current positive price and records the accepted line price. |
| BR-pricing-03 | Show a collection value estimate. | Low | Partial | The server can compute it but no released screen shows it. |

## Condition photos and sale-image export
[[Module-Photos-Export]]; technical [[Tech-Module-Photos-Export]].

| ID | Statement | Priority | Status | Business acceptance |
|---|---|---|---|---|
| BR-photos-export-01 | Keep the real condition photo separate from marketing overlays. | High | Built | The canonical photo is never altered; replacing it forgets remembered sale-image details. |
| BR-photos-export-02 | Generate a sale image from the current photo, details and price. | Medium | Built | Changed or tampered preparation cannot be saved; the seller chooses any sharing; DBB posts nothing. |
| BR-photos-export-03 | An offer keeps its proof. | Medium | Partial | The photo is required only when creating the offer; deleting it later does not withdraw the offer (gap). |

## Sources
- `nextjs/src/app/api/listings/route.js:311-457`
- `nextjs/src/app/api/listings/[id]/route.js:15-174`
- `nextjs/src/app/api/claim-sales/route.js:242-490`
- `nextjs/src/app/api/claim-sales/[id]/route.js:18-131`
- `nextjs/src/lib/pricingCache.js:54-83`
- `nextjs/src/app/api/photos/route.js:22-84`
- `nextjs/src/app/api/photos/confirm/route.js:23-116`
- `nextjs/src/app/api/facebook-export/[libraryCardId]/route.js:247-310`
