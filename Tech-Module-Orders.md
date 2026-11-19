# Technical FSD — Order tracking and disputes

**Released version (`main` 34cf0b6).** CONFIRMED = source-inspected, not a live claim. Business view: [[Module-Orders]].

## Purpose and user-facing behaviour
After checkout the seller moves each order through preparation, payment received and drop-off; the buyer confirms completion. A buyer can request cancellation (only the seller can cancel). Either party can file a no-show report once the waiting period has passed.

## Components and libraries
- `nextjs/src/app/orders/page.js` (protected by sign-in on the server) and `nextjs/src/app/orders/OrdersView.js` (does all calls).
- Actions use window prompts for reasons (5 to 500 characters) (`nextjs/src/app/orders/OrdersView.js:46-80`).

## API contracts
#### `GET /api/orders`
**Who can call:** session. **Evidence:** CONFIRMED.

**Request**
- `body`: none

**Response**
- `200`:
  - `orders`:
    - item:
      - `id`: uuid
      - `buyer_id`: uuid
      - `seller_id`: uuid
      - `pickup_location_id`: uuid
      - `status`: awaiting_payment|preparing_order|payment_received|dropped_off|order_completed|cancelled
      - `currency`: "MYR"
      - `total_myr`: number
      - `preparing_order_at/payment_received_at/dropped_off_at/completed_at/cancelled_at`: ISO|null
      - `cancelled_by`: uuid|null
      - `cancellation_reason`: string|null
      - `created_at`: ISO
      - `updated_at`: ISO
      - `pickup_locations`: object
      - `order_items`: array
      - `order_cancellation_requests`: array
      - `order_no_show_reports`: array
      - `role`: "buyer"|"seller"
      - `buyer_name`: string
      - `seller_name`: string
      - `no_show`:
        - `type`: buyer_unpaid|seller_stale_after_payment
        - `eligible_at`: ISO
        - `eligible`: boolean
        - `already_reported`: boolean
  - `configured`: boolean
  - `thresholds`:
    - `unpaid_buyer_hours`: integer (default 24, allowed 1..168)
    - `seller_stale_after_payment_hours`: integer (default 48, allowed 6..336)
- `missing_table`:
  - `orders`: []
  - `configured`: False
- `headers`: Cache-Control: private, no-store, max-age=0

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | no session. |
| 500 | Could not load orders | query error. |

**Effective permissions:** Session user; the privileged client filters to orders where the caller is buyer or seller (limit 100, newest first). Payment account details are not part of this payload.

**Depends on:** orders, order_items, pickup_locations, order_cancellation_requests, order_no_show_reports (privileged select); profiles (display_name)

**Known gaps:**
- Only the newest 100 orders are returned; there is no paging.

**Sources:** `nextjs/src/app/api/orders/route.js:26`, `nextjs/src/app/api/orders/route.js:31-45`, `nextjs/src/app/api/orders/route.js:59-92`, `nextjs/src/app/api/orders/route.js:8-14`

#### `POST /api/orders/[id]/cancellation-request`
**Who can call:** session + buyer of the order. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: order id
- `body`:
  - `reason`: string, trimmed 5..500 characters

**Response**
- `201`:
  - `request`:
    - `id`: uuid
    - `order_id`: uuid
    - `actor_id`: uuid
    - `reason`: string
    - `requested_at`: ISO
    - `resolved_at`: null
    - `resolved_by`: null
    - `resolution`: null

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid JSON | body not JSON. |
| 400 | Reason must be 5 to 500 characters | bad reason. |
| 404 | ORDER_NOT_FOUND | mapping exists in the route but the function message is plain text, so this status is not reachable (CONFIRMED by source comparison). |
| 403 | ORDER_CANCELLATION_NOT_AUTHORIZED | mapping exists; not reachable for the same reason. |
| 409 | ORDER_ALREADY_FINAL | mapping exists; not reachable for the same reason. |
| 400 | INVALID_CANCELLATION_REASON | mapping exists; not reachable for the same reason. |
| 500 | ORDER_CANCELLATION_REQUEST_FAILED | anything else, including a second open request (unique index violation). |

**Effective permissions:** Session user; the function allows only the buyer and refuses final orders.

**Depends on:** RPC request_order_cancellation; order_cancellation_requests (insert; one open request per order); order_events (insert)

**Known gaps:**
- The function raises plain-text messages (for example "Only the buyer can request cancellation") that do not contain the codes the route looks for, so the mapped 403/404/409/400 outcomes are not reachable from those messages and the caller sees ORDER_CANCELLATION_REQUEST_FAILED (CONFIRMED by comparing the two sources).

**Sources:** `nextjs/src/app/api/orders/[id]/cancellation-request/route.js:11`, `nextjs/src/app/api/orders/[id]/cancellation-request/route.js:20-44`, `supabase/migrations/20260716000000_phase39_orders.sql:466-485`

#### `POST /api/orders/[id]/no-show`
**Who can call:** session + buyer or seller of the order. **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: order id
- `body`:
  - `reason`: string, trimmed 5..500 characters
- `server_thresholds`: payment wait hours from the environment (default 24, bounds 1..168); seller stale hours (default 48, bounds 6..336)

