# Module — Cart and checkout

**Status: built in the released version.** Not a statement about the live system.

## In plain words
The cart holds what a buyer intends to buy; it does not hold the cards. At checkout DBB re-checks everything (stock, expiry, price, seller details) and creates one pickup order per seller. The buyer then pays each seller directly using the instructions shown at that moment; DBB does not move money.

## Who uses it
Buyers.

## Typical journey
1. Add copies of cards from the Bazaar, home page or a Claim Sale.
2. Open the cart; change quantities; see any item that became unavailable or reduced.
3. Pick a pickup location and confirm checkout.
4. Receive the order(s) with the seller's payment instructions, and pay outside DBB.

## Key rules
- You cannot buy your own offer.
- If anything changed since you last looked, checkout asks you to refresh instead of guessing.
- Retrying the same checkout request returns the same orders, not new ones.
- Payment instructions appear only in the checkout response; ordinary order pages do not show them.

## Limits to be aware of
Foil or etched cards bought as single listings may show as normal finish in order reports, so check finish before relying on those reports.

## Go deeper
- Technical detail: [[Tech-Module-Cart-Checkout]]
- Requirements: [[Business-Requirements-Buying]]
- Terms: [[Business-Glossary]]
- Next step: [[Module-Orders]]

## Sources
- `nextjs/src/app/api/cart/route.js:41-148`
- `nextjs/src/app/api/checkout/route.js:119-299`
- `supabase/migrations/20260726000000_phase45c_cart_hardening.sql:362-604`
