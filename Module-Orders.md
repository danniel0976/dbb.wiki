# Module — Order tracking and disputes

**Status: built in the released version.** Not a statement about the live system.

## In plain words
After checkout each seller's order moves through steps recorded by the right person: the seller marks "preparing", "payment received" and "dropped off at the pickup point"; the buyer marks the order complete. A buyer can ask to cancel; only the seller can actually cancel. Either side can file a no-show report once enough time has passed.

## Who uses it
Sellers and buyers with an order.

## Typical journey
1. Buyer pays the seller directly.
2. Seller marks preparing, then payment received, then dropped off.
3. Buyer collects and marks complete (this removes the sold copies from the seller's collection).
4. If something goes wrong: buyer requests cancellation (with a reason); seller may cancel (with a reason); either party may file a no-show report after the waiting period.

## Key rules
- Each step can only be taken by its assigned person and only in order.
- Reasons for cancellation, requests and reports are 5 to 500 characters.
- Waiting periods before a no-show report: 24 hours (seller reporting an unpaid buyer) and 48 hours (buyer reporting a stale seller) by default. These are source defaults, not a service promise.
- No message is sent to the other person at any step.

## Limits to be aware of
When a request or report is refused, the person sees a generic failure instead of the specific reason.

## Go deeper
- Technical detail: [[Tech-Module-Orders]]
- Requirements: [[Business-Requirements-Buying]]
- Terms: [[Business-Glossary]]
- Cross-module rules: [[Tech-System-Logic-Matrix]]

## Sources
- `nextjs/src/app/api/orders/route.js:26-93`
- `nextjs/src/app/api/orders/[id]/transition/route.js:13-42`
- `supabase/migrations/20260803000001_phase45c_transition_order_reconciliation.sql:8-114`