**Response**
- `201`:
  - `report`:
    - `id`: uuid
    - `order_id`: uuid
    - `reporter_id`: uuid
    - `reported_user_id`: uuid
    - `report_type`: buyer_unpaid|seller_stale_after_payment
    - `reason`: string
    - `eligible_at`: ISO
    - `created_at`: ISO

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid JSON | body not JSON. |
| 400 | Reason must be 5 to 500 characters | bad reason. |
| 404 | ORDER_NOT_FOUND | mapping exists in the route; not reachable because the function message is plain text. |
| 409 | ORDER_NO_SHOW_NOT_ELIGIBLE | mapping exists; not reachable. |
| 400 | INVALID_NO_SHOW_REASON | mapping exists; not reachable. |
| 409 | ORDER_NO_SHOW_ALREADY_REPORTED | mapping exists; not reachable. |
| 500 | ORDER_NO_SHOW_FAILED | everything else, which includes all plain-text function refusals. |

**Effective permissions:** Session user. The function lets the seller report an unpaid buyer after the payment wait, or the buyer report a stale seller after payment plus the stale wait; one report per order, reporter and type.

**Depends on:** RPC report_order_no_show; order_no_show_reports (insert; unique per order, reporter, type); order_events (insert)

**Known gaps:**
- The function raises plain-text messages that do not contain the route mapped codes, so only ORDER_NO_SHOW_FAILED (500) is reachable for eligibility and duplicate refusals (CONFIRMED by comparing the sources; a unique-violation text is also unmapped).
- The thresholds are source defaults, not a service promise (assumption A3).

**Sources:** `nextjs/src/app/api/orders/[id]/no-show/route.js:16`, `nextjs/src/app/api/orders/[id]/no-show/route.js:25-53`, `nextjs/src/app/api/orders/[id]/no-show/route.js:7-10`, `supabase/migrations/20260716000000_phase39_orders.sql:487-529`

#### `POST /api/orders/[id]/transition`
**Who can call:** session + order participant (role depends on action). **Evidence:** CONFIRMED.

**Request**
- `path`:
  - `id`: order id
- `body`:
  - `action`: "preparing_order"|"payment_received"|"dropped_off"|"order_completed"|"cancel"
  - `reason`: string 5..500 characters, required only for cancel

**Response**
- `200`:
  - `order`: the orders row after the transition (or unchanged on a repeated completed/cancelled action)

| Status | Code or message | When |
|---|---|---|
| 401 | Unauthorized | No valid signed-in session (getUser failed or returned no user). |
| 400 | Invalid JSON | body not JSON. |
| 400 | Invalid transition action | action not in the list. |
| 400 | Cancellation reason must be 5 to 500 characters | cancel without a valid reason. |
| 404 | ORDER_NOT_FOUND | unknown order. |
| 409 | ORDER_NOT_AUTHORIZED / ORDER_TRANSITION_NOT_ALLOWED / INVALID_CANCELLATION_REASON / RESERVATION_DRIFT / ORDER_TRANSITION_FAILED | authorization, state or stock-ledger failure; unknown messages map to ORDER_TRANSITION_FAILED. |

**Effective permissions:** Session user. The service-only transition_order allows preparing_order, payment_received and dropped_off only to the seller, order_completed only to the buyer, and cancel only to the seller; the authorization check precedes the repeated-action replay.

**Depends on:** RPC transition_order (final definition: reconciliation migration); orders, order_items, order_events, order_cancellation_requests; listings, library_cards, marketplace_card_reservations, auctions (cancellation and completion effects)

**Sources:** `nextjs/src/app/api/orders/[id]/transition/route.js:13`, `nextjs/src/app/api/orders/[id]/transition/route.js:23-41`, `supabase/migrations/20260803000001_phase45c_transition_order_reconciliation.sql:8-114`

## Final order-state matrix
The authoritative function is the last definition of `transition_order` (reconciliation migration). Authorization is checked before any repeated-action shortcut.

| Current state | Action | Actor | Result |
|---|---|---|---|
| awaiting_payment | preparing_order | seller | preparing_order; timestamp and event |
| preparing_order | payment_received | seller | payment_received; timestamp and event |
| payment_received | dropped_off | seller | dropped_off; timestamp and event |
| dropped_off | order_completed | buyer | order_completed; order reservations released; sold copies subtracted from the seller's library rows (row removed at zero) |
| any state except order_completed and cancelled | cancel (reason 5 to 500 characters) | seller | cancelled; reservations released; listing copies restored (listing active again only if unexpired, sale still eligible and not already expired); auction orders move the auction to relist_available; open buyer request marked accepted |
| order_completed | order_completed | buyer | returns the completed order unchanged |
| cancelled | cancel | seller | returns the cancelled order unchanged |
| anything else, or the wrong actor | any | any | ORDER_NOT_AUTHORIZED or ORDER_TRANSITION_NOT_ALLOWED (409) |

CONFIRMED `supabase/migrations/20260803000001_phase45c_transition_order_reconciliation.sql:8-114`. Note the first Phase 39 and Phase 45 definitions are superseded; read only the last.

