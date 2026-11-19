# Decisions and assumptions

**Released version (`main` 34cf0b6).** Earlier drafts asked the product owner to decide several points. To keep the documentation self-contained, each point is now recorded as a conservative, explicitly **INFERRED assumption**: it is how this wiki reads the project today, not a decision the documentation takes on anyone's behalf. Nothing here approves a release, publication or implementation.

## Assumptions (all INFERRED)
| ID | Assumption | Basis | How it is used in the wiki |
|---|---|---|---|
| A1 | The destination for this documentation is the repository's GitHub wiki. Publication stays the later action of the parent process, after a final scan. | Project brief | Pages use the wiki page-name link syntax only and contain no private data. |
| A2 | The camera scanner keeps the inline printing chooser. Accuracy targets are not claimed here: they are not part of this release or its source. | Scanner is **in progress, not released** | Mentioned only as future intent in [[Tech-Module-Add-Scanner]] and [[Tech-Testing-and-CI]]. |
| A3 | Time rules describe source defaults, not service promises: single offers 1, 3, 6, 12 or 24 hours; Claim Sales 1 to 24 hours; no-show waits 24 and 48 hours; auction claim window 24 hours. | Route and function constants | Stated as "by default" in [[Business-Rules-and-Pricing]] and [[Module-Orders]]. |
| A4 | Seller details remain self-entered and unverified; DBB makes no verified-seller claim. | `nextjs/src/app/api/profile/merchant/route.js:75-120` | Stated in [[Module-Accounts]]. |
| A5 | Payment access is not widened: seller payment instructions stay visible only to the seller and, in the checkout, auction buyout or auction claim response, to the buyer. | `nextjs/src/app/api/checkout/route.js:68-117` | Stated in [[Tech-Security-and-Privacy]]. |
| A6 | Auctions stay "partial (server only)" because source tracing found no screen that reaches them. | Search of `nextjs/src` outside the API folder | Stated in [[Module-Auctions]] and [[Business-Requirements-Buying]]. |

## Open engineering items (team-owned, not product decisions)
These are defects or gaps found while documenting; they are listed so they are not lost. Each is described on the linked page.
1. Binder merge may lose cards beyond the response cap ([[Tech-Module-Library]]).
2. Health route reads a table the release does not create ([[Tech-Module-Operations]]).
3. Claim Sale title rule differs between route and database ([[Tech-Module-Claim-Sales]]).
4. Deactivation is partial ([[Tech-Module-Accounts]]).
5. Order cancellation-request and no-show refusals surface as a generic failure ([[Tech-Module-Orders]]).
6. Single-listing order lines do not set the finish column ([[Tech-Module-Cart-Checkout]]).
7. Nothing schedules the expiry sweep or auction settlement ([[Tech-Operations]]).
8. Several routes return database text on failure ([[Tech-API-Error-Catalog]]).

## Sources
- `nextjs/src/app/api/profile/merchant/route.js:75-120`
- `nextjs/src/app/api/checkout/route.js:68-117`
- `nextjs/src/app/api/orders/route.js:8-9`
- `nextjs/src/app/api/auctions/route.js:127-282`
- `nextjs/src/app/api/binders/merge/route.js:49-85`
- `vercel.json:1-17`
