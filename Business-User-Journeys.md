# Business FSD — User journeys

**Released version (`main` 34cf0b6).** Steps describe behaviour found in source. The scanner step is **in progress and not released**. The operator journey is INFERRED from routes and scripts.

## Owner → seller
1. Register or sign in; a forgotten password can be reset from the sign-in area ([[Module-Accounts]]).
2. Open the Library and pick a binder. Add a known printing by search ([[Module-Add-Scanner]]), or import a collection file into a **new** binder and review the skipped lines ([[Module-Import]]).
3. Set copies, finish and condition; star favourites; move or merge binders ([[Module-Library]]).
4. Photograph each card to be offered. No photo, no offer ([[Module-Photos-Export]]).
5. Complete the seller payment details once. Without them offers cannot be created, but the collection still works.
6. Create a single offer (price factor 2.5, 2.8 or 3.0; 1, 3, 6, 12 or 24 hours) or a Claim Sale (1 to 24 hours, pickup only) ([[Module-Listings]], [[Module-Claim-Sales]]). A card that is already on offer must be resolved first.
7. After a buyer checks out, the seller marks preparing → payment received → dropped off ([[Module-Orders]]).
8. Optionally generate a promotional sale image in the browser.

## Buyer → single offer or Claim Sale → pickup
1. Browse the Bazaar or the home page; open a card to see sellers and, on request, the real condition photo.
2. Sign in to follow a sale or add to the cart; select any cards, not necessarily a whole sale ([[Module-Follows]]).
3. In the cart, review availability. A reduced, expired or ended line must be dealt with before checkout ([[Module-Cart-Checkout]]).
4. Choose an active pickup location and check out. If anything changed, checkout stops and asks for a refresh.
5. Receive one order per seller with that seller's payment instructions; pay the seller directly.
6. Track the orders; collect; mark the order complete. To cancel, request cancellation with a reason; only the seller cancels. No-show reports open after a waiting period.

## Collector who only organises
Sign in, import or add cards, use binders and filters, never sell. Seller details are not needed.

## Buyer → auction (not available to users)
The server can run whole-lot auctions (drafts, bids, buyout, winner claim, relist), but no screen in the released version leads to them. This journey is **not available** and must not be described as a product feature ([[Module-Auctions]]).

## Operator
1. Check service health and that expiry is scheduled (the repository does not schedule it).
2. Refresh the card list and price file with the operator scripts.
3. Validate in an isolated environment and obtain independent review before any release.
**UNKNOWN:** operator roles, backup schedule and live service state ([[Module-Operations]]).

## Camera scanner (in progress / not yet released)
Business-level intent only: scan a card, add it to a temporary shelf, confirm the shelf in one batch; image-first matching is planned. No steps are claimed.

See [[Business-Overview]], [[Business-Requirements-Breakdown]], [[Business-Rules-and-Pricing]].

## Sources
- `nextjs/src/app/api/listings/route.js:311-457`
- `nextjs/src/app/api/claim-sales/route.js:242-490`
- `nextjs/src/app/api/checkout/route.js:133-299`
- `nextjs/src/app/api/orders/[id]/transition/route.js:13-42`
- `nextjs/src/app/api/import/manabox/route.js:25-200`
- `nextjs/src/middleware.js:27-46`
