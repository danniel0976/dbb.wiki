# Business FSD — Requirements: buying

**Released version (`main` 34cf0b6).** Statuses and wording as in [[Business-Requirements-Breakdown]]. Priorities and acceptance are INFERRED.

Pages: [[Business-Requirements-Breakdown]] · [[Business-Requirements-Selling]] · [[Business-Requirements-Buying]] · [[Business-Requirements-Support]].

## Cart and checkout
[[Module-Cart-Checkout]]; technical [[Tech-Module-Cart-Checkout]].

| ID | Statement | Priority | Status | Business acceptance |
|---|---|---|---|---|
| BR-cart-checkout-01 | Reject changed or depleted purchase intents without overselling. | High | Built | Two buyers cannot both get the last copy; the buyer reviews reduced availability before ordering. |
| BR-cart-checkout-02 | Create one order per seller and make retries safe. | High | Built | The same unchanged checkout request replays the original orders; a changed request with the same key is refused. |
| BR-cart-checkout-03 | Show each seller's payment instructions to the buyer only at checkout. | High | Built | Instructions appear in the checkout response and are not part of order lists. |

## Order tracking and disputes
[[Module-Orders]]; technical [[Tech-Module-Orders]].

| ID | Statement | Priority | Status | Business acceptance |
|---|---|---|---|---|
| BR-orders-01 | Assign each fulfilment step to the right person. | High | Built | The seller marks preparing, payment received and drop-off; the buyer marks completion; the wrong person or order fails. |
| BR-orders-02 | Record cancellation requests and no-show reports with reasons. | High | Built | A buyer request is not a cancellation; only the seller cancels; actor, reason and time are kept. |
| BR-orders-03 | A refused request or report explains why. | Medium | Partial | Eligibility and duplicate refusals currently surface as a generic failure (gap). |
| BR-orders-04 | The other party hears about each step. | Low | Not built | No notifications exist in the released version. |

## Auctions and whole-lot sales
[[Module-Auctions]]; technical [[Tech-Module-Auctions]].

| ID | Statement | Priority | Status | Business acceptance |
|---|---|---|---|---|
| BR-auctions-01 | Sell a whole photographed lot with guarded bids, buyout and claim. | Medium | Partial (server only) | Sellers cannot bid on or buy their own lot; bids are whole ringgit; winner and buyout checkouts obey stock safety. |
| BR-auctions-02 | Provide an understandable auction journey for sellers and buyers. | Medium | **Not built** | No screen reaches any auction function; the journey does not exist yet (assumption A6 in [[Open-Decisions]]). |
| BR-auctions-03 | Ended auctions are settled on time. | Medium | Partial | Settlement happens only when someone touches the auction; the batch settlement function is never called. |

## Sources
- `nextjs/src/app/api/cart/route.js:41-148`
- `nextjs/src/app/api/cart/[id]/route.js:34-65`
- `nextjs/src/app/api/checkout/route.js:133-299`
- `nextjs/src/app/api/orders/route.js:26-93`
- `nextjs/src/app/api/orders/[id]/transition/route.js:13-42`
- `nextjs/src/app/api/auctions/route.js:127-282`
- `nextjs/src/app/api/auctions/[id]/route.js:80-212`
- `supabase/migrations/20260724000001_phase45_auctions_rpcs.sql:500-515`