## Data, constraints and dependencies
- `orders` status values: awaiting_payment, preparing_order, payment_received, dropped_off, order_completed, cancelled; currency fixed to MYR; buyer and seller must differ.
- `order_events` records every step with actor, from and to status and reason. `order_cancellation_requests`: at most one open request per order (unique index), reason 5 to 500. `order_no_show_reports`: one report per order, reporter and type; types buyer_unpaid and seller_stale_after_payment.
- Participants can read these tables through row-level security; there are no write policies, so writes go through the service-only functions (`supabase/migrations/20260716000000_phase39_orders.sql:183-214`).

## Logic matrix
| Condition | Result | Evidence |
|---|---|---|
| Seller report on an unpaid order | Allowed after the payment wait (default 24 hours, environment value allowed 1 to 168) | CONFIRMED `nextjs/src/app/api/orders/route.js:8-9,63-65` |
| Buyer report after payment but no drop-off | Allowed after the stale wait (default 48 hours, allowed 6 to 336) | CONFIRMED `nextjs/src/app/api/orders/route.js:66-69` |
| Second identical report | Rejected by the unique key; the route returns a generic 500 (see gaps) | CONFIRMED |
| Buyer requests cancellation | A request row only; nothing is cancelled | CONFIRMED `supabase/migrations/20260716000000_phase39_orders.sql:466-485` |
| Order list | Newest 100 orders where the user is buyer or seller | CONFIRMED `nextjs/src/app/api/orders/route.js:44-45` |

## Traceability
| Screen or flow | Components | API route | Data or RPC | Existing tests |
|---|---|---|---|---|
| Orders page | `app/orders/page.js` → `OrdersView` | `GET /api/orders` | `orders`, `order_items`, `order_events`, requests, reports | `nextjs/scripts/phase39-test-checkout-orders.mjs`, `nextjs/scripts/phase45c-runtime-cart-uat.mjs` |
| Seller and buyer actions | `OrdersView` | `POST /api/orders/[id]/transition` | RPC `transition_order` | `nextjs/scripts/phase45c-test-transition-order-upgrade.mjs`, `supabase/tests/phase45c_cart_hardening.sql` |
| Buyer cancellation request | `OrdersView` | `POST /api/orders/[id]/cancellation-request` | RPC `request_order_cancellation` | `nextjs/scripts/phase39-test-checkout-orders.mjs` |
| No-show report | `OrdersView` | `POST /api/orders/[id]/no-show` | RPC `report_order_no_show` | `nextjs/scripts/phase39-test-checkout-orders.mjs` |

## Test coverage
Presence only (CONFIRMED): `nextjs/scripts/phase39-test-checkout-orders.mjs`, `nextjs/scripts/phase45c-test-transition-order-upgrade.mjs`, `nextjs/scripts/phase45c-runtime-cart-uat.mjs`, `supabase/tests/phase45_rpcs.sql`.

## Known gaps
- The routes for cancellation request and no-show map error codes (such as ORDER_NO_SHOW_NOT_ELIGIBLE) that the database functions never raise; the functions raise plain-text messages, so those refusals reach the caller as a generic 500 (CONFIRMED by comparing `nextjs/src/app/api/orders/[id]/no-show/route.js:41-52` with `supabase/migrations/20260716000000_phase39_orders.sql:502-520`). The screen shows the error text only.
- No notification is sent to the other party on any step (CONFIRMED by absence).
- The no-show thresholds are source defaults, not a service promise (assumption A3 in [[Open-Decisions]]).
- `order_items.finish` is not set for single-listing orders (see [[Tech-Module-Cart-Checkout]]).

Related: [[Tech-Module-Cart-Checkout]], [[Tech-System-Logic-Matrix]], [[Business-Requirements-Buying]].

## Sources
- `nextjs/src/app/api/orders/route.js:26`
- `nextjs/src/app/api/orders/route.js:31-45`
- `nextjs/src/app/api/orders/route.js:59-92`
- `nextjs/src/app/api/orders/route.js:8-14`
- `nextjs/src/app/api/orders/[id]/cancellation-request/route.js:11`
- `nextjs/src/app/api/orders/[id]/cancellation-request/route.js:20-44`
- `supabase/migrations/20260716000000_phase39_orders.sql:466-485`
- `nextjs/src/app/api/orders/[id]/no-show/route.js:16`
- `nextjs/src/app/api/orders/[id]/no-show/route.js:25-53`
- `nextjs/src/app/api/orders/[id]/no-show/route.js:7-10`
- `supabase/migrations/20260716000000_phase39_orders.sql:487-529`
- `nextjs/src/app/api/orders/[id]/transition/route.js:13`
- `nextjs/src/app/api/orders/[id]/transition/route.js:23-41`
- `supabase/migrations/20260803000001_phase45c_transition_order_reconciliation.sql:8-114`
- `supabase/migrations/20260803000001_phase45c_transition_order_reconciliation.sql:8-114`
- `supabase/migrations/20260716000000_phase39_orders.sql:83-214,466-529`
- `nextjs/src/app/orders/OrdersView.js:46-80`
